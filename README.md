# ASUS ROG MAXIMUS Z790 HERO OpenCore Hackintosh

一套基于 **ASUS ROG MAXIMUS Z790 HERO** 主板的 OpenCore EFI，运行在 **macOS Tahoe 26.7.3** 上，SMBIOS 为 `MacPro7,1`。本仓库收录可直接使用的 EFI、实机截图以及完整的驱动说明。

> **隐私声明：三码（序列号 MLB、主板序列号、系统 UUID、ROM）已从 `config.plist` 中清空**，全部截图中的序列号、UUID、MAC 地址、IPv4 地址、显示器序列号也已做打码处理；机箱实拍照片已清除 GPS 定位与设备元数据。`PlatformInfo → Generic` 保持为空，首次安装请用 OpenCore Configurator / ProperTree 生成属于自己的三码，或者使用 `Automatic = true` 由 OpenCore 自动生成。公开分享的 EFI **绝不要**直接刷入含有他人三码的配置。

---

## 硬件配置

| 部件 | 型号 |
| --- | --- |
| 主板 | ASUS ROG MAXIMUS Z790 HERO |
| CPU | Intel Core i5-14600KF（6P+8E，超线程开启） |
| 内存 | 48 GB DDR5-7200 |
| 显卡 | AMD Radeon RX 6900 XT 16 GB（伪装为 **Radeon Pro W6900X**） |
| 雷电 | Intel Maple Ridge Thunderbolt 4（SSDT-THB4） |
| 有线网络 | Intel I226-V 2.5GbE / Intel PRO/10000 万兆（均由 macOS 原生 DriverKit 驱动） |
| 无线 | Broadcom 802.11ac + 蓝牙（SimpleBCM） |
| 声卡 | USB Audio（主板 ALC4080，USB 总线原生识别） |
| 主显示器 | U27G3X，6016×3384，UI 缩放 3008×1692 @ 60Hz，30-bit 色深，DP/雷电 |
| 副显示器 | DENON-AVR，3840×2160 @ 30Hz，30-bit 色深（HDMI 音频正常） |
| 水冷散热器 | **Thermalright Hyper Vision 360 ARGB**（3.4 英寸 LCD 冷头 + ARGB 风扇） |
| 机箱 | **VALKYRIE VK03**，带 USB 触控副屏 |

---

## 已验证可用的功能

- **睡眠 / 唤醒正常**：合盖休眠、显示器休眠、USB 键鼠唤醒均已验证；`SSDT-PRW`、`SSDT-RTCAWAC`、`SSDT-EC` 与 `acpi-wake-type` 属性配合修正 Z790 的唤醒路径。
- **隔空投送（AirDrop）与隔空播放 / 投屏（AirPlay）正常**：Broadcom 无线网卡配合 `SimpleBCM.kext`，Handoff、通用剪贴板、屏幕镜像可正常使用。
- **显卡全速驱动**：RX 6900 XT 通过设备 ID 伪装成 `0x73A2`（W6900X），Metal 3、硬件解码、多屏输出、30-bit 色深全部正常，并注入了 `PP_PhmSoftPowerPlayTable` 优化功耗曲线。
- **雷电 4 / USB 3.2 全功能**：内置 Maple Ridge 控制器，USB 端口映射按 Z790 HERO 实机定制（`SSDT-Z790-HERO-USB.aml`）。
- **CPU 电源管理**：`CPUFriend` + 自定义数据 + `CpuTopologyRebuild`（引导参数 `ctrsmt=full`）提供完整的 P/E 核拓扑与变频。
- **硬件监控**：CPU/GPU 温度、功耗、风扇转速、电压可通过 VirtualSMC 系列驱动读取。
- **音频**：USB 声卡与显卡 HDMI/DP 音频输出正常。
- **有线网络原生驱动**：I226-V 2.5G 与万兆网卡均由 macOS 内置的 DriverKit 驱动直接接管，无需第三方 kext，稳定性更好（详见下文）。

---

## 网卡驱动说明：为何不启用 AppleIGC 与 IntelLucy

`EFI/OC/Kexts` 里虽然放了 `AppleIGC.kext`（Intel I225/I226 2.5GbE）和 `IntelLucy.kext`（Intel X550/82599 万兆），但两者在 `config.plist` 中均为 `Enabled = false`。原因是 **macOS Tahoe 26.7.3 已内置原生 DriverKit 网卡驱动**，系统会自动匹配这两块板载网卡：

