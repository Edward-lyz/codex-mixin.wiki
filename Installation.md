# 安装

直接从 [Releases](https://github.com/Edward-lyz/codex-mixin/releases/latest) 下载对应平台和架构的发布包，**无需安装 Rust 或从源码编译**。以下以 v0.7.4 为例。

## macOS

| Mac | 文件 |
| --- | --- |
| Apple Silicon | `codex-mixin-0.7.4-aarch64-apple-darwin.dmg` |
| Intel | `codex-mixin-0.7.4-x86_64-apple-darwin.dmg` |

需要 macOS 13.1 或更新版本。打开 DMG，把 `Codex Mixin.app` 拖进「应用程序」并启动。点击菜单栏图标 →「打开控制台…」。

发布包使用 ad-hoc 签名，未做 Apple notarization。确认下载来自本项目 Release 后，如被 Gatekeeper 拦截，可运行：

```bash
xattr -dr com.apple.quarantine "/Applications/Codex Mixin.app"
```

## Windows

- 安装版：下载并运行 `codex-mixin-0.7.4-windows-x86_64-setup.exe`。
- 便携版：下载 `codex-mixin-0.7.4-windows-x86_64.zip`，解压后运行 `codex_mixin_ui.exe`，保留完整应用目录。

启动后点击系统托盘图标 →「打开控制台…」。桌面端采用原生 WinUI 3。

## Linux

用 `uname -m` 查看架构，然后下载：

| 架构 | 二进制压缩包 |
| --- | --- |
| `x86_64` | `codex-mixin-cli-0.7.4-x86_64-unknown-linux-musl.tar.gz` |
| `aarch64` / ARM64 | `codex-mixin-cli-0.7.4-aarch64-unknown-linux-musl.tar.gz` |

例如 x86_64，在下载目录执行：

```bash
tar -xzf codex-mixin-cli-0.7.4-x86_64-unknown-linux-musl.tar.gz
cd codex-mixin-cli-0.7.4-x86_64-unknown-linux-musl
./codex-mixin panel
```

在浏览器打开终端打印的带 Token 地址，面板进程需保持运行。只在本机访问可用 `./codex-mixin panel --bind 127.0.0.1:8800`。

Debian / Ubuntu 也可安装同一 Release 的对应 `.deb`，安装后运行 `codex-mixin panel`。macOS 和 Windows 也提供独立 CLI 包，通常直接使用桌面 App 更方便。

## SSH / 远程机器

在远端下载 Linux 二进制并运行：

```bash
./codex-mixin panel --bind 127.0.0.1:8800
```

在自己的电脑另开终端建立隧道，将 `<user>` 和 `<host>` 替换为远端登录信息：

```bash
ssh -N -L 8800:127.0.0.1:8800 <user>@<host>
```

本地浏览器打开 `http://127.0.0.1:8800`，粘贴远端面板打印的访问 Token。Agent 接入修改的是**远端机器**上的客户端配置。

面板绑定与模型网关绑定相互独立。默认两者都监听所有网卡，网关默认构建不校验入站 Key；限制远端网关可运行 `codex-mixin service restart --bind 127.0.0.1:8801`。更多见 [数据与安全](Data-and-Security)。

## 更新

macOS 从菜单栏「关于」→「检查更新…」；Windows 可下载新版安装器或便携包。独立 CLI 使用 `codex-mixin update`。升级后重启网关和已打开的客户端，让新接口与配置生效。

下一步：[快速开始](Quick-Start)。
