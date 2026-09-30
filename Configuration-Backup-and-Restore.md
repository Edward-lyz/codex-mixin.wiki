# 配置备份与恢复

配置备份主要有两个用途：出问题时恢复 Provider、模型选择、Fusion 和凭据；以及把一台机器上的配置搬到 Linux、SSH 或远端服务器上。

## 导出

```bash
codex-mixin config export codex-mixin-config.b64
```

导出的文件是 Base64 编码，Unix 上的文件权限是 `0600`。写入时先写临时文件再原子替换，中途被打断也不会留下半个文件。

备份里包括：

- Provider 定义和 API Key
- AWS Bedrock 凭据
- 已选模型、缓存的模型元数据和 Fusion 配置
- 网关和各客户端的本地访问密钥
- compaction 等功能需要长期保持一致的本地密钥

备份不包含监听端口。导入到另一台机器后，第一次启动会重新选一个空闲的 loopback 端口。

## 导入

```bash
codex-mixin config import codex-mixin-config.b64
codex-mixin service restart
```

导入会先做这些检查，全部通过才替换当前配置：

1. 文件存在，是普通文件，大小没有超过上限。
2. 内容能从 Base64 解码成 UTF-8 JSON。
3. 配置版本、Provider 和 Fusion 引用都有效。
4. 至少包含一个 Provider。
5. 最后加密并原子写入工作配置。

检查不通过时，当前配置保持不变。

## 在 macOS 上导入导出

在菜单栏打开“高级”：

- “导出配置备份…”：选择 `.b64` 的保存位置。
- “导入配置备份…”：选择备份文件并确认替换。导入完成后，App 会自动重启网关并刷新状态。

如果提示“配置已导入，但应用失败”，表示配置已经写入，但网关或某个客户端没有同步成功。运行一次健康检测和修复，或者查看 `~/.codex-mixin/gateway.log`。

## 保管备份

Base64 只是编码，任何拿到备份的人都能还原出里面的 API Key 和访问密钥。所以：

- 不要提交到 Git，也不要发到 Issue、聊天群或公共网盘。
- 只用可信的点对点渠道传输。
- 用完就删。
- 如果怀疑泄露，轮换所有 Provider 和 AWS 凭据，并重新安装客户端集成。

本机的工作配置 `~/.codex-mixin/config.json` 和备份不一样：它用 AES-256-GCM 加密，密钥单独存放在旁边的 key 文件里。

## 版本兼容

备份里记录了 `config_version`。新版本导出的备份不一定能导入旧版本，迁移前先把目标机器升级到不低于源机器的版本。

导入只恢复 Codex Mixin 自己的配置，不包括 Codex 的 `auth.json`、其他客户端自己的登录状态和 macOS LaunchAgent。导入后还需要在目标机器上启动服务、安装客户端集成。
