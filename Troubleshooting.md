# 排障

先按下面的固定顺序检查，可以快速区分配置、进程、Provider 和客户端集成问题：

```bash
codex-mixin info
codex-mixin service status
codex-mixin doctor --quick
codex-mixin service logs --lines 200
```

快速检查无结论时再运行深度诊断：

```bash
codex-mixin doctor
```

## Gateway 没有启动

```bash
codex-mixin service start
codex-mixin service status --json
```

默认端口由操作系统动态分配，因此不要求 `8787` 空闲。若显式使用 `--bind` 后出现 address already in use，请停止占用端口的进程，或去掉 `--bind` 重新启动。

metadata 显示旧 PID、实际进程已不存在时，可先运行：

```bash
codex-mixin doctor --fix
```

它会处理可安全修复的 stale state，并在配置有效时启动缺失的 Gateway。

## 客户端仍指向旧端口

先确认实时地址：

```bash
codex-mixin service status
codex-mixin info
```

然后重启 Gateway，使已安装客户端重新同步：

```bash
codex-mixin service restart
```

仍未恢复时重新运行对应的 `connect` 命令。Codex App 或 Codex CLI 已打开的会话可能缓存旧配置，需要关闭并新建会话；`doctor --fix --restart-apps` 会重启受支持的桌面 App，但会打断当前会话。

## Provider 测试失败

```bash
codex-mixin provider list --json
codex-mixin provider test <provider-id> --json
codex-mixin provider discover <provider-id>
```

依次检查：

1. API Key、AWS region 和 session token 是否仍有效。
2. `base_url` 是否包含正确的 API 根路径，协议是否与上游兼容。
3. 自定义 header 引用的环境变量是否存在于 Gateway 服务环境。
4. 当前网络是否能解析并访问上游；企业网络是否需要代理。
5. 选择的模型是否仍存在，账号是否有访问权限。

`provider discover` 成功但请求失败时，再运行 `provider probe` 检查已加入 Codex 模型的实际能力。

## 找不到配置或无法解密

默认配置是 `~/.codex-mixin/config.json`，解密密钥是相邻的 `config.json.key`。如果报 `config encryption key is missing`，说明加密配置与密钥未一起迁移。

推荐恢复方式是从受信任的导出备份导入：

```bash
codex-mixin config import codex-mixin-config.b64
codex-mixin service restart
```

不要生成一个新 key 去尝试解密旧 `config.json`，也不要手工修改加密 envelope。

## 配置备份导入失败

导入是 fail-fast 的：Base64、UTF-8、JSON、配置版本、Provider 和 Fusion 引用全部通过后才替换现有配置。失败不会覆盖当前工作配置。

常见原因：

- 文件被邮件或编辑器换行、截断或再次编码。
- 目标版本早于生成备份的版本。
- 文件不是 Codex Mixin 导出的备份。
- 备份超过 16 MiB，或不是普通文件。

先升级目标机器，再从源机器重新导出并通过 binary-safe 的可信通道复制。

## 日志不存在或不更新

后台 Gateway 默认写入 `~/.codex-mixin/gateway.log`。如果启动时传过 `--log-file`，`service logs` 会读取 daemon metadata 中记录的路径。

前台模式直接输出到当前终端：

```bash
codex-mixin service stop
codex-mixin service start --foreground
```

完成诊断后按 `Ctrl-C` 停止，再用普通 `service start` 恢复后台运行。

## TUI 显示异常

- 确认终端支持 UTF-8、颜色和 alternate screen。
- SSH 环境检查 `TERM` 是否正确传递。
- 不支持全屏 UI 时使用 `codex-mixin --no-tui <command>`。
- 缩小字体或增大终端窗口，以免面板内容被裁剪。

## 仍未解决

创建 [GitHub Issue](https://github.com/Edward-lyz/codex-mixin/issues) 时附上版本、操作系统、复现命令、脱敏后的错误和相关日志。提交前按 [数据与安全](Data-and-Security) 清除所有凭据和访问密钥。


## ECH 开关打开了，如何确认生效

保存的 `enabled=true` 不能单独证明实际业务流量走 ECH。先运行 `ech test --json`，再查看真实请求的 `official_http_response`：需要 `request_kind=gateway`、`transport=ech`、`ech_accepted=true` 和实际 peer IP。
`ech_tls_accepted` 中的 `connection_kind=preflight` 只是预检查。WebSocket 看 `official_websocket_connected` 的实际 session 状态。
这些日志需要安装含传输日志的新构建；旧构建只记录失败。筛选命令、字段和 TUN 边界见 [ECH 访问 GPT](ECH-GPT-Access)。

开着 TUN 时 ECH 仍可生效，但路由和出口由 TUN 规则参与决定。ECH 隐藏真实 SNI，应用内 DoH 也可能绕过系统 DNS，因此原有域名分流可能不命中。不要把 `no_proxy` 或「回退直连」理解为绕过 TUN，也不要把 ECH 接受状态当作 Azure 出口证明。

官方模型清单刷新失败时检查 GitHub raw 的可达性。清单不再依赖已安装 Codex CLI；缓存位置与恢复行为见 [官方模型清单](Official-Model-Catalog)。
