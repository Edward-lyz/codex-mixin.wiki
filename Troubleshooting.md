# 排障

遇到问题先按这个顺序跑一遍，通常就能看出是配置、进程、Provider 还是客户端集成的问题：

```bash
codex-mixin info
codex-mixin service status
codex-mixin doctor --quick
codex-mixin service logs --lines 200
```

还看不出来，再运行完整诊断：

```bash
codex-mixin doctor
```

## Gateway 没启动

```bash
codex-mixin service start
codex-mixin service status --json
```

端口默认由系统分配，`8787` 被占用也没关系。如果你用 `--bind` 指定了端口，又报 address already in use，要么停掉占用端口的进程，要么去掉 `--bind` 重新启动。

如果状态里记录的 PID 已经不存在，运行：

```bash
codex-mixin doctor --fix
```

它会清理过期的状态，配置没问题时还会把 Gateway 启动起来。

## 客户端还连着旧端口

先看当前实际地址：

```bash
codex-mixin service status
codex-mixin info
```

然后重启 Gateway，让已安装的客户端重新同步：

```bash
codex-mixin service restart
```

还不行就重新运行对应的 `connect` 命令。已经打开的 Codex App 或 Codex CLI 会话可能还用着旧配置，需要关掉重开。`doctor --fix --restart-apps` 可以重启支持的桌面 App，但会中断正在进行的会话。

## Provider 测试失败

```bash
codex-mixin provider list --json
codex-mixin provider test <provider-id> --json
codex-mixin provider discover <provider-id>
```

按顺序检查：

1. API Key、AWS region 和 session token 是否还有效。
2. `base_url` 的 API 根路径是否正确，协议和上游是否匹配。
3. 自定义 header 引用的环境变量，在 Gateway 的运行环境里是否存在。
4. 当前网络能否解析和访问上游，公司网络是否需要代理。
5. 选中的模型是否还在，账号有没有权限。

如果 `provider discover` 能成功、实际请求却失败，再运行 `provider probe`，检查已选模型的实际能力。

## 找不到配置或无法解密

配置默认在 `~/.codex-mixin/config.json`，解密密钥是旁边的 `config.json.key`。报 `config encryption key is missing`，通常是只迁移了配置文件，没带上密钥。

最稳妥的恢复方式是导入一份可信的备份：

```bash
codex-mixin config import codex-mixin-config.b64
codex-mixin service restart
```

新生成的 key 解不开旧的 `config.json`，手动修改加密文件也没用。

## 导入备份失败

导入时会依次检查 Base64、UTF-8、JSON、配置版本、Provider 和 Fusion 引用，任何一项失败都会中止，当前配置不受影响。

常见原因：

- 文件经过邮件或编辑器后被换行、截断或重复编码。
- 目标机器的版本比导出备份的版本旧。
- 文件不是 Codex Mixin 导出的备份。
- 文件超过 16 MiB，或者不是普通文件。

先升级目标机器，再在源机器上重新导出，用不会改动文件内容的可信方式复制过去。

## 没有日志或日志不更新

后台运行的 Gateway 默认写 `~/.codex-mixin/gateway.log`。如果启动时指定过 `--log-file`，`service logs` 会读取记录下来的那个路径。

也可以放到前台，让日志直接输出到终端：

```bash
codex-mixin service stop
codex-mixin service start --foreground
```

看完按 `Ctrl-C` 停止，再用 `service start` 恢复后台运行。

## TUI 显示不正常

- 确认终端支持 UTF-8、颜色和 alternate screen。
- 通过 SSH 使用时，检查 `TERM` 有没有正确传过去。
- 终端不支持全屏界面时，改用 `codex-mixin --no-tui <command>`。
- 内容被截断时，调小字号或把终端窗口拉大。

## 怎么确认 ECH 生效了

设置里显示 `enabled=true`，不等于业务请求真的走了 ECH。先运行 `ech test --json`，再找实际请求的 `official_http_response` 日志，确认它带有 `request_kind=gateway`、`transport=ech`、`ech_accepted=true` 和实际的 peer IP。

`ech_tls_accepted` 里 `connection_kind=preflight` 的记录只是启用前的检查。WebSocket 请求看 `official_websocket_connected`。这些成功日志需要新版本网关，旧版本只记录失败。过滤命令和各字段含义见 [ECH、日志与 TUN](ECH-GPT-Access)。

开着 TUN 时 ECH 仍然能用，但走哪条路由、从哪里出去，要看 TUN 的规则。ECH 隐藏了真实 SNI，应用内的 DoH 也可能绕过系统 DNS，所以原来按域名分流的规则可能不起作用。`no_proxy` 和“回退直连”都绕不开 TUN，ECH 被接受也不能说明出口在 Azure。

## 官方模型清单刷新失败

检查能不能访问 `raw.githubusercontent.com`。清单和已安装的 Codex CLI 无关，缓存位置和失败时的行为见 [官方模型清单](Official-Model-Catalog)。

## 还是解决不了

在 [GitHub Issues](https://github.com/Edward-lyz/codex-mixin/issues) 提交问题，附上版本、操作系统、复现命令、脱敏后的错误和相关日志。提交前按 [数据与安全](Data-and-Security) 的说明删掉所有凭据和访问密钥。
