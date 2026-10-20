# ECH 访问官方 GPT（实验性）

ECH 用于改善部分网络环境下到官方 OpenAI 端点的连接。默认关闭，不能保证所有网络、地区或出口均可用，也不替代账号权限和额度。

## 开启与关闭

macOS 从菜单栏「高级」打开 ECH 设置；Windows 与 Web 面板在高级设置中操作。启用前会测试 DNS、TLS 和接口可达性，通过后保存并重启网关；失败时显示原因。

CLI 对照：

```bash
codex-mixin ech status --json
codex-mixin ech test --json
codex-mixin ech enable
codex-mixin ech disable
```

`test` 不更改设置，也不调用付费模型。配置保存成功但网关重启失败时，检查运行状态与日志，不把已保存设置当成已经生效。

## 确认实际请求

打开运行日志，查看官方业务请求：

```bash
codex-mixin service logs --follow
```

`official_http_response` 中 `request_kind=gateway`、`transport=ech`、`ech_accepted=true` 表示该 HTTP 业务连接使用了 ECH；WebSocket 看 `official_websocket_connected`。`connection_kind=preflight` 仅表示启用前检查，不能证明实际推理请求走了 ECH。

## 与代理 / TUN 的关系

ECH 加密 TLS 握手，TUN 控制系统路由，两者可同时生效。应用内 DoH 和隐藏 SNI 可能影响按域名分流；直连或 `no_proxy` 也不能绕过 TUN。

`ech_accepted=true` 不证明出口地区、IP 信誉或中继身份。遇到连接失败，查看自动关闭或回退原因，比较实际业务请求日志。实现细节见 [仓库 ECH 文档](https://github.com/Edward-lyz/codex-mixin/blob/main/docs/ech-gpt.md)。
