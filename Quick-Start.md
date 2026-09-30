# 快速开始

## macOS

1. 启动 `Codex Mixin.app`，点击菜单栏图标。
2. 打开“模型与服务…”。
3. 选择 Provider 预设，填写 API Key 和该 Provider 需要的其他凭据。
4. 获取模型列表，勾选要在 Codex 中使用的模型，点击“应用更改”。
5. 启动本地网关。
6. 在“安装与恢复”里选择“安装到 Codex…”。
7. 选择“官方账号模式”或“仅自定义模型模式”。
8. 重启 Codex App；如果用的是 Codex CLI，开一个新会话。

大多数人选“官方账号模式”就好：官方 GPT 仍然走 Codex 登录和官方后端，自定义模型经本地网关转发。

## Linux、SSH 和远端服务器

直接运行：

```bash
codex-mixin
```

在 TUI 里一般按这个顺序操作：

1. **Setup**：选择 Provider，填写凭据，保存并启动 Gateway。
2. **Providers**：查看连接状态，测试、启停、排序或编辑 Provider。
3. **Models**：发现模型、探测能力，勾选要用的模型。
4. **Apps**：把 Codex 或其他客户端接进来。
5. **Home**：确认 Gateway、Provider、额度和 Token 用量。
6. **System / Logs**：更新、运行 doctor、看日志。

顶部标签可以用鼠标点，也可以用 `Tab` 和 `Shift-Tab` 切换。每个页面底部会显示快捷键。

## 不用交互完成首次配置

写脚本或者终端不支持全屏时，可以一条命令完成：

```bash
codex-mixin setup \
  --preset openrouter \
  --key "$OPENROUTER_API_KEY" \
  --codex-mode custom
```

Baidu OneAPI 还要填额度用户名：

```bash
codex-mixin setup \
  --preset baidu-oneapi \
  --key "$ONEAPI_API_KEY" \
  --quota-username "$ONEAPI_USERNAME" \
  --codex-mode skip
```

密钥最好从临时环境变量读取，用完清掉，别直接写在命令里留在 shell history 中。

## 用备份配置远端机器

在已经配好的机器上导出：

```bash
codex-mixin config export codex-mixin-config.b64
```

把文件通过可信渠道复制到远端，然后运行：

```bash
codex-mixin config import codex-mixin-config.b64
codex-mixin service start
codex-mixin connect codex --custom-only
```

备份不带原机器的监听端口。远端机器会自己申请一个空闲的 loopback 端口，并写进已安装的客户端配置。

## 检查是否配好

```bash
codex-mixin info
codex-mixin service status
codex-mixin doctor --quick
```

Provider 显示已配置，Gateway 是 running，endpoint 是 `127.0.0.1` 加一个非零端口，就说明基础配置完成了。
