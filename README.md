# AirBridge Lite

**让 Mac 和 HomePod 成为一套音响。**

AirBridge Lite 是一款轻量级 macOS 菜单栏音频工具。它将 Mac 的系统声音通过本地网络发送至 HomePod，同时支持 Mac 内置扬声器协同播放。以自动同步、低延迟和简单的操作为核心，不需要账户、付费订阅或繁琐的界面。

> 当前版本：**v0.3.0** · macOS 14.2+ · Apple Silicon (ARM64)

**[⬇️ 直接下载 AirBridge Lite v0.3.0（macOS ARM64 · ZIP）](https://github.com/ZhuxunChen/AirBridgeLite/raw/refs/heads/main/dist/AirBridgeLite-0.3-macOS-arm64.zip)** · [发布说明](https://github.com/ZhuxunChen/AirBridgeLite/releases/latest) · [版本记录](https://github.com/ZhuxunChen/AirBridgeLite/releases)

## 核心功能

| 功能 | 说明 |
| --- | --- |
| 🔊 双扬声器输出 | HomePod 与 Mac 内置扬声器同时播放，也可切换仅 HomePod 模式。 |
| ⏱️ 自动同步 | 两路输出使用同一个发送端播放时间轴，结合接收端延迟报告与 Mac 硬件延迟调度，减少手动校准。 |
| 📶 三档低延迟配置 | 低延迟、均衡、稳定，兼顾响应速度与网络稳定性。 |
| 🎚️ 独立音量控制 | 总音量、HomePod 音量、Mac 扬声器音量分开调节；兼容内置输出支持的系统音量键。 |
| ⚡ 一键连接 | 自动发现局域网音箱，直接从菜单栏选择并连接。 |
| 🛡️ 自动恢复 | 连接异常、退出或睡眠时恢复正常本机声音。 |
| 🍃 轻量与隐私 | 原生菜单栏界面，应用压缩包约 1.44 MiB；音频在当前播放会话处理，不保存录音。 |

## 下载与使用

1. 在 [Releases](https://github.com/ZhuxunChen/AirBridgeLite/releases/latest) 下载 **AirBridgeLite-0.3-macOS-arm64.zip**。
2. 解压并打开 AirBridge Lite.app，可将应用拖入“应用程序”。
3. 按 macOS 提示授权系统音频及本地网络访问。Mac 与 HomePod 保持在同一局域网。
4. 在菜单栏点击 AirBridge，选择 HomePod。默认开启 Mac + HomePod 自动时间轴模式。
5. 根据需要调节音量或选择其他延迟档位，断开后恢复 Mac 的正常输出。

当前应用为个人测试构建，已通过本地签名检查，尚未进行 Apple 公证。请按照 macOS 的正常安全提示操作。

## 三代迭代日志

### v0.1 — 基础连接
- 从菜单栏发现、连接单台 HomePod；建立系统音频采集及无线发送链路。
- 引入低延迟、均衡、稳定三种传输配置。
- 实现连接超时处理、一键断开和本机声音恢复。

### v0.2 — 双扬声器播放
- 新增 HomePod + Mac 扬声器同时播放模式。
- 加入本机延迟补偿缓冲、硬件延迟扣除和回采排除。
- 支持本机延迟手动微调，解决双输出的初步对齐问题。

### v0.3 — 自动时间轴与完整音量操作
- 重构本机输出链路：不再分别从采集缓冲猜测延迟，而是跟随发送端实际 PCM 包与计划播放时刻。
- 结合接收端 SETUP 延迟信息和本机硬件播放时间，实现自动同步调度。
- 新增总音量、HomePod 独立音量、Mac 独立音量，移除手动固定延迟设置。
- 新增音量调整回执与同步时钟中断检测；加强睡眠前恢复、失效安全和回采防护。
- 通过 macOS ARM64 编译、C 时间轴/缓冲数值测试、6 项 Rust 协议与时钟测试及签名验证；当前 Mac + HomePod 配置已实机反馈正常。

## 实现架构

```text
Mac 系统声音 ── Core Audio Tap ── 发送端 PCM 队列
                                    │
                     共同播放时间轴 / 接收端延迟信息
                              ┌─────┴─────┐
                          HomePod     Mac 内置扬声器
                          网络输出      定时本机输出
```

- **界面：** Swift / AppKit 原生菜单栏。
- **音频：** Core Audio、C 无锁缓冲与按时间戳的本机渲染。
- **传输：** Rust 发送组件；接收端渲染延迟信息用于调度。
- **构建：** GitHub Actions macOS ARM64 手动构建、测试及签名校验。

## 兼容性与后续方向

当前版本针对单台 HomePod + Mac 的组合。实际绝对延迟与同步误差依赖音箱、网络及系统环境，暂不承诺零毫秒延迟。后续方向包括多 HomePod 共同时间轴、左右声道分配与更完善的系统级音画延迟报告。

## 源码与构建

每代源码都在仓库中保存快照，v0.3 对应源码亦附于 [v0.3.0 Release](https://github.com/ZhuxunChen/AirBridgeLite/releases/tag/v0.3.0)。macOS 构建需要 Xcode Command Line Tools、Rust 和 Python 3；解压源码后运行 `bash build-mac.sh`。第三方组件许可与声明包含于源码和发布包内。