| 网卡 | 原生驱动 | 系统路径 |
| --- | --- | --- |
| Intel I226-V 2.5GbE | `com.apple.DriverKit-AppleEthernetE1000` | `/System/Library/DriverExtensions/com.apple.DriverKit-AppleEthernetE1000.dext` |
| Intel PRO/10000 万兆（X550/82599） | `com.apple.DriverKit-AppleEthernetIXGBE` | `/System/Library/DriverExtensions/com.apple.DriverKit-AppleEthernetIXGBE.dext` |

原生 DriverKit 驱动由 Apple 随系统维护，与内核电源管理、睡眠唤醒和网络栈的配合更稳定，因此**不需要、也不建议**再加载第三方网卡 kext——同时启用反而可能造成驱动冲突。保留这两个 kext 只是方便其他硬件配置或旧版 macOS 按需开启。

---

## USB 端口限制与 3.0 速率补丁

Z790 HERO 的 USB 控制器端口数超过 macOS 的 15 端口上限，且部分后置端口会被降速到 USB 2.0。本配置采用 **laobamac 的 USB 补丁（支持 macOS 26.2 B2）**，通过 `config.plist → Kernel → Patch` 直接给内核打补丁，**完美突破 15 端口限制并恢复 USB 3.0 速率**。该方案不依赖删除 `XhciPortLimit` Quirk 之后的端口注入 hack，属于目前最干净的解决办法。

当前启用的两条补丁（`Enabled = true`）：

| # | Identifier | Base | 作用 | Comment |
| --- | --- | --- | --- | --- |
| 1 | `com.apple.iokit.IOUSBHostFamily` | `__ZN16AppleUSBHostPort15setPortLocationEv` | 突破 15 端口限制（cmp r15d, 0x0F） | `laobamac \| Crack XHCIPortLimit \| cmp r15d, 0x0F \| 26.0+` |
| 2 | `com.apple.driver.usb.AppleUSBXHCI` | `__ZN12AppleUSBXHCI11createPortsEv` | 恢复 USB 3.0 速率（cmp eax, 0x0F） | `laobamac \| Crack XHCIPortLimit \| cmp eax, 0x0F \| 26.0+` |

![OpenCore Configurator 中的 USB 补丁配置](images/11-usb-patch.png)

> 说明：补丁界面中另外 3 条 `IOUSBHostFamily` 条目处于未启用状态（`false`），本机只启用上表这 2 条核心补丁即可正常工作；`SSDT-Z790-HERO-USB.aml` 提供定制端口映射，二者配合完成全部 USB 端口的正确识别。

---

## 机箱与散热器的屏幕支持

### Thermalright Hyper Vision 360 ARGB 水冷

冷头 LCD 屏幕在 macOS 下以 USB 显示器（`usb extscreen`）的形式枚举，ARGB 灯效由主板 AURA LED 控制器统一管理。Linux/macOS 下的屏幕内容与灯效控制可使用社区驱动：

- <https://github.com/Lexonight1/thermalright-trcc-linux/releases>

该项目的 releases 页面提供编译好的控制程序，可通过 USB 与冷头通信，设置屏幕显示内容与风扇 / 水泵灯效。

### VALKYRIE VK03 机箱 USB 触控副屏

机箱前置的 USB 触控屏在系统里枚举为 `Touch  Screen`（PUYA）与 `USBDISPLAY`（ChiZhu Tech）。专用的 macOS 触控驱动与面板程序在本人的另一个仓库：

- <https://github.com/ARMINCHEN789/VK03-Panel-For-Valkyrie-chassis-drive-VK03-For-macOS>

该驱动实现了触控输入、硬件信息页、电源控制和音乐播放信息显示，与 EFI 中的 USB 端口映射配合使用。

### 机箱实拍与整体介绍

![VALKYRIE VK03 机箱实拍](images/10-case-photo.jpg)

这台机器装在 **VALKYRIE VK03** 白色海景房机箱里，侧面与前脸均为钢化玻璃，整机走白色简约风：白色定制编织线、蓝色 ARGB 风扇与水冷排、底部进风网孔。前面板右下角内嵌的 **VK03 USB 触控副屏** 是这台机器的亮点——它显示实时时间、CPU/GPU 温度、天气、音乐封面与播放控制（上方实拍中正在显示 Audirvana 的播放界面），并支持触控操作，详细驱动见上面链接。

机箱内部三块屏幕各自独立工作，互不干扰：

- **VK03 前置触控屏**：USB 枚举为 `Touch Screen` + `USBDISPLAY`，跑上面的专属面板程序。
- **Thermalright Hyper Vision 360 ARGB 冷头 LCD**：3.4 英寸圆屏，实拍中显示 39°C 温度读数，走 USB 显示器通道。
- **ROG MAXIMUS Z790 HERO 板载副屏**：显示系统时间、日期与 CPU/GPU 温度（实拍中为 14:18 / 12/03、CPU 37°C、GPU 42°C），由主板自身固件驱动。

