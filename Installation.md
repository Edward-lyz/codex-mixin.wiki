# 安装

## macOS 菜单栏 App

从 [GitHub Releases](https://github.com/Edward-lyz/codex-mixin/releases/latest) 下载和 Mac 架构对应的 DMG：

| Mac | 文件名 |
| --- | --- |
| Apple Silicon | `codex-mixin-<version>-aarch64-apple-darwin.dmg` |
| Intel | `codex-mixin-<version>-x86_64-apple-darwin.dmg` |

App 需要 macOS 13.1 Ventura 或更新版本。打开 DMG，把 `Codex Mixin.app` 拖进 `Applications`，然后启动。

发布包只做了 ad-hoc 签名，没有 Apple Developer ID 签名，也没有 notarize。如果 Gatekeeper 提示无法验证开发者，运行：

```bash
xattr -dr com.apple.quarantine "/Applications/Codex Mixin.app"
```

系统版本低于 13.1 时，改 `Info.plist` 也没用，可执行文件本身有最低版本要求。

## Linux、SSH 和远端开发机

在同一个 Release 页面下载对应架构的 CLI 压缩包或 `.deb`：

- Linux x86_64：`codex-mixin-cli-<version>-x86_64-unknown-linux-musl.tar.gz` 或对应的 `.deb`
- Linux ARM64：`codex-mixin-cli-<version>-aarch64-unknown-linux-musl.tar.gz` 或对应的 `.deb`
- macOS CLI：选 `aarch64-apple-darwin` 或 `x86_64-apple-darwin`

解压后直接运行：

```bash
./codex-mixin
```

第一次运行会把自己安装到 `~/.local/bin/codex-mixin`，然后打开全屏 TUI。还没有配置 Provider 时，TUI 会直接进入 Setup 页面。

用 `.deb` 安装的，装好后运行 `codex-mixin` 即可。

## 检查安装

```bash
codex-mixin --version
codex-mixin --no-tui info
```

还没配置 Provider 时，`info` 会显示未配置，并给出下一步命令，这是正常的。

## 更新

macOS App 在菜单里点“检查更新”。CLI 运行：

```bash
codex-mixin update
```

它会从 GitHub Release 下载适合当前平台的版本，必要时重启本地网关。

下一步：[快速开始](Quick-Start)。
