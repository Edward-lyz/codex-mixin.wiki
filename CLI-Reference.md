# CLI 参考

在交互终端里直接运行 `codex-mixin`，会打开全屏 TUI。写脚本、跑 CI，或者终端不支持全屏时，加 `--no-tui`，或直接调用下面的 subcommand。

```bash
codex-mixin --help
codex-mixin <command> --help
```

命令失败时返回非零退出码，并把错误信息写到 stderr。脚本里请检查退出码；命令支持 `--json` 时，用 JSON 输出比解析文本可靠。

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
| `--key <KEY>` | Provider API Key。交互环境里可以省略，改为安全输入 |
| `--quota-username <NAME>` | Baidu OneAPI 的额度用户名 |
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

接入兼容服务用 `provider add --preset custom`，配合 `--base-url`、`--model` 等选项。修改已有 Provider 用 `provider update <provider-id>`。完整参数看各命令的 `--help`。

`provider reorder <id>...` 需要传入全部 Provider 的新顺序。`provider select` 可以写多个 `--model`，也可以用 `--model-context <MODEL=TOKENS>` 覆盖某个模型的上下文窗口。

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

默认绑定 `127.0.0.1:0`，由系统分配一个空闲的本机端口。Codex Mixin 会记下实际端口，并同步给已安装的客户端。需要固定端口时这样写：

```bash
codex-mixin service start --bind 127.0.0.1:8787
```

服务默认在后台运行。调试时可以用 `service start --foreground` 放到前台；`--log-file <PATH>` 可以改日志位置。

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

`connect codex` 默认保留官方账号功能，`--custom-only` 只接入自定义模型，区别见 [客户端集成](Client-Integrations)。`connect remove` 只撤销 Codex Mixin 做的改动，客户端自己的账号和其他配置不受影响。

## 状态与诊断

```bash
codex-mixin info
codex-mixin info --json
codex-mixin doctor --quick
codex-mixin doctor
codex-mixin doctor --json
codex-mixin doctor --fix
```

`doctor --quick` 用缓存的结果检查，并跳过 Codex engine probe，适合经常跑。`doctor` 会实时检查 Provider 和 Codex。`--fix` 只做可以安全自动完成的修复；需要重启 App 的修复会打断会话，要另外加 `--restart-apps`。

## 配置备份

```bash
codex-mixin config export codex-mixin-config.b64
codex-mixin config import codex-mixin-config.b64
```

导入会整个替换当前配置。检查规则和迁移步骤见 [配置备份与恢复](Configuration-Backup-and-Restore)。

只运行 `config` 可以查看当前配置：`--scope stored` 看保存的值，`--scope effective` 看运行时实际生效的值，`--json` 输出 JSON。

## 更新

```bash
codex-mixin update
```

从最新的 GitHub Release 更新 CLI，必要时重启 Gateway。在重要环境里更新前，先导出一份配置备份，并看一下 Release Notes。

## 官方模型清单与 ECH

```bash
codex-mixin --no-tui provider discover official
codex-mixin --no-tui ech status --json
codex-mixin --no-tui ech test --json
codex-mixin --no-tui ech enable
codex-mixin --no-tui ech disable
```

官方模型清单从 [OpenAI 公共仓库](Official-Model-Catalog)下载，不依赖 Codex CLI 版本，也不需要账号凭据。

`ech test` 只做检查，不改设置，也不调用付费模型。`ech enable` 先测试，通过后保存设置并重启网关；测试失败则保持关闭，并记下原因。`ech disable` 清除回退原因，恢复原来的连接设置。详见 [ECH、日志与 TUN](ECH-GPT-Access)。
