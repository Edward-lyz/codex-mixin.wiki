# 配置备份与恢复

配置备份用于两类场景：

- 保存 Provider、模型选择、Fusion 和凭据，供故障恢复。
- 把一台已配置机器的设置快速迁移到 Linux、SSH 或远端服务器。

## CLI 导出

```bash
codex-mixin config export codex-mixin-config.b64
```

导出文件使用 Base64 编码，文件权限在 Unix 系统上设置为 `0600`。写入采用临时文件加原子替换，避免中断时留下半个备份。

导出内容包括：

- Provider 定义和 API Key。
- AWS Bedrock 凭据。
- 已选择模型、缓存的模型 metadata 和 Fusion 配置。
- 网关及各客户端的本地访问密钥。
- compaction 等需要持续一致的本地秘密。

导出不会保留机器本地的监听端口。导入到另一台机器后，首次启动会动态选择空闲 loopback 端口。

## CLI 导入

```bash
codex-mixin config import codex-mixin-config.b64
codex-mixin service restart
```

导入会先完成以下检查，再替换现有配置：

1. 文件必须存在、是普通文件且不超过大小上限。
2. Base64 必须可解码为 UTF-8 JSON。
3. 配置版本、Provider 和 Fusion 引用必须有效。
4. 配置必须至少包含一个 Provider。
5. 只有全部校验通过后，才会加密并原子写入工作配置。

非法备份不会覆盖当前配置。

## macOS 一键导入和导出

菜单栏选择“高级”：

- “导出配置备份…”：选择 `.b64` 保存位置。
- “导入配置备份…”：选择备份并确认替换；App 导入后自动重启网关并刷新状态。

如果提示“配置已导入，但应用失败”，说明配置已经写入，但网关或某个客户端同步失败。运行健康检测和修复，或查看 `~/.codex-mixin/gateway.log`。

## 安全边界

**Base64 不是加密。** 任何拿到备份文件的人都可以解码其中的 API Key 和访问密钥。

- 不要提交到 Git、Issue、聊天记录或公共网盘。
- 只使用可信的点对点通道传输。
- 备份不再需要时应安全删除。
- 如果文件疑似泄露，轮换所有 Provider / AWS 凭据，并重新生成或重装客户端集成。

本机工作配置 `~/.codex-mixin/config.json` 与备份不同：工作配置使用 AES-256-GCM 加密，密钥单独存放在相邻 key 文件中。

## 兼容性

备份包含 `config_version`。较新版本导出的配置不保证能导入旧版 Codex Mixin。迁移前建议先把目标机器升级到不低于源机器的版本。

导入只恢复 Codex Mixin 主配置，不会复制 Codex 的 `auth.json`、第三方客户端自身的登录状态或 macOS LaunchAgent。导入后仍需按目标机器情况启动服务并安装对应客户端集成。
