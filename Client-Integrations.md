# 客户端集成

Codex Mixin 可以把当前模型目录、动态 loopback endpoint 和独立客户端密钥写入多个编码客户端。安装前会识别并保存可恢复状态；卸载只移除 Codex Mixin 管理的部分。

## Codex

### 官方账号模式

```bash
codex-mixin connect codex --codex-oauth-proxy
```

该模式保留 ChatGPT/Codex OAuth、官方 GPT 和官方账号能力。自定义模型使用 `codex-mixin` provider，经本地网关转发。

### 仅自定义模型模式

```bash
codex-mixin connect codex --custom-only
```

该模式适合没有官方账号路径或完全离线于官方模型的环境。切换模式前应理解登录文件和恢复点的变化。

### 恢复

```bash
codex-mixin connect remove codex
```

恢复后重启 Codex App；Codex CLI 需要开启新会话。Codex 在进程启动时读取配置和模型目录，旧进程不会自动完整重载。

## Claude Code

```bash
codex-mixin connect claude
codex-mixin connect remove claude
```

集成会写入 Codex Mixin 管理的模型、base URL 和独立认证密钥，同时保留其他非托管设置。修改模型后，已安装的 Claude Code 配置会被重新渲染。

## DSH

```bash
codex-mixin connect dsh
codex-mixin connect remove dsh
```

DSH 配置写入 `settings.yaml` 的 `llm-pi-ai.providers.codex-mixin`，凭据写入 `.credentials.yaml` 的受管 ref。卸载时只删除 Codex Mixin 的 provider 和凭据引用。

## OpenCode

```bash
codex-mixin connect opencode
codex-mixin connect remove opencode
```

OpenCode 会获得受管 provider、模型列表、动态 base URL 和单独存放的网关密钥。默认配置路径遵循 `$OPENCODE_CONFIG`、XDG 和 `~/.config/opencode` 约定。

## Pi

```bash
codex-mixin connect pi
codex-mixin connect remove pi
```

Pi 的模型配置位于 `$PI_CODING_AGENT_DIR/models.json` 或 `~/.pi/agent/models.json`，网关凭据保存在 `~/.codex-mixin/pi-api-key`。

## 检查集成状态

```bash
codex-mixin connect status
codex-mixin doctor --quick
```

## 动态端口同步

默认情况下，网关首次启动使用 `127.0.0.1:0` 请求操作系统分配端口，随后把实际端口持久化。启动和模型同步流程会更新已安装客户端的 base URL 与受管模型列表。

显式指定端口时：

```bash
codex-mixin service start --bind 127.0.0.1:19090
```

显式端口占用会直接失败；自动端口冲突时会选择新的空闲端口。

## 修改后何时重启客户端

- Codex App：安装、恢复或模型目录结构变化后重启。
- Codex CLI：开启新会话。
- Claude Code、DSH、OpenCode、Pi：配置或模型目录更新后按客户端自身的重载方式重启或开新会话。

不要手工编辑带 Codex Mixin 标记的受管区块。需要自定义路径时使用对应命令的 path 参数，或先卸载集成再自行管理。
