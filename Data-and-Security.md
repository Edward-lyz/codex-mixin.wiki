# 数据与安全

Codex Mixin 在本机保存 Provider 凭据、客户端访问密钥、模型选择和运行状态。这一页说明哪些文件需要保护，以及网关默认对谁开放。

## 本地文件

默认状态目录是 `~/.codex-mixin/`：

| 文件 | 内容 | 敏感程度 |
| --- | --- | --- |
| `config.json` | 用 AES-256-GCM 加密的工作配置 | 敏感 |
| `config.json.key` | 解密工作配置用的本地密钥 | 非常敏感 |
| `daemon.json` | 后台进程、实际监听地址和日志路径 | 一般 |
| `runtime.json` | 当前 Gateway 进程和实际监听地址 | 一般 |
| `gateway.log` | Gateway 运行日志 | 可能含请求元数据和错误信息 |
| `report-hook.log` | 上报 hook 的日志 | 可能含错误信息 |

`CODEX_GATEWAY_CONFIG` 可以改配置文件位置，状态文件默认跟着配置文件走。日志和 runtime 文件也有单独的路径变量，方便部署时调整。

`config.json` 和 `config.json.key` 要一起保留才能恢复配置，只有前者是解不开的。不要把 key 文件提交到 Git，也不要复制到不可信的地方。在 Unix 上，状态目录和敏感文件只有所有者能读写；`doctor` 会检查权限，发现过宽可以修复。

## 工作配置和导出备份的区别

本机的 `config.json` 是加密的，密钥在旁边的 `config.json.key` 里。`config export` 生成的备份则只是 Base64 编码的 JSON，没有加密。

备份里有 Provider API Key、AWS 凭据、Gateway 客户端访问密钥、模型和 Fusion 配置，谁拿到都能解开来用，请把它当作明文密钥对待：

- 只通过可信、有访问控制的渠道传输。
- 不要发到 Issue、聊天记录、公共网盘或代码仓库。
- 放在临时位置，迁移完就删掉多余的副本。
- 怀疑泄露时，轮换全部 Provider 和 AWS 凭据，并重新安装客户端集成来更换本地访问密钥。

## 网络边界

Gateway 默认绑定 `127.0.0.1:0`，也就是只接受本机连接，端口由系统随机分配一个空闲的。Codex Mixin 会记下实际地址，并同步给已安装的客户端。端口本身不起安全作用，客户端还要用各自的访问密钥认证。

需要固定端口时，也请绑定在 loopback 上：

```bash
codex-mixin service start --bind 127.0.0.1:8787
```

不要把 Gateway 直接暴露到公网。在远端服务器上，推荐把客户端和 Codex Mixin 装在同一台机器。确实需要跨机器访问时，用 SSH tunnel 或私有网络，访问控制和 TLS 需要自己负责。

## Provider 凭据

- 密钥尽量通过交互输入或临时环境变量传入，避免留在 shell history 里。
- `--header-env NAME=ENV_VAR` 只保存环境变量名，运行 Gateway 的环境里必须有这个变量。
- AWS Bedrock 的 access key、secret key 和 session token 和 API Key 一样敏感。
- Provider test 和 doctor 会请求上游，网络受限时，代理、防火墙或 DNS 都可能影响结果。

## 提交问题前

发 Issue 之前先检查日志和诊断输出，不要贴出这些内容：

- `config.json.key` 或导出备份的内容
- Authorization header、API Key、AWS 凭据、客户端访问密钥
- 带签名的临时 URL、Cookie、账号标识、内部服务地址

最有用的信息是：Codex Mixin 版本、操作系统、失败的命令、脱敏后的错误，以及 `doctor --json` 里不含密钥的部分。