三者在 macOS 下同时正常枚举，是这套配置专门验证过的组合；`SSDT-Z790-HERO-USB.aml` 的端口映射保证了 USB 设备不会因 15 端口限制而丢失。

---

## Kext 列表（含功能说明）

`EFI/OC/Kexts` 目录中共 16 个 kext，以下按 `config.plist → Kernel → Add` 的加载顺序列出。状态为「未启用」的 kext 已放入目录但 `Enabled = false`，按需开启即可。

| # | Kext | 版本 | 状态 | 功能 |
| --- | --- | --- | --- | --- |
| 1 | **Lilu.kext** | 1.7.3 | 启用 | 几乎所有现代黑苹果 kext 的基础依赖，提供补丁框架与进程注入。 |
| 2 | **VirtualSMC.kext** | 1.3.9 | 启用 | 模拟 Apple SMC 芯片，为传感器、电源管理和系统自检提供底层支持。 |
| 3 | **CPUFriend.kext** | 1.3.1 | 启用 | 动态注入 CPU 电源管理数据，配合数据提供者调整频率/电压策略。 |
| 4 | **CPUFriendDataProvider.kext** | 1.0.0 | 启用 | 为 CPUFriend 提供针对 i5-14600KF 定制的电源管理配置数据（无可执行文件，纯资源 kext）。 |
| 5 | **CpuTopologyRebuild.kext** | 2.0.4 | 启用 | 重建 Intel 大小核（P-core / E-core）拓扑，配合 `ctrsmt=full` 让 macOS 正确识别 14 核 20 线程。 |
| 6 | **AppleIGC.kext** | 1.9 | 未启用 | Intel I225/I226 2.5GbE 网卡驱动。本机 I226-V 已由 macOS 原生 `DriverKit-AppleEthernetE1000` 驱动，更稳定，故无需启用。 |
| 7 | **IntelLucy.kext** | 1.1.6 | 未启用 | Intel X550/82599 等万兆（10GbE）网卡驱动。板载 PRO/10000 已由原生 `DriverKit-AppleEthernetIXGBE` 驱动，故无需启用。 |
| 8 | **RestrictEvents.kext** | 1.1.7 | 启用 | 屏蔽不受支持的硬件警告、修正内存/CPU 名称显示、阻止不必要的系统更新提示。 |
| 9 | **SMCProcessor.kext** | 1.3.9 | 启用 | VirtualSMC 插件，提供 CPU 温度、功耗、频率等传感器数据。 |
| 10 | **Applessd.kext** | 1.0 | 启用 | 补丁 kext，让第三方 NVMe SSD 与 ASMedia 存储控制器被识别为内置设备，支持休眠断连恢复。 |
| 11 | **SMCRadeonSensors.kext** | 2.5.1 | 启用 | 为 AMD Radeon（W6900X）提供 GPU 温度、功耗、风扇转速等传感器数据。 |
| 12 | **SimpleBCM.kext** | 1.2.1 | 启用（最低 macOS 23.0.0） | Broadcom 无线网卡驱动补丁，启用 802.11ac Wi-Fi、蓝牙、AirDrop 与 Handoff。 |
| 13 | **SMCSuperIO.kext** | 1.3.9 | 启用 | VirtualSMC 插件，提供主板风扇转速、电压、温度等 Super I/O 传感器数据。 |
| 14 | **DisplayBrightness.kext** | 0.0.42 | 启用 | 实验性亮度控制驱动，让外接显示器支持系统亮度调节。 |
| 15 | **BlueWakeFixup.kext** | 1.0.0 | 未启用 | 修复部分蓝牙设备在睡眠唤醒后失效的问题；如遇到蓝牙唤醒异常可开启。 |
| 16 | **IntelPowerMSR.kext** | 0.1.0 | 启用 | 通过 MSR 读取 Intel CPU 的实时功耗与频率数据，供监控软件使用。 |

### 已注入的 ACPI（SSDT）

- `SSDT-SBUS.aml` — 启用 SMBus 总线，让系统正确识别主板传感器与部分设备。
- `SSDT-Disable_Network_CNVW.aml` — 屏蔽板载 CNVi 无线设备，避免与独立 Broadcom 网卡冲突。
- `SSDT-EC.aml` — 创建虚拟嵌入式控制器（EC），macOS 必需。
- `SSDT-PLUG-ALT.aml` — CPU 电源管理插件，配合 `PluginType = 1`。
- `SSDT-RTCAWAC.aml` — 修复 RTC 唤醒与 CMOS 重置问题。
- `SSDT-PRW.aml` — 修正 Z790 的电源资源与睡眠/唤醒行为。
- `SSDT-W6900X-73A2-GPU-SPOOF.aml` — 将 RX 6900 XT 的设备 ID 伪装为 W6900X（`0x73A2`）。
- `SSDT-Z790-HERO-USB.aml` — ROG MAXIMUS Z790 HERO 的定制 USB 端口映射（解决 15 端口限制）。
- `SSDT-Z790-HERO.THB4.aml` — 雷电 4（Maple Ridge）设备定义与热插拔支持。
- `SSDT-DTPG.aml` — 启用 Debug 的 DTPG 设备，供部分工具读取。

