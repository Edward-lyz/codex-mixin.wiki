# Codex Mixin Wiki

Codex Mixin 是一个 Rust 本地网关、CLI 和原生 macOS 菜单栏 App。它把 OpenRouter、DeepSeek、Baidu OneAPI、AWS Bedrock 及自建 OpenAI / Anthropic 兼容服务接入官方 Codex，同时保留 ChatGPT 登录、官方 GPT 模型和 Codex 原生交互。

本 Wiki 面向实际使用和运维。第一次使用建议按下面顺序阅读：

1. [产品展示](Product-Tour)
2. [安装](Installation)
3. [快速开始](Quick-Start)
4. [Provider 与模型](Providers-and-Models)
5. [客户端集成](Client-Integrations)
6. [配置备份与恢复](Configuration-Backup-and-Restore)

## 按场景选择入口

| 场景 | 推荐入口 |
| --- | --- |
| 本地 macOS | 菜单栏 App |
| Linux 桌面或 SSH | 无参数启动的全屏 TUI |
| 远端服务器 | TUI，或导入配置备份后使用 CLI |
| 自动化与 CI | `--no-tui` 和稳定 subcommand |
| 故障恢复 | `doctor`、运行日志和本 Wiki 的排障页 |

## 主要文档

- [产品展示](Product-Tour)：macOS、TUI、Fusion、移动端和 About 的完整截图。
- [安装](Installation)：发布包、平台要求和首次启动。
- [快速开始](Quick-Start)：macOS、Linux、SSH 和远端机器的完整配置流程。
- [配置备份与恢复](Configuration-Backup-and-Restore)：Base64 备份、安全边界和跨机器迁移。
- [Provider 与模型](Providers-and-Models)：预设、自定义协议、模型发现和能力探测。
- [客户端集成](Client-Integrations)：Codex、Claude Code、DSH、OpenCode 和 Pi。
- [Fusion](Fusion)：多模型编排与按时间轮转。
- [CLI 参考](CLI-Reference)：脚本和无交互环境使用的命令。
- [数据与安全](Data-and-Security)：本地文件、密钥、网络边界和恢复点。
- [排障](Troubleshooting)：诊断顺序、日志和常见错误。
- [常见问题](FAQ)：使用边界与行为解释。

## 关键安全提示

Codex Mixin 的工作配置会在本机加密存储。导出的配置备份使用 Base64 编码，**不是加密**，其中包含 Provider API Key、AWS 凭据和本地客户端访问密钥。只应通过可信渠道传输，并按密钥文件保管。

项目主页：[github.com/Edward-lyz/codex-mixin](https://github.com/Edward-lyz/codex-mixin)
