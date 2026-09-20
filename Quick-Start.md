# 快速开始

## macOS

1. 启动 `Codex Mixin.app`，点击菜单栏图标。
2. 打开“模型与服务…”。
3. 选择 Provider preset，填写 API Key 和该 Provider 需要的额外凭据。
4. 获取模型列表，勾选要加入 Codex 的模型，点击“应用更改”。
5. 启动本地网关。
6. 从“安装与恢复”选择“安装到 Codex…”。
7. 明确选择“官方账号模式”或“仅自定义模型模式”。
8. 重启 Codex App；Codex CLI 则开启新会话。

推荐使用“官方账号模式”：官方 GPT 继续使用 Codex OAuth 和官方后端，自定义模型经本地网关转发。

## Linux、SSH 和远端服务器

直接运行：

```bash
codex-mixin
```

TUI 的建议流程是：

1. **Setup**：选择 Provider，填写凭据，保存配置并启动 Gateway。
2. **Providers**：检查连接状态，测试、启停、排序或编辑 Provider。
3. **Models**：发现模型、探测能力、选择加入 Codex 的模型。
4. **Apps**：安装 Codex 或其他客户端集成。
5. **Home**：确认 Gateway、Provider、额度和 Token 状态。
6. **System / Logs**：执行更新、doctor 和日志检查。

顶部标签可用鼠标点击；`Tab` 和 `Shift-Tab` 可切换页面，当前页面底部显示快捷键。

## 无交互首次配置

适合脚本或没有完整终端的环境：

```bash
codex-mixin setup \
  --preset openrouter \
  --key "$OPENROUTER_API_KEY" \
  --codex-mode custom
```

Baidu OneAPI 还需要额度用户名：

```bash
codex-mixin setup \
  --preset baidu-oneapi \
  --key "$ONEAPI_API_KEY" \
  --quota-username "$ONEAPI_USERNAME" \
  --codex-mode skip
```

不要把真实密钥写进 shell history。优先从临时环境变量读取，并及时清理会话环境。

## 用备份快速配置远端机器

在已配置机器导出：

```bash
codex-mixin config export codex-mixin-config.b64
```

把文件通过可信渠道复制到远端，然后：

```bash
codex-mixin config import codex-mixin-config.b64
codex-mixin service start
codex-mixin connect codex --custom-only
```

备份不携带原机器的监听端口。目标机器会向操作系统申请空闲 loopback 端口，并把实际地址同步到已安装的客户端配置。

## 完成后的检查

```bash
codex-mixin info
codex-mixin service status
codex-mixin doctor --quick
```

看到 Provider 已配置、Gateway 为 running、endpoint 为 `127.0.0.1` 上的非零端口，即完成基础配置。
