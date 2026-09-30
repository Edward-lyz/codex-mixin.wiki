# 客户端集成

Codex Mixin 可以把模型目录、本地网关地址和独立的客户端密钥写进多种编码工具。安装前会先保存一份可以恢复的状态；卸载时只移除 Codex Mixin 自己写入的部分。

## Codex

### 官方账号模式

```bash
codex-mixin connect codex --codex-oauth-proxy
```

ChatGPT/Codex 登录、官方 GPT 和官方账号的其他功能都保留。自定义模型挂在 `codex-mixin` provider 下，经本地网关转发。

### 仅自定义模型模式

```bash
codex-mixin connect codex --custom-only
```

适合没有官方账号、或者完全不用官方模型的环境。两种模式对登录文件和恢复点的处理不同，切换前请先了解清楚。

### 恢复

```bash
codex-mixin connect remove codex
```

恢复后重启 Codex App；Codex CLI 需要开新会话。Codex 只在启动时读取配置和模型目录，已经在运行的进程不会完整重新加载。

## Claude Code

```bash
codex-mixin connect claude
codex-mixin connect remove claude
```

Codex Mixin 会写入它管理的模型、base URL 和单独的认证密钥，其他设置保持原样。模型变了之后，已安装的 Claude Code 配置会重新生成。

## DSH

```bash
codex-mixin connect dsh
codex-mixin connect remove dsh
```

配置写在 `settings.yaml` 的 `llm-pi-ai.providers.codex-mixin` 下，凭据写在 `.credentials.yaml` 里一个受管的 ref 中。卸载时只删这个 provider 和对应的凭据引用。

## OpenCode

```bash
codex-mixin connect opencode
codex-mixin connect remove opencode
```

OpenCode 会得到一个受管的 provider、模型列表、当前网关地址和单独存放的网关密钥。配置文件位置按 `$OPENCODE_CONFIG`、XDG、`~/.config/opencode` 的顺序查找。

## Pi

```bash
codex-mixin connect pi
codex-mixin connect remove pi
```

模型配置写在 `$PI_CODING_AGENT_DIR/models.json`，没有设置这个变量时写在 `~/.pi/agent/models.json`。网关凭据保存在 `~/.codex-mixin/pi-api-key`。

## 查看集成状态

```bash
codex-mixin connect status
codex-mixin doctor --quick
```

## 端口变化时的同步

网关第一次启动时绑定 `127.0.0.1:0`，让系统分配一个端口，之后把实际端口记下来。每次启动和同步模型时，已安装客户端里的 base URL 和模型列表都会跟着更新。

也可以指定端口：

```bash
codex-mixin service start --bind 127.0.0.1:19090
```

指定的端口被占用时会直接报错；自动分配的端口冲突时会换一个空闲端口。

## 什么时候要重启客户端

- Codex App：安装、恢复，或者模型目录结构变化后重启。
- Codex CLI：开新会话。
- Claude Code、DSH、OpenCode、Pi：配置或模型更新后，按各自的方式重启或开新会话。

带 Codex Mixin 标记的受管区块请不要手动修改。需要改路径时，用对应命令的路径参数；想完全自己管理，就先卸载集成。
