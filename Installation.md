# 安装

## macOS 菜单栏 App

从 [GitHub Releases](https://github.com/Edward-lyz/codex-mixin/releases/latest) 下载与 Mac 架构匹配的 DMG：

| Mac | 文件名 |
| --- | --- |
| Apple Silicon | `codex-mixin-<version>-aarch64-apple-darwin.dmg` |
| Intel | `codex-mixin-<version>-x86_64-apple-darwin.dmg` |

菜单栏 App 支持 macOS 13.1 Ventura 及以上版本。打开 DMG，把 `Codex Mixin.app` 拖到 `Applications` 后启动。

发布包带有 ad-hoc bundle 签名，但尚未使用 Apple Developer ID 签名，也未 notarize。如果 Gatekeeper 只提示无法验证开发者，可执行：

```bash
xattr -dr com.apple.quarantine "/Applications/Codex Mixin.app"
```

不要用修改 `Info.plist` 的方式绕过系统版本要求；它不能改变可执行文件的最低 macOS 版本。

## Linux、SSH 和远端开发机

从同一个 Release 页面下载当前架构的 CLI 压缩包或 `.deb`：

- Linux x86_64：`codex-mixin-cli-<version>-x86_64-unknown-linux-musl.tar.gz` 或对应 `.deb`
- Linux ARM64：`codex-mixin-cli-<version>-aarch64-unknown-linux-musl.tar.gz` 或对应 `.deb`
- macOS CLI：选择 `aarch64-apple-darwin` 或 `x86_64-apple-darwin`

解压后直接运行二进制，不带 subcommand：

```bash
./codex-mixin
```

第一次启动会尝试安装到用户级目录 `~/.local/bin/codex-mixin`，然后进入全屏 TUI。没有 Provider 配置时，TUI 会自动打开 Setup 页面。

如果使用 `.deb`，按系统包管理方式安装后运行：

```bash
codex-mixin
```

## 验证安装

```bash
codex-mixin --version
codex-mixin --no-tui info
```

未配置 Provider 时，`info` 会明确返回未配置状态和下一条建议命令；这不是安装失败。

## 更新

macOS App 可从菜单中的“检查更新”更新。CLI 可运行：

```bash
codex-mixin update
```

更新命令会从 GitHub Release 获取适合当前平台的版本，并在需要时重启本地网关。

下一步：[快速开始](Quick-Start)。
