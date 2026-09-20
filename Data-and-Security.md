# 数据与安全

Codex Mixin 在本机管理 Provider 凭据、客户端访问密钥、模型选择和运行状态。本页说明哪些数据需要保护，以及默认网络边界。

## 本地文件

默认状态目录是 `~/.codex-mixin/`：

| 文件 | 内容 | 敏感性 |
| --- | --- | --- |
| `config.json` | AES-256-GCM 加密的工作配置 | 敏感 |
| `config.json.key` | 工作配置的本地解密密钥 | 高度敏感 |
| `daemon.json` | 后台进程、实际监听地址和日志路径 | 一般 |
| `runtime.json` | 当前 Gateway 进程和实际监听地址 | 一般 |
| `gateway.log` | Gateway 运行日志 | 可能包含请求 metadata 或错误上下文 |
| `report-hook.log` | reporting hook 日志 | 可能包含错误上下文 |

配置路径可由 `CODEX_GATEWAY_CONFIG` 覆盖；状态文件默认跟随该配置所在目录。日志和 runtime 文件也有面向部署场景的路径覆盖变量。

`config.json` 和 `config.json.key` 必须一起保留才能恢复本机工作配置。单独复制加密文件不能解密；不要把 key 文件提交到 Git 或复制到不可信位置。Unix 系统上目录和敏感文件使用 owner-only 权限；`doctor` 会检查并可修复过宽的配置权限。

## 工作配置与导出备份

两者的安全语义不同：

- 本机 `config.json` 是加密 envelope，密钥存储在相邻的 `config.json.key`。
- `config export` 生成的文件是 Base64 编码 JSON，**不是加密文件**。

导出备份包含 Provider API Key、AWS 凭据、Gateway 客户端访问密钥、模型和 Fusion 配置。拿到备份的人可以解码并使用这些凭据，因此应把它当作明文密钥包。

建议：

- 只通过可信、访问受控的通道传输备份。
- 不要上传到 Issue、聊天记录、公共网盘或源码仓库。
- 使用短期落盘位置，并在迁移完成后删除不再需要的副本。
- 怀疑泄露时，轮换全部 Provider / AWS 凭据，并重新安装客户端集成以刷新本地访问密钥。

## 网络边界

默认 Gateway 绑定 `127.0.0.1:0`。这同时表示：

1. 只接受本机 loopback 连接。
2. 端口由操作系统从空闲端口中分配。

Codex Mixin 会把实际地址写入运行 metadata，并同步给已安装的客户端。端口不是身份或安全边界；客户端还使用各自的访问密钥进行认证。

固定端口也应绑定 loopback：

```bash
codex-mixin service start --bind 127.0.0.1:8787
```

不要把 Gateway 直接暴露到公网。远端服务器的推荐方式是在服务器上同时运行客户端和 Codex Mixin；需要跨主机访问时，使用受控的 SSH tunnel 或私有网络，并自行承担额外的访问控制和 TLS 边界。

## Provider 凭据

- 优先通过交互输入或临时环境变量传入密钥，避免写入 shell history。
- `--header-env NAME=ENV_VAR` 只保存环境变量名；运行 Gateway 的服务环境仍必须提供对应变量。
- AWS Bedrock 的 access key、secret key 和 session token 与普通 API Key 一样属于敏感信息。
- Provider test 和 doctor 会访问上游；在受限网络中应预期代理、防火墙或 DNS 会影响结果。

## 日志与问题报告

提交 Issue 前先审查日志和诊断输出。不要粘贴：

- `config.json.key` 或导出备份内容。
- Authorization header、API Key、AWS 凭据或客户端访问密钥。
- 带签名的临时 URL、Cookie、账号标识或内部服务地址。

优先提供 Codex Mixin 版本、操作系统、失败命令、已脱敏错误和 `doctor --json` 中不含秘密的结构化状态。