### UEFI 驱动

`HfsPlus.efi`（HFS+ 支持）、`OpenCanopy.efi`（图形化引导界面）、`OpenRuntime.efi`（OpenCore 运行时）、`ResetNvramEntry.efi`（重置 NVRAM 工具）、`ToggleSipEntry.efi`（SIP 切换工具）。`apfs_aligned.efi` 已放入目录但默认未启用。

---

## config.plist 要点

| 项目 | 值 |
| --- | --- |
| SMBIOS | `MacPro7,1` |
| 引导参数 | `ctrsmt=full` |
| SIP | `csr-active-config = 030A0000`（部分关闭） |
| Secure Boot Model | Disabled |
| PickerMode | External |
| 三码 | **全部为空（已去除）** |
| OpenCore 版本 | 1.0.9（109-2026-11-08 Release） |
| Kernel Quirks | `XhciPortLimit`、`DisableRtcChecksum`、`CustomSMBIOSGuid`、`ProvideCurrentCpuInfo`、`PowerTimeoutKernelPanic` 等已开启 |
| Kernel Patch | laobamac USB 补丁 2 条（突破 15 端口 + 恢复 3.0 速率），另有 AppleRTC 唤醒补丁 1 条 |
| Booter Quirks | `DevirtualiseMmio`、`RebuildAppleMemoryMap`、`SetupVirtualMap`、`SyncRuntimePermissions`、`ProtectUefiServices` 等已开启 |

---

## 实机截图

所有截图均已去除敏感信息（序列号、UUID、MAC 地址、IP 地址、显示器序列号）。

| 截图 | 说明 |
| --- | --- |
| ![机箱实拍](images/10-case-photo.jpg) | VALKYRIE VK03 机箱实拍（含三块屏幕，已清除 GPS 元数据） |
| ![USB 补丁](images/11-usb-patch.png) | OpenCore Configurator 中的 laobamac USB 补丁配置 |
| ![About This Hack](images/01-about-this-hack.png) | About This Hack 系统概览 |
| ![USB 设备树](images/02-usb-tree.png) | 系统信息中的 USB 设备树，可见水冷 LCD、VK03 触控屏、AURA 控制器等 |
| ![显卡与显示器](images/03-gpu-and-displays.png) | W6900X 显卡信息与双显示器参数 |
| ![PCI 设备](images/04-pci-devices.png) | PCI 设备树，显卡、雷电、网卡 |
| ![网络](images/05-networking.png) | 网络接口与服务列表 |
| ![系统概览](images/06-system-overview.png) | 系统软件概览 |
| ![Hackintool 系统信息](images/07-hackintool-system.png) | Hackintool 系统信息页 |
| ![USB 端口映射](images/08-hackintool-usb-ports.png) | Hackintool USB 端口映射 |
| ![硬件概览](images/09-hardware-overview.png) | 硬件概览（系统信息） |

---

## 使用说明

1. 下载本仓库的 EFI 文件夹（或 Code → Download ZIP）。
2. 用 OpenCore Configurator / ProperTree 打开 `EFI/OC/config.plist`，`Clean Snapshot` 后确认所有 kext、ACPI、Driver 都能找到对应文件。
3. **生成属于你自己的三码**：`PlatformInfo → Generic` 中的 `MLB`、`SystemSerialNumber`、`SystemUUID`、`ROM` 必须填写你自己的值；本机可保持 `Automatic = true` 让 OpenCore 自动生成。
4. 将 EFI 分区 FAT32 格式化，把整个 `EFI` 文件夹拷贝进去。
5. BIOS 建议：关闭 Secure Boot、开启 Above 4G Decoding / Resizable BAR（按需）、关闭 VT-d（或配合 `DisableIoMapper`）、开启 XMP。
6. 首次安装建议使用 `RestrictEvents` 与 `CpuTopologyRebuild`，安装完成后再按需启用万兆网卡等可选驱动。

---

## 免责声明

本 EFI 针对上述具体硬件配置定制，不保证在其他主板上开箱即用。请遵守 macOS 软件许可协议，本项目仅供学习与研究使用。公开分享前请务必清空自己的三码与敏感信息。
