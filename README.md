# AirBridge Lite

**让 Mac、HomePod 与兼容的蓝牙音箱组成一套可控音响。**

AirBridge Lite 是一款轻量级 macOS 菜单栏音频工具。它将 Mac 系统声音传输至 HomePod，让 Mac 内置扬声器参与播放；自 v0.4 起，预览版还支持连接一台兼容的蓝牙立体声音箱。以自动同步调度、低延迟和简洁的操作为核心，无需注册账户或付费订阅。

> **推荐稳定版：v0.3.0** · **最新预览版：v0.4.2** · macOS 14.2+ · Apple Silicon (ARM64)

**[⬇️ 下载稳定版 v0.3.0](https://github.com/ZhuxunChen/AirBridgeLite/raw/refs/heads/main/dist/AirBridgeLite-0.3-macOS-arm64.zip)** · **[⬇️ 下载最新预览版 v0.4.2](https://github.com/ZhuxunChen/AirBridgeLite/releases/download/v0.4.2/AirBridgeLite-0.4.2-macOS-arm64.zip)** · [全部版本](https://github.com/ZhuxunChen/AirBridgeLite/releases)

## 核心功能

| 功能 | 说明 |
| --- | --- |
| 🔊 HomePod + Mac 双输出 | 稳定版已支持单台 HomePod 与 Mac 内置扬声器协同播放，也可选择仅 HomePod。 |
| 🔉 蓝牙混播（v0.4+ 预览） | 选择一台已配对的兼容蓝牙立体声输出设备，与 HomePod、可选 Mac 内置扬声器共同播放。采用通用 Core Audio 设备接口，不限定品牌。 |
| ⏱️ 自动同步调度 | 结合发送时间轴、接收端延迟报告及本机输出时钟，减少手动校准。蓝牙额外缓冲可能需要少量微调。 |
| 📶 低延迟 | 低延迟、均衡、稳定三档；v0.4 预览版提供实验性超低延迟配置。先减少各链路可控延迟，再进行必要的对齐。 |
| 🎚️ 音量管理 | 菜单栏总音量与分路音量；v0.4.1 改进 Mac、蓝牙原生音量读写，v0.4.2 增加系统音量键与控制中心的组音量联动机制。 |
| ⚡ 轻量交互 | 菜单栏发现和连接 HomePod，选择已配对蓝牙设备，调节音量、延迟档位及断开。无需复杂窗口。 |
| 🛡️ 恢复与隐私 | 连接异常、断开、退出或正常睡眠时恢复本机播放；音频用于当前播放会话，不保存录音，无需麦克风校准。 |

## 下载安装

| 版本 | 状态 | App 下载 | 版本说明与对应源码 |
| --- | --- | --- | --- |
| v0.3.0 | **Stable · 推荐** | [macOS ARM64 ZIP](https://github.com/ZhuxunChen/AirBridgeLite/raw/refs/heads/main/dist/AirBridgeLite-0.3-macOS-arm64.zip) | [Release](https://github.com/ZhuxunChen/AirBridgeLite/releases/tag/v0.3.0) |
| v0.4.0 | Pre-release · 蓝牙混播初版 | [macOS ARM64 ZIP](https://github.com/ZhuxunChen/AirBridgeLite/releases/download/v0.4.0/AirBridgeLite-0.4-macOS-arm64.zip) | [说明](https://github.com/ZhuxunChen/AirBridgeLite/releases/tag/v0.4.0) · [源码 ZIP](https://github.com/ZhuxunChen/AirBridgeLite/releases/download/v0.4.0/AirBridgeLite-0.4-source.zip) |
| v0.4.1 | Pre-release · 独立音量修订 | [macOS ARM64 ZIP](https://github.com/ZhuxunChen/AirBridgeLite/releases/download/v0.4.1/AirBridgeLite-0.4.1-macOS-arm64.zip) | [说明](https://github.com/ZhuxunChen/AirBridgeLite/releases/tag/v0.4.1) · [源码 ZIP](https://github.com/ZhuxunChen/AirBridgeLite/releases/download/v0.4.1/AirBridgeLite-0.4.1-source.zip) |
| v0.4.2 | **Pre-release · 最新预览** | [macOS ARM64 ZIP](https://github.com/ZhuxunChen/AirBridgeLite/releases/download/v0.4.2/AirBridgeLite-0.4.2-macOS-arm64.zip) | [说明](https://github.com/ZhuxunChen/AirBridgeLite/releases/tag/v0.4.2) · [源码 ZIP](https://github.com/ZhuxunChen/AirBridgeLite/releases/download/v0.4.2/AirBridgeLite-0.4.2-source.zip) |

### 使用方法

1. 使用 Apple Silicon Mac（macOS 14.2 或更新版本），选择上表对应 App ZIP。使用蓝牙混播请下载 v0.4.2 预览版。
2. 退出仍在运行的旧版本，再解压并打开 AirBridge Lite App；可将其放入“应用程序”，但建议保留稳定版以便回退。
3. 按 macOS 提示允许系统音频及本地网络访问。Mac 与 HomePod 应处于同一局域网。使用蓝牙时，先在系统设置中连接蓝牙音箱。
4. 在菜单栏点击 AirBridge，选择 HomePod 及需要的输出。预览版可选择蓝牙音箱、选用蓝牙直出或与 HomePod 共同播放，并按需要启用 Mac 内置扬声器。
5. 先用默认延迟档，确认各路有声后，再尝试低延迟档或调整蓝牙微调。各路音量可分别设置；v0.4.2 在默认输出提供可读硬件音量时支持系统音量联动；否则请使用菜单栏总音量。
6. 不再使用时从菜单栏断开连接，恢复本机正常输出。

发布包已通过本地临时签名验证，尚未进行 Apple 公证。首次启动请按 macOS 正常安全提示操作。每个 Release 提供对应 App 及源码 SHA-256，可核对下载文件。

## 迭代记录

### v0.1 · 基础连接
- 从菜单栏发现、连接单台 HomePod，建立系统音频采集及无线发送链路。
- 引入低延迟、均衡、稳定三档，以及连接超时、一键断开与声音恢复。

### v0.2 · 双扬声器播放
- 新增 HomePod + Mac 同时输出。
- 引入本机补偿缓冲、硬件延迟扣除、回采排除及手动微调。

### v0.3 · 自动时间轴与音量管理（稳定版）
- 本机播放跟随发送端实际 PCM 包与预计播放时刻，结合接收端报告自动调度，替代固定手动延迟。
- 新增总音量、HomePod 和 Mac 独立音量；加强时钟中断检测、睡眠前恢复及回采防护。
- macOS ARM64 构建、C 数值测试、6 项 Rust 测试、签名验证通过；已有 Mac + HomePod 实机使用反馈正常。

### v0.4 · 通用蓝牙混播（0.4.0，预览版）
- 扩展至通用蓝牙立体声输出设备，引入蓝牙直出、HomePod/蓝牙/Mac 共享时间轴及实验性超低延迟选项。
- 已知问题：实机反馈 Mac 初始无声后恢复，Mac 与蓝牙独立音量偏差。三路真实声学延迟尚未完成测量。

### v0.4.1 · 独立音量修订（预览版）
- Mac 与蓝牙独立音量优先使用设备原生音量和回读，必要时软件增益回退，避免应用重复叠加增益。
- 已知问题：系统音量键及控制中心未联动整个播放组。

### v0.4.2 · 系统音量联动（最新预览）
- 观察系统默认物理输出的音量变化，按比例调整播放组，保留分路独立音量。
- 增加组静音与恢复、默认设备变化重新建立基准，以及防止自身写入引起反馈循环的机制。
- 保持现有播放时间轴不变。对不提供可读音量属性的设备保留菜单栏总音量。
- ARM64 App 构建、Swift 类型与两套音量回归测试、3 套 C 数值测试、9 项 Rust 测试、回环重测及签名检查通过。系统键/控制中心、蓝牙与 Mac 实际音量联动仍待真机验证。

## 实现架构

- **界面：** Swift / AppKit 原生菜单栏。
- **采集与渲染：** Core Audio Process Tap、C 时间轴与缓冲实现，针对本机输出的硬件时序进行调度。
- **传输：** Rust 无线发送组件，结合接收端报告及实际发送计划。
- **v0.4 预览：** 独立蓝牙输出、共同播放时钟与设备延迟估计；在硬件允许时使用原生音量。
- **v0.4.2：** 系统输出音量观察、组比例控制、分路独立控制与回执防循环。

## 兼容性与限制

稳定版针对单台 HomePod + Mac；v0.4.x 在此基础上增加一台兼容蓝牙输出。尚未支持多台 HomePod 组网或任意数量的蓝牙音箱。实际绝对延迟和相对同步误差由音箱、蓝牙编码和系统缓冲、Wi-Fi 及环境决定；不保证零毫秒延迟、全部设备兼容或所有配置的声学同步效果。选择稳定版可保留 0.3 的已验证使用路径。

## 源码与构建

本仓库保留各代源码快照，每个 Release 另附对应版本的源码及校验值。macOS 源码构建需要 Xcode Command Line Tools、Rust 和 Python 3；解压对应源码 ZIP 后运行 `bash build-mac.sh`。第三方组件许可与声明随对应源码和发布包提供；0.4.x 包含 Nyx Refrain (MIT) 及 Microsoft Fluent Emoji (MIT) 的许可与署名。
