# ASUS TUF Gaming A14 FA401UU — macOS Tahoe OpenCore EFI

适用于 **ASUS TUF Gaming A14 FA401UU** 的 OpenCore 配置存档，当前测试系统为 **macOS Tahoe 26.7.3 (25G342)**。

> [!WARNING]
> 这是一个针对单一硬件平台整理的实验性 EFI，不是通用 AMD 笔记本配置。不同 BIOS、网卡、屏幕或硬件批次可能需要重新生成 ACPI、USB 映射和 SMBIOS。使用前务必备份现有 EFI，并保留 Windows Boot Manager。

## 测试环境

| 项目 | 配置 |
|---|---|
| 笔记本型号 | ASUS TUF Gaming A14 FA401UU |
| CPU | AMD Ryzen 7 8845H，8 核 16 线程 |
| 内置核显 | AMD Radeon 780M |
| 独立显卡 | NVIDIA GeForce RTX 4050 Laptop GPU，6 GB |
| 内存 | 16 GB |
| macOS | macOS Tahoe 26.7.3，Build 25G342 |
| SMBIOS | `MacBookPro16,2` |
| OpenCore | 1.0.8 Release |
| 显示输出 | NVIDIA RTX 4050；需自行安装 NullMoth 驱动 |
| 状态 | 实验性、仅供同型号机器参考 |

## 已测试与已知限制

### 当前可用

- 使用 OpenCore 启动并进入 macOS Tahoe 桌面。
- 内置触摸板在当前机器上可正常使用。
- 安装 NullMoth 驱动后，由 NVIDIA RTX 4050 驱动内置屏及外接显示输出。

### 已知问题

- **睡眠功能不可用。** 请关闭自动睡眠，避免休眠后黑屏或无法唤醒。
- **内置 Radeon 780M 未驱动。** 当前显示输出依赖 NVIDIA RTX 4050，不能把本配置当作 Radeon 核显 EFI 使用。
- **USB 映射尚未完成。** 当前使用 `USBToolBox.kext` + `UTBDefault.kext`，没有针对本机端口的完整自定义映射。USB 存储、U 盘和 2.4 GHz 无线接收器仍可能出现识别慢、读取不稳定或偶发无响应。
- **无线网卡配置与本机硬件绑定。** 包内包含 WCN6855 相关 Wi-Fi/蓝牙 kext 和属性；更换 M.2 网卡时必须停用或替换对应 kext。
- 音频、摄像头、读卡器等外设未在 README 中逐一承诺；请以同型号实机测试为准。

## NVIDIA 驱动不包含在本仓库中

本 EFI **不携带 NVIDIA / NullMoth 驱动、安装器、恢复工具或 NVIDIA 专用启动参数**，避免把系统驱动和第三方 EFI 工具混在分享包里。

请自行从官方渠道获取 **NullMoth 1401** 并完成安装：

- 官方站点：<https://nullmothsystems.com/>
- 使用 1401 安装器，让它检测当前实际启动的 OpenCore EFI 和 ESP。
- 安装器会向系统写入驱动文件，并可能修改 EFI 中的 `config.plist`、添加启动参数或恢复工具。**运行安装器前请再次备份 EFI。**
- 不要从本仓库或其他非官方来源下载、转存或再分发 NullMoth 驱动包。
- NullMoth 驱动带有其自身的非商业许可和第三方许可证；使用与再分发条件以官方说明为准。

> 由于 780M 未驱动、EFI 又不包含 NVIDIA 驱动，请在安装 NullMoth 前准备好可恢复的 EFI 备份和备用启动方式。首次安装 macOS 或驱动异常时，本仓库不能替代 NullMoth 官方安装说明。

## 使用前必须生成自己的 SMBIOS

本仓库已移除个人五码中的唯一标识。以下字段被清空：

- `SystemSerialNumber`
- `MLB`
- `SystemUUID`
- `ROM`（置为 6 个零字节）

`SystemProductName` 保留为公开目标机型 `MacBookPro16,2`。首次启动前，请使用 GenSMBIOS、OCAT 或 OpenCore Configurator 生成自己的 SMBIOS 信息并写入 `EFI/OC/config.plist`：

1. 选择 `MacBookPro16,2`。
2. 生成新的 Serial、MLB 和 SystemUUID。
3. ROM 建议使用有线网卡 MAC 地址的最后 6 字节；没有可用 MAC 时不要直接沿用他人的 ROM。
4. 不要把自己的 Serial、MLB、SystemUUID、ROM 或生成的 EFI 再次公开上传。

此外，原机的 `bluetoothInternalControllerInfo` 和旧版 `config.plist` 备份均已从分享包移除。

## 安装

1. 备份当前可启动 EFI，并确认 ESP 中 `EFI/Microsoft` 完整存在。
2. 将本仓库的 `EFI/BOOT` 和 `EFI/OC` 合并到 FAT32 ESP。不要覆盖或删除 Windows 的 `EFI/Microsoft`。
3. 在 BIOS 中将 OpenCore 所在磁盘设为启动项；如使用双启动，保留 Windows Boot Manager。
4. 进入 macOS 后安装官方 NullMoth 1401，再按官方说明重启。
5. 关闭自动睡眠，并完成 USB 端口映射后再长期使用 USB 存储设备。

## 目录结构

```text
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/
    ├── Drivers/
    ├── Kexts/
    ├── Resources/
    ├── OpenCore.efi
    └── config.plist
```

分享包中的 `BOOTx64.efi` 已替换为 OpenCore 1.0.8 官方 Bootstrap。原始 ESP 中的 `EFI/Boot/bootx64.efi` 实际是 Windows Boot Manager 的副本，未作为本仓库的 OpenCore 启动文件使用。

未包含：

- `EFI/Microsoft` 下的 Windows Boot Manager 文件。
- 原机 `config.plist.bak.*` 历史配置。
- NullMoth 驱动、`NullMothSafe.efi`、NVIDIA 专用启动参数。
- 任何个人 SMBIOS 唯一标识。

## 重要安全设置

当前配置为 Hackintosh/第三方 GPU 场景，包含以下设置：

- `SecureBootModel = Disabled`
- SIP 已关闭（`csr-active-config` 非 Apple 默认值）
- AMFI 放宽：`amfi=0x80`、`amfi_get_out_of_my_way=0x1`
- 开启 verbose 启动和调试参数

这些设置会降低系统安全边界，不建议在存放敏感资料或作为唯一工作机的环境中使用。

## 校验

- 配置已使用 **OpenCore 1.0.8 `ocvalidate`** 检查，无结构错误。
- 分享版不保证在其他 FA401UU 批次上无需修改即可启动。
- `EFI-SHA256SUMS.txt` 可用于校验 EFI 文件完整性。

## 第三方组件

本配置使用或引用了以下项目的组件，版权和许可证归各自作者所有：

- OpenCorePkg、Lilu、VirtualSMC、WhateverGreen、AppleALC、NVMeFix、RestrictEvents、BlueToolFixup、BrightnessKeys、AppleMCEReporterDisabler（Acidanthera 及相关作者）
- USBToolBox / UTBDefault
- VoodooI2C、VoodooI2CHID、VoodooPS2Controller
- SimpleHDA
- AMFIPass
- WCN6855 Wi-Fi/蓝牙相关 kext
- ItlXhciKick、IntelBTPatcher

本仓库不对上述第三方二进制重新授权。使用、修改或再分发前请核对各项目原始许可证。

## 免责声明

本项目仅用于同型号硬件的研究、备份和实验。作者不对数据丢失、系统损坏、双启动失效、保修问题或第三方驱动许可问题承担责任。请自行备份并承担使用风险。
