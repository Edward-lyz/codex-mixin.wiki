# 常见问题

> 这一页根据用户群里的真实反馈整理，统计截至 **2026-09-20**。版本号、上游模型状态、额度和报销规则可能会变，请以最新的 Release Notes 和团队规定为准。

## 用户群里问得最多的

### 安装到 Codex 报错，或者更新后打不开，怎么卸载干净？

- 卸载 Codex 集成不用删掉 Codex Mixin。在 macOS 菜单或 TUI 的 Apps 页面选“从 Codex 恢复”，或者运行 `codex-mixin connect remove codex`。
- 安装失败多半是上次没有正常恢复、留下了旧备份，或者旧的 `~/.codex/config.toml` 里有新版 Codex 不认的字段。看到 `config.load check failed` 时，先备份这个文件，改掉无效的配置再重新安装。Codex 的账号和会话数据不要删。
- 可以先跑一次 `codex-mixin doctor --fix`，它会处理权限、过期状态、Gateway 和托管配置里能自动修的问题。
- macOS 更新后双击没反应，打开“活动监视器”结束残留的 `codex-mixin` 进程，再重新打开 App。
- 还是不行就提交 [GitHub Issue](https://github.com/Edward-lyz/codex-mixin/issues)，附上稳定的复现步骤、版本和脱敏日志。问题提得多不要紧，复现不了才难修。

让 AI 帮忙看 `config.toml` 时，只给必要且脱敏过的片段。API Key、Cookie、`auth.json`、配置备份和 `config.json.key` 都不要发出去。

### OneAPI 额度用完会怎样？“未知来源”是什么？私人会话会被上报吗？

- Codex 官方账号没有余额时，请求可能根本发不出去。这是账号那边的限制，和 Codex Mixin 无关。内部使用时可以改选走 OneAPI 或厂内 API 的已审批模型。
- 原生模型用官方账号的额度；名字带 `baidu-oneapi` 后缀的模型用 OneAPI 额度。
- 账单里的“未知来源”一般来自后台的能力探测，比如检查模型是否支持 Web Search 或图片，也可能是没有走正式认证的请求。群里目前的说法是：未知来源由部门报销，走了正式认证的流量按公司规定报销。具体以团队最新的财务规定为准。
- 只有使用百度模型的会话才会上报。用个人官方账号处理私事，不会因为装了 Codex Mixin 而被上报。
- 上报要在 Provider 设置里手动打开，还要在 Codex 里信任对应的 hook。关掉开关或者不用百度模型，就不会有这类上报。

更多内容见 [数据与安全](Data-and-Security)。

### “降级”是什么意思？为什么搜不到模型，或者显示的模型和实际用的不一样？

- “降级”表示你勾选的模型里有一部分已经用不了，比如模型下线了，或者账号权限被收回了。到模型选择页面把它们去掉就行。
- 新模型没出现时，先点“刷新模型列表”。比如新上的 GPT 模型，要刷新上游目录后才会出现。
- Codex Mixin 统计的是本地请求里写的模型名，远端网关最终用的模型可能不同。上游做了别名、灰度或二次路由时，名字对不上是正常的，本地路由没有问题。
- 改了模型或 Provider 后，Gateway 会同步托管配置，但已经打开的 Codex 会话可能还是旧的。重启 Codex App 或开一个新的 Codex CLI 会话再看。
- 多个 Provider 可以同时启用，模型 ID 前面带着 Provider 名，不会混淆。

### DUCX / DUCC 测试连接报错、升级后认证失效、服务器上拿不到二维码怎么办？

- 测试连接或认证失败时，可以切到 DUCX 认证再试。
- 升级后认证或上报不正常，重新打开 Provider 设置，确认认证方式和上报开关后保存，再重启 Gateway 和 Codex。一切正常就不用重新配置。
- `0.5.3` 开始加了 Gateway 鉴权。从更早的版本升级后突然用不了，先重启 Codex，让它拿到新的地址和凭据。
- “二维码获取错误”说明 DUCX 登录没走通。先检查远端终端的代理、DNS 和外网访问。有些受限的服务器确实完成不了 DUCX 登录。
- 远端 DUCX 用不了时，可以在已经配好的机器上导出配置，再用可信的方式拷过去。备份只是 Base64 编码，没有加密，详见 [配置备份与恢复](Configuration-Backup-and-Restore)。

### Compact 报错、`compaction_trigger` 报错或者压缩后没法继续怎么办？

这是目前已知的问题。没有官方账号时，OneAPI 上游一般没有 Codex 原生的 compact 接口，Codex Mixin 只能在本地模拟压缩，还要靠上游模型配合，所以偶尔会失败。目前还没有对所有上游都管用的办法。

可以按这个顺序处理：

1. 升级到最新版 Codex Mixin。
2. 遇到 `compaction_trigger` 报错时，换成 `dsv4.1` 模型再试。
3. 会话卡住时，记下 session ID，开一个新会话继续，失败日志留着提 Issue 用。
4. 不要随便改 context window。值不对的话，压缩时机会和上游的实际限制对不上，问题更多。

### 多个 Provider 能一起用吗？能手动填模型、改 Provider 名字吗？

- 可以同时添加多个 Provider，分别排序、启停和选模型。
- 一般不用手动填模型，Codex Mixin 会读上游的 `/v1/models`。从 `0.5.4` 起也可以手动添加模型 ID，用来补上游目录里缺的模型。
- 别手动改 Codex Mixin 托管的 Provider identifier，例如 `amazon-bedrock`。Codex 对内置 Provider 的名字和可覆盖的字段有严格限制，改了可能导致启动失败或配置校验不通过。
- 界面上显示的名称和内部 identifier 是两回事。想改显示名，用 Provider 设置里的显示名称字段。

### 出现 502、400、超时或者越来越慢，是 Codex Mixin 的问题吗？

不一定。高峰期上游拥堵、账号被限流、代理不稳定、远端路由变化，都会出现一样的症状。先重新连接或者跑一次 Provider test，看错误出在本地转换、网络，还是上游的 HTTP 响应。

```bash
codex-mixin provider test <provider-id> --json
codex-mixin service logs --lines 200
codex-mixin doctor
```

比如模型流量迁移之后，`sol` 可能因为上游拥堵而超时或变慢。提 Issue 时，从 `~/.codex-mixin/gateway.log` 里截出相关时间段，删掉凭据、Cookie、账号标识和内部地址。完整的检查顺序见 [排障](Troubleshooting)。

### 远程开发机怎么装？为什么连上后看不到百度模型？

- 要登录到远端机器上，用 CLI 或 TUI 完成安装和客户端集成。只在本地 macOS App 里配置，远端是不会自动出现的。
- 推荐先在可信的机器上导出配置，到远端运行 `codex-mixin config import`，再启动 Gateway，然后运行 `codex-mixin connect codex`。
- 远端的 DUCX 经常受代理或二维码登录环境影响。失败时检查终端代理，或者改用已经认证好的配置迁移过去。
- 模型列表没更新时，重启远端的 `app_server` 或 Codex，并确认当前 Gateway 的实际端口已经同步过去。
- 在家里连开发机，群里推荐用 Multica 这类有访问控制的远程工具。不要把 Codex Mixin Gateway 直接开放到公网。

### 支持 App Server、Threads、Claude Code Desktop 吗？上下文大小怎么设？

- Codex Mixin 不影响 `codex-cli` 启动 App Server。
- Codex 原生的 Threads 编排还没有专门适配，表现取决于 Codex 本身和当前 Provider 的能力。
- Claude Code CLI 可以通过 Codex Mixin 的 Anthropic Messages 兼容接口接入，Claude Code Desktop 暂不支持。
- 不建议手动调大 context window，用模型目录或能力探测拿到的真实值就好，否则可能压缩太晚，或者请求被上游拒绝。

## 其他问题

### Codex Mixin 是 Codex 的 fork 吗？

不是。Codex Mixin 不重新打包官方 Codex。它在本机负责 Provider 路由、协议转换、模型目录、配置管理和用量统计，通过可以恢复的配置改动接入官方 Codex。

### 用了自定义模型，还能用官方 GPT 吗？

能。安装 Codex 集成时选官方账号模式，官方 GPT 照常走 Codex 登录和官方后端，自定义模型走本地 Gateway。只有选了 `--custom-only`，才会只剩自定义模型。

### 为什么 Gateway 的端口每次都可能不一样？

默认监听 `127.0.0.1:0`，由系统挑一个当前空闲的端口，这样多个实例、共享机器或者端口被占用时都能正常启动。Codex Mixin 会记下实际端口并同步给已安装的客户端，不用手动改配置。

### 可以固定用 8787 端口吗？

可以，启动时指定：

```bash
codex-mixin service start --bind 127.0.0.1:8787
```

固定端口可能和其他程序冲突。除非外部系统必须用固定地址，否则建议保持自动分配。

### 其他机器能直接访问 Gateway 吗？

默认只接受本机连接，这是有意这样设计的。推荐把 Codex Mixin 装在使用 Codex 的那台机器上。确实要跨机器访问时，用 SSH tunnel 或私有网络，不要把带着本地凭据的 Gateway 直接放到公网上。

### Base64 配置备份加密了吗？

没有，Base64 只是一种编码。备份里有 Provider API Key、AWS 凭据和本地客户端访问密钥，谁拿到都能解开，请当作明文密钥保管。

### 导入配置是合并还是替换？

替换。Codex Mixin 先检查整个备份，全部通过后才替换当前配置。想保留现在的配置，导入前先导出一份。

### 备份会带上固定的监听端口吗？

不会。导出时会去掉和机器相关的 `gateway_bind`，导入后目标机器会重新申请一个空闲的本机端口，方便在不同机器之间迁移。

### 为什么本机配置有 `config.json` 和 `config.json.key` 两个文件？

`config.json` 是加密后的配置，`config.json.key` 是本机的解密密钥，缺一个都恢复不了。跨机器迁移请用 `config export` 和 `config import`，不要单独复制其中一个文件。

### 导入配置后，Codex 里还是看不到模型？

导入只恢复 Codex Mixin 的配置，不会复制 Codex 的登录状态，也不会替你在目标机器上安装客户端集成。启动 Gateway 后重新安装：

```bash
codex-mixin service start
codex-mixin connect codex
```

然后关掉旧的 Codex 会话，开一个新的。

### 改了配置或 Provider 需要重启吗？

Provider 和模型的改动会自动同步到正在运行的服务和客户端。如果当前会话还是旧的，运行 `codex-mixin service restart`，再开新的客户端会话。macOS App 导入备份后会自动重启 Gateway。

### `doctor --quick` 和 `doctor` 有什么区别？

`doctor --quick` 用较短的超时和缓存的结果，不实时探测 Provider，也跳过 Codex engine probe，适合日常检查。`doctor` 会实时做完整诊断，耗时更长，也更依赖网络。

### 卸载客户端集成会删掉账号或全部配置吗？

不会。`connect remove <target>` 只撤销 Codex Mixin 改过的字段和文件，客户端的账号和其他配置不受影响。客户端自己的重要配置，还是建议另外备份一份。

### 在哪里反馈问题？

在 [GitHub Issues](https://github.com/Edward-lyz/codex-mixin/issues) 提交，附上版本、操作系统、复现步骤和脱敏日志。不要附上导出的备份、API Key、Cookie 或 `config.json.key`。
