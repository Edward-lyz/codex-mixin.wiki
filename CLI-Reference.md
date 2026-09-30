# CLI 参考

`codex-mixin` 不带 subcommand 时，在交互终端中打开全屏 TUI。脚本、CI 或不支持全屏终端的环境可加 `--no-tui`，或直接调用下面的 subcommand。

```bash
codex-mixin --help
codex-mixin <command> --help
```

命令失败时返回非零退出码，并把带上下文的错误写入 stderr。自动化场景应检查退出码；支持 `--json` 的命令应优先使用 JSON，而不是解析人类可读文本。

## 首次配置

```bash
codex-mixin setup \
  --preset openrouter \
  --key "$OPENROUTER_API_KEY" \
  --codex-mode official
```

常用选项：

| 选项 | 作用 |
| --- | --- |
| `--preset <PRESET>` | `custom`、`baidu-oneapi`、`openrouter`、`deepseek`、`opencode-go` 或 `aws-bedrock` |
| `--key <KEY>` | Provider API Key；交互环境中建议省略并使用安全输入 |
| `--quota-username <NAME>` | Baidu OneAPI 额度用户名 |
| `--codex-mode <MODE>` | `official`、`custom` 或 `skip` |
| `--no-start` | 只保存 Provider，不启动 Gateway |

## Provider

```bash
codex-mixin provider list
codex-mixin provider list --json
codex-mixin provider add --preset deepseek --key "$DEEPSEEK_API_KEY"
codex-mixin provider discover <provider-id>
codex-mixin provider select <provider-id> --model <model-id>
codex-mixin provider probe <provider-id>
codex-mixin provider test <provider-id>
codex-mixin provider enable <provider-id>
codex-mixin provider disable <provider-id>
codex-mixin provider remove <provider-id>
```

`provider add --preset custom` 可通过 `--base-url`、`--model` 等选项接入兼容服务。修改已有 Provider 使用 `provider update <provider-id>`；完整参数以对应的 `--help` 为准。

`provider reorder <id>...` 接收完整 Provider 顺序，而不是只移动一个 Provider。`provider select` 可重复传入 `--model`，也可用 `--model-context <MODEL=TOKENS>` 覆盖上下文窗口。

## Gateway 服务

```bash
codex-mixin service start
codex-mixin service status
codex-mixin service status --json
codex-mixin service logs --lines 200
codex-mixin service logs --follow
codex-mixin service restart
codex-mixin service stop
```

默认绑定 `127.0.0.1:0`：操作系统选择空闲 loopback 端口，Codex Mixin 记录实际端口并同步已安装的客户端。需要固定端口时显式指定：

```bash
codex-mixin service start --bind 127.0.0.1:8787
```

后台服务是默认行为。临时前台调试可使用 `service start --foreground`；`--log-file <PATH>` 可覆盖日志位置。

## 客户端集成

```bash
codex-mixin connect codex
codex-mixin connect codex --custom-only
codex-mixin connect claude
codex-mixin connect dsh
codex-mixin connect opencode
codex-mixin connect pi
codex-mixin connect remove codex
```

`connect codex` 默认保留官方账号能力。`--custom-only` 只安装自定义模型路径；两种模式的差异见 [客户端集成](Client-Integrations)。删除集成会恢复 Codex Mixin 管理的变更，不会删除客户端自身的账号和非 Codex Mixin 配置。

## 状态与诊断

```bash
codex-mixin info
codex-mixin info --json
codex-mixin doctor --quick
codex-mixin doctor
codex-mixin doctor --json
codex-mixin doctor --fix
```

`doctor --quick` 使用缓存检查并跳过 Codex engine probe，适合频繁健康检查。普通 `doctor` 执行实时 Provider 与 Codex 检查。`--fix` 只应用可安全自动化的修复；可能打断会话的 App 重启还需要 `--restart-apps`。

## 配置备份

```bash
codex-mixin config export codex-mixin-config.b64
codex-mixin config import codex-mixin-config.b64
```

导入会替换当前配置，不是合并。安全边界、校验规则和迁移步骤见 [配置备份与恢复](Configuration-Backup-and-Restore)。

不带 `export` 或 `import` 时，`config` 可检查当前配置；`--scope stored|effective` 选择存储值或运行时有效值，`--json` 输出 JSON。

## 更新

```bash
codex-mixin update
```

该命令从最新 GitHub Release 更新 CLI，并在需要时重启 Gateway。生产环境更新前建议先导出配置备份并阅读 Release Notes。


## 官方模型清单与 ECH

```bash
codex-mixin --no-tui provider discover official
codex-mixin --no-tui ech status --json
codex-mixin --no-tui ech test --json
codex-mixin --no-tui ech enable
codex-mixin --no-tui ech disable
```

模型清单来自 [OpenAI 公共仓库](Official-Model-Catalog)，不检测 Codex CLI 版本，也不需要账号凭据下载。
`ech test` 不改变设置，也不调用付费模型；`enable` 测试后保存设置并重启网关，失败则保存关闭及回退原因。
`disable` 清除回退原因并恢复原连接设置。详见 [ECH、日志和 TUN](ECH-GPT-Access)。
