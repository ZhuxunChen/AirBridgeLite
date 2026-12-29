# AirBridge Lite · 0.5.2 Midnight 实验版

> **独立实验分支 · 非正式 Release · macOS 14.2+ · Apple Silicon (ARM64)**  
> 稳定版与此前预览版保持不变，可在 [main 分支](https://github.com/ZhuxunChen/AirBridgeLite/tree/main) 或 [Releases](https://github.com/ZhuxunChen/AirBridgeLite/releases) 获取。

**让 Mac、HomePod 和兼容的蓝牙音箱组成一套可控音响。**  
0.5.2 Midnight 以原生、轻量、易用为设计目标，将设备连接、分路音量和 HomePod 灯效集中在紧凑的菜单栏控制台中。

## 下载 · Download

| 文件 | 链接 |
| --- | --- |
| 0.5.2 Midnight ARM64 App | [下载 ZIP](https://github.com/ZhuxunChen/AirBridgeLite/raw/refs/heads/experiment/homepod-glow-ui-052/AirBridgeLite-0.5.2-Midnight-macOS-arm64.zip) |
| 最终对应源码 · Final source | [下载 ZIP](https://github.com/ZhuxunChen/AirBridgeLite/raw/refs/heads/experiment/homepod-glow-ui-052/AirBridgeLite-0.5.2-GlowUI-midnight-source-swiftcompat.zip) |
| 构建与验证记录 · Validation | [查看记录](AirBridgeLite-0.5.2-Midnight-build-validation.md) |

SHA-256:
- App ZIP: `b0150ee4c26fcef58f8df3eea1443ee256c98f1452ef94e5b93b158fdbc23191`
- Source ZIP: `d7d66d584339515b34400e6fb5eae4f5777d0218ddaa8a5b072d98923f132a49`

## 0.5.2 新变化

- **轻量原生控制台**：默认约 414×560，SwiftUI 双标签页「连接与混音 / 灯效」，支持 macOS 浅色/深色、键盘焦点和系统减少动态效果；状态切换短动画，无常驻循环动画或网页框架。
- **一键连接**：首次手动选定设备，后续快速连接只匹配已发现的精确设备名称与 endpoint，支持取消、断开和恢复本机播放；右键保留高级菜单。
- **紧凑混音**：清晰显示当前连接路线、总音量和分路音量，保留蓝牙残余微调、系统音量键联动和原有同步调度。
- **HomePod Glow 灯效界面**：多色渐变预设、1–3 色自由配色、夜间暗蓝、音乐节奏联动和 Apple Music / Spotify 封面跟随；颜色明暗用于图片色板，不是物理硬件亮度控制。节奏由支持 Sound Glow 的 HomePod 原生处理。
- **原创午夜图标**：以 Mac 和 HomePod 为灵感的新 App 图标。界面借鉴开源 macOS 工具的通用交互思路，不复用其源码或素材。

## 安装和使用

1. 下载 ARM64 ZIP，解压，打开独立的 `AirBridgeLite052GlowUITest.app`。建议先退出其他 AirBridge Lite 版本，保留旧版供回退。
2. 首次打开按 macOS 正常安全提示操作；本包为 ad-hoc 本地签名，未进行 Apple 公证。
3. 在系统提示时授予所需的系统音频和本地网络权限。Mac 与 HomePod 使用同一局域网；如需兼容蓝牙音箱请先在系统设置配对。
4. 左键点击菜单栏图标打开控制台，首次选择设备；以后可使用一键连接。确认各路有声再调整延迟、混音及分路音量。
5. 在支持声音光晕的 HomePod 上启用家庭 App 的 Sound Glow，并在「灯效」页尝试色板。封面跟随可能需要 Music 自动化权限；可先使用普通色板。关闭时从控制台断开。

## 构建和验证

- 本次 0.5.2 原生 Swift/C 全新本机 ARM64 编译；解决 Swift 6.4.4 下仅测试入口的主线程 actor 隔离报错。
- 完整 Swift 类型检查、六组原生合成回归、dashboard smoke test、图标、Info.plist、ARM64 及压缩包解包后深度严格签名验证通过。
- Rust transport 复用已通过此前 0.5.0 CI 回归的 ARM64 二进制；完整 192 个 vendor 文件、Cargo.lock 与 prepare_sender.py 均逐字节一致，复制前后 transport SHA-256 一致并在本机通过 `--help`。本次没有重新本地运行 Rust 测试。详见验证记录。
- 若自行编译修复后的源码，解压后用 macOS 14.2+、Xcode Command Line Tools、Python 3、Rust/Cargo 运行 `bash build-mac.sh`；该脚本构建及签名，不安装 App，不连接设备。没有订阅或额外付费 API。
- **真实 HomePod 灯效、蓝牙输出以及声学同步效果尚未进行 0.5.2 实物验证。** 不保证灯光颜色、亮度、时间、设备兼容性或零毫秒延迟。只有支持 Sound Glow 的 HomePod 且启用相关系统功能才可尝试；不应将色板明暗解读为直接控制 LED。

## English overview

AirBridge Lite is a lightweight native macOS menu-bar tool for coordinating Mac speakers, a HomePod, and a compatible paired Bluetooth stereo output. **0.5.2 Midnight** is an independent experimental build, with a compact two-tab SwiftUI dashboard, exact-device one-click reconnect, concise mixer rows, short state animations with Reduce Motion support, redesigned gradient Glow palettes, custom colors, artwork following and an original Mac + HomePod-inspired icon.

**Requirements:** Apple Silicon Mac (arm64), macOS 14.2 or newer. Download and unzip the App above, quit any other version, then open the independent test App and grant only the requested system-audio/local-network permissions. Pair any Bluetooth output in macOS first. Sound Glow requires compatible HomePod software and the Home app setting. Artwork dimming is not a direct hardware LED control.

The native Swift/C application was rebuilt locally and passed the six native regressions, dashboard smoke test, bundle architecture, icon/plist and strict code-sign verification. The Rust transport was reused from the prior CI-tested 0.5.0 build because its 192 vendor files, lockfile and preparation script are identical; its digest and local CLI help were verified. Rust tests were not rerun locally. The App is ad-hoc signed, not notarized. No physical HomePod lighting, Bluetooth playback or acoustic synchronization was tested for this build. No guaranteed zero-delay or device compatibility claims are made.

## 历史版本与架构 · Previous versions

下方保留项目原有介绍及历史发布记录。以下 0.4.2 指上一代预览版，不是本实验分支当前的 0.5.2。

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

