# Codex Mixin Wiki

Codex Mixin 让官方 Codex 用上 OpenRouter、DeepSeek、Baidu OneAPI、AWS Bedrock，以及自建的 OpenAI / Anthropic 兼容服务。它在本机运行一个 Rust 网关，Codex 的 ChatGPT 登录、官方 GPT 模型和原生交互都照常可用。macOS 上有菜单栏 App，Windows 上有桌面 App，Linux 和远端机器可以用全屏 TUI 或 CLI。

第一次使用，建议按 [产品展示](Product-Tour)、[安装](Installation)、[快速开始](Quick-Start) 的顺序看，其余页面按需查阅。

## 用哪个入口

| 场景 | 入口 |
| --- | --- |
| 本地 macOS | 菜单栏 App |
| 本地 Windows | 桌面 App 和系统托盘 |
| Linux 桌面或 SSH | 直接运行 `codex-mixin`，打开全屏 TUI |
| 远端服务器 | TUI，或导入配置备份后用 CLI |
| 脚本和 CI | `--no-tui` 加 subcommand |
| 出了问题 | `doctor`、运行日志和 [排障](Troubleshooting) |

## 页面索引

- [产品展示](Product-Tour)：macOS、TUI、Fusion、移动端和 About 的截图。
- [安装](Installation)：下载哪个包、系统要求、第一次启动。
- [快速开始](Quick-Start)：在 macOS、Linux、SSH 和远端机器上完成配置。
- [配置备份与恢复](Configuration-Backup-and-Restore)：导出、导入和跨机器迁移。
- [Provider 与模型](Providers-and-Models)：预设、自定义协议、模型发现和能力探测。
- [客户端集成](Client-Integrations)：接入 Codex、Claude Code、DSH、OpenCode 和 Pi。
- [Fusion](Fusion)：多模型编排和按时间切换模型。
- [官方模型清单](Official-Model-Catalog)：官方模型从哪里来、怎么刷新。
- [ECH、日志与 TUN](ECH-GPT-Access)：实验功能，用 ECH 连接官方 GPT。
- [CLI 参考](CLI-Reference)：常用命令。
- [数据与安全](Data-and-Security)：本地文件、密钥和网络边界。
- [排障](Troubleshooting)：检查顺序、日志和常见错误。
- [常见问题](FAQ)：用户群里问得最多的问题。

## 关于配置备份

本机的工作配置是加密存储的，但 `config export` 导出的备份只做了 Base64 编码。备份里有 Provider API Key、AWS 凭据和本地客户端密钥，任何人拿到都能解开，请按密钥文件保管。

项目主页：[github.com/Edward-lyz/codex-mixin](https://github.com/Edward-lyz/codex-mixin)
