# 常见问题

> 本页持续整理真实用户反馈。下面的高频问题统计截至 **2026-09-20**；涉及版本号、上游模型状态、额度和报销口径的内容可能随平台策略变化，请同时参考最新 Release Notes 和团队规则。

## 群内高频问题

### 安装到 Codex 报错、更新后打不开，怎样卸载干净？

- 卸载 Codex 集成不需要删除 Codex Mixin 本体。在 macOS 菜单或 TUI Apps 页面选择“从 Codex 恢复”，CLI 可运行 `codex-mixin connect remove codex`。
- 安装失败常见于上次没有正确恢复、残留备份，或旧 `~/.codex/config.toml` 含新版 Codex 不接受的字段。出现 `config.load check failed` 时，先备份该文件，再修正无效配置并重新安装；不要直接删除 Codex 账号或会话数据。
- 可以先运行 `codex-mixin doctor --fix` 处理权限、stale state、Gateway 和托管配置等可安全修复的问题。
- macOS 更新后双击无反应时，在“活动监视器”结束残留的 `codex-mixin` 进程，再重新打开 App。
- 仍然失败时提交 [GitHub Issue](https://github.com/Edward-lyz/codex-mixin/issues)。请提供稳定复现步骤、版本和脱敏日志；问题数量不是障碍，无法复现才难以修复。

使用 AI 协助检查 `config.toml` 时，只提供必要且已脱敏的片段，不要上传 API Key、Cookie、`auth.json`、配置导出文件或 `config.json.key`。

### OneAPI 额度用完会怎样？“未知来源”是什么？私人会话会被上报吗？

- Codex 官方账号没有可用余额时，可能连请求都无法发起，这是 Codex 账号侧限制，不是 Codex Mixin 扣住了请求。内部使用场景可改选走 OneAPI / 场内 API 的审批模型。
- 原生模型使用官方账号额度；名称带 `baidu-oneapi` 后缀的模型使用 OneAPI 额度。
- 账单中的“未知来源”通常来自后台能力探测，例如检查模型是否支持 Web Search、图片或其他能力，也可能来自未完成正规认证的请求。群内当前口径是：未知来源计部门报销，完成正规认证的流量按公司规则报销；最终以所在团队最新财务规则为准。
- 数据上报只面向使用百度模型的会话。使用个人官方账号处理私人问题不会因为安装 Codex Mixin 就被上报。
- 上报需要在 Provider 设置中显式开启，并在 Codex 中信任相应 hook。关闭开关或不使用百度模型时，不应产生这类会话上报。

更多安全边界见 [数据与安全](Data-and-Security)。

### “降级”是什么意思？为什么搜不到模型，或显示的模型和实际路由不同？

- “降级”表示当前勾选的模型中有一部分已不可用，例如模型下线或账号权限被收回。进入模型选择页面移除不可用模型即可。
- 新模型或缺失模型没有出现时，先点击“刷新模型列表”；例如新增的 GPT 模型需要刷新上游 catalog 后才会出现。
- Codex Mixin 的统计展示本地请求携带的模型名，不一定等于远端网关最终路由到的物理模型。上游存在 alias、灰度或二次路由时，名称不一致不代表本地路由错误。
- 修改模型或 Provider 后，Gateway 会尽量同步托管配置，但已经打开的 Codex 会话可能保留旧状态。重启 Codex App 或新建 Codex CLI 会话后再验证。
- 多个 Provider 可以同时启用；模型通过 Provider-qualified ID 隔离。

### DUCX / DUCC 测试连接报错，升级后认证失效，服务器拿不到二维码怎么办？

- Provider 测试或认证失败时，可切换到 DUCX 认证后重试。
- 升级后如果认证或上报行为异常，重新打开 Provider 设置，确认认证方式与上报开关并保存，然后重启 Gateway 和 Codex。无需在没有异常时机械重配。
- `0.5.3` 起增加了 Gateway 鉴权；从更早版本升级后“突然用不了”，先重启 Codex，使客户端取得新的地址和凭据。
- “二维码获取错误”表示 DUCX 登录流程失败。先检查远端终端的代理、DNS 和外网访问；部分受限服务器确实无法完成 DUCX 登录。
- 远端 DUCX 无法工作时，可在已配置机器导出 Codex Mixin 配置，再通过可信通道迁移；备份是 Base64 编码而非加密，具体见 [配置备份与恢复](Configuration-Backup-and-Restore)。

### Compact、`compaction_trigger` 报错或压缩后无法继续怎么办？

这是目前公认的已知边界：没有官方账号时，OneAPI 上游通常不提供 Codex 原生 compact 接口。Codex Mixin 需要在本地模拟压缩并依赖上游模型配合，因此仍可能偶发失败，当前没有对所有上游都完美的解法。

建议按以下顺序处理：

1. 升级到最新 Codex Mixin。
2. 遇到 `compaction_trigger` 错误时切换到 `dsv4.1` 模型重试。
3. 会话卡死时记录或复制 session ID，新建会话继续处理，并保留失败日志用于 Issue。
4. 不建议随意修改 context window；不正确的值会让压缩时机和上游实际限制进一步错位。

### 多 Provider 能共存吗？可以手填模型或修改 Provider 名称吗？

- 多个 Provider 可以同时存在、排序、启停并选择各自模型。
- 通常不需要手填模型，Codex Mixin 会读取上游 `/v1/models`。从 `0.5.4` 起也支持添加自定义模型 ID，用于上游 catalog 不完整的场景。
- 不要手动修改 Codex Mixin 托管的 Provider identifier，例如 `amazon-bedrock`。Codex 对内置 Provider 的名称和可覆盖字段有严格约束，改名可能导致启动或配置校验失败。
- 展示名称与内部 identifier 是不同概念；需要调整界面名称时使用 Provider 设置提供的显示名称字段。

### 出现 502、400、超时或越来越慢，是 Codex Mixin 的问题吗？

不一定。高峰期上游模型拥堵、账号限流、代理不稳定和远端路由变化都可能产生相同症状。先重新连接或执行 Provider test，确认错误来自本地转换、网络传输还是上游 HTTP 响应。

```bash
codex-mixin provider test <provider-id> --json
codex-mixin service logs --lines 200
codex-mixin doctor
```

例如模型流量迁移后，`sol` 可能因上游拥堵出现超时或响应变慢。请从 `~/.codex-mixin/gateway.log` 提取相关时间段，删除凭据、Cookie、账号标识和内部地址后再提交 Issue。完整诊断顺序见 [排障](Troubleshooting)。

### 远程开发机怎样安装？为什么连接后看不到百度模型？

- 远端机器需要实际登录该机器，通过 CLI / TUI 完成安装和客户端集成，不能只在本地 macOS App 配置后期待远端自动出现。
- 推荐先在可信机器导出配置，在远端运行 `codex-mixin config import`，再启动 Gateway 并执行 `codex-mixin connect codex`。
- 远端 DUCX 经常受代理或二维码登录环境限制；失败时检查终端代理，或改用可迁移的已认证配置。
- 模型列表不同步时，重启远端 `app_server` / Codex，并确认当前 Gateway 的实际动态端口已经同步。
- 在家控制开发机时，群内推荐使用 Multica 等受控远程访问方式；不要把 Codex Mixin Gateway 直接暴露到公网。

### App Server、Threads、Claude Code Desktop 和上下文大小支持吗？

- Codex Mixin 不影响 `codex-cli` 启动 App Server。
- Codex 原生 Threads 编排目前没有专门适配，行为以 Codex 原生实现和当前 Provider 能力为准。
- Claude Code CLI 可以通过 Codex Mixin 的 Anthropic Messages 兼容端点接入；Claude Code Desktop 暂不支持。
- 不建议手工扩大 context window。应优先使用模型 catalog 或能力探测得到的真实值，避免压缩过晚或请求被上游拒绝。

## 其他常见问题

## Codex Mixin 是 Codex 的 fork 吗？

不是。Codex Mixin 不重新打包官方 Codex。它在本机提供 Provider 路由、协议转换、模型目录、配置管理和观测，并通过可恢复的配置改动接入官方 Codex。

## 使用自定义模型后还能使用官方 GPT 吗？

可以。安装 Codex 集成时选择官方账号模式，官方 GPT 继续使用 Codex OAuth 和官方后端，自定义模型通过本地 Gateway。`--custom-only` 才是只使用自定义模型的模式。

## 为什么 Linux 上的 Gateway 端口每次可能不同？

默认监听地址是 `127.0.0.1:0`，由操作系统选择当前空闲端口。这避免多实例、共享机器和端口占用导致启动失败。Codex Mixin 会记录实际端口并同步已安装的客户端，不需要手工修改配置。

## 可以固定使用 8787 吗？

可以，但需要显式指定：

```bash
codex-mixin service start --bind 127.0.0.1:8787
```

固定端口可能与其他进程冲突。除非外部编排明确依赖固定地址，推荐保留动态端口。

## 可以让其他机器直接访问 Gateway 吗？

默认只接受 loopback 连接，这是预期的安全边界。推荐在使用 Codex 的同一台机器运行 Codex Mixin。跨主机场景使用受控的 SSH tunnel 或私有网络，不要把带本地凭据的 Gateway 直接暴露到公网。

## Base64 配置备份是加密的吗？

不是。Base64 只是编码。导出文件包含 Provider API Key、AWS 凭据和本地客户端访问密钥，任何拿到文件的人都能解码。请按明文密钥包保管。

## 导入配置是合并还是替换？

是完整替换。Codex Mixin 会先校验整个备份，只有全部通过才原子替换当前配置。需要保留当前配置时，应在导入前先导出一份备份。

## 备份会携带固定监听端口吗？

不会。导出会移除机器相关的 `gateway_bind`。目标机器导入后默认重新申请空闲 loopback 端口，更适合跨机器和远端服务器迁移。

## 为什么本机配置有 `config.json` 和 `config.json.key` 两个文件？

`config.json` 保存 AES-256-GCM 加密 envelope，`config.json.key` 保存本机解密密钥。两者缺一不可；只有 `config.json` 无法恢复。跨机器迁移推荐使用 `config export` / `config import`，不要直接复制其中一个文件。

## 导入后为什么 Codex 还看不到模型？

导入恢复的是 Codex Mixin 主配置，不会复制 Codex 自身登录状态，也不会自动替代目标机器上的客户端安装步骤。启动 Gateway 后重新安装集成：

```bash
codex-mixin service start
codex-mixin connect codex
```

然后关闭旧 Codex 会话并新建会话。

## 配置或 Provider 变化后需要重启吗？

Provider 和模型管理流程会尽量同步运行服务与客户端。若现有会话仍使用旧状态，运行 `codex-mixin service restart`，再新建客户端会话。macOS App 导入备份后会自动重启 Gateway。

## `doctor --quick` 和 `doctor` 有什么区别？

`doctor --quick` 使用短超时和缓存检查，不实时探测 Provider，也跳过 Codex engine probe；适合日常健康检查。普通 `doctor` 执行更完整的实时诊断，耗时更长，也更依赖网络。

## 卸载客户端集成会删除账号或全部配置吗？

不会。`connect remove <target>` 只恢复 Codex Mixin 管理的字段和文件，不会删除客户端账号或无关配置。操作前仍建议保留客户端自身的重要配置备份。

## 在哪里报告问题？

使用 [GitHub Issues](https://github.com/Edward-lyz/codex-mixin/issues)。请附上版本、操作系统、复现步骤和脱敏日志，不要提交导出备份、API Key、Cookie 或 `config.json.key`。
