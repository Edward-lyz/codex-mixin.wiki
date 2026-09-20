# 常见问题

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
