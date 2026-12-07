# ASUS TUF Gaming A14 FA401UU — macOS Tahoe OpenCore EFI

适用于 **ASUS TUF Gaming A14 FA401UU** 的 OpenCore 配置存档，当前测试系统为 **macOS Tahoe 26.7.3 (25G342)**。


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
- 安装 NullMoth 驱动后，由 NVIDIA RTX 4050 驱动内置屏及外接显示输出。

### 已知问题

- **睡眠功能不可用。** 请关闭自动睡眠，避免休眠后黑屏或无法唤醒。
- **内置 Radeon 780M 未驱动。** 当前显示输出依赖 NVIDIA RTX 4050，不能把本配置当作 Radeon 核显 EFI 使用。
- **无线网卡配置与本机硬件绑定。** 包内包含 WCN6855 相关 Wi-Fi/蓝牙 kext 和属性；更换 M.2 网卡时必须停用或替换对应 kext。
- 音频、摄像头、读卡器等外设未在 README 中逐一承诺；请以同型号实机测试为准。

## NVIDIA 驱动不包含在本仓库中

本 EFI **不携带 NVIDIA / NullMoth 驱动、安装器、恢复工具或 NVIDIA 专用启动参数**，避免把系统驱动和第三方 EFI 工具混在分享包里。

请自行从官方渠道获取 **NullMoth 1401** 并完成安装：

- 官方站点：<https://nullmothsystems.com/>
- 使用 1401 安装器，让它检测当前实际启动的 OpenCore EFI 和 ESP。
