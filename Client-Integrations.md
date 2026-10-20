# Agent 接入

在控制台或 Web 面板打开 Agent 页面，查看安装状态、版本与接入状态，执行连接、恢复和支持的版本升级操作。

目录收录 **50 款 Agent，默认发布包支持 38 款配置接入与恢复**。接入不等于安装客户端，请先安装对应 Agent；扩展依赖、账号与功能限制仍由客户端决定。

## Codex：选择接入模式

| 模式 | 适用场景 |
| --- | --- |
| 官方账号模式 | 保留 ChatGPT 登录、官方 GPT 与自定义模型，通常推荐 |
| 仅自定义模型模式 | 没有官方账号，或只使用第三方模型 |

v0.7.4 通过独立配置注入接入 Codex，不再要求额外安装官方 CLI，不自动修改历史会话数据库。接入后重启 Codex App，或打开新的 Codex CLI 会话。

## 其他客户端

在 Agent 页面选择 Claude Code、Claude Desktop、DSH、OpenCode、Pi 等已安装客户端并接入。Claude Desktop 支持的是 **Code 标签页**，保留 Claude.ai 登录。

v0.7.4 新增 Cline CLI/SDK、VSCodium、Reasonix、MiniMax Code、Command Code、FX、Empryo 和 Ante。Cline 适配针对 CLI/SDK，VSCodium 需要兼容的已安装 Copilot Chat 扩展；不能由配置适配推断所有发行方式都可用。

Gemini 协议与 Antigravity 供应商已支持，但这不等于 Gemini CLI、Antigravity 客户端已支持网关接入。完整支持范围和限制见 [接入契约](https://github.com/Edward-lyz/codex-mixin/blob/main/docs/agent-integration-contracts.md)。

## 恢复配置

在 Agent 页面断开对应客户端。Mixin 只撤销托管改动，保留无关设置；检测到托管字段被外部修改时会报告冲突，不强行覆盖。恢复后重启客户端。

退出 App、关闭控制台和停止网关都不代替断开接入。

## CLI 对照

```bash
codex-mixin agent list
codex-mixin agent connect codex --mode official-account
codex-mixin agent connect codex --mode custom-only
codex-mixin agent connect claude-desktop
codex-mixin agent disconnect codex
codex-mixin agent versions --refresh
```

其他客户端使用 `agent connect <id>` / `agent disconnect <id>`，ID 从 `agent list` 获取。启用 `client-auth` 的构建支持 34 款，Command Code、FX、Empryo、Ante 的无鉴权配置适配不可用。
