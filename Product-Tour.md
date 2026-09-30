# 产品展示 · Product Tour

Codex Mixin 在 Windows 上是桌面 App，在 macOS 上是菜单栏 App，在 Linux、SSH 和远端开发机上是全屏 TUI。几个界面用的是同一份配置、同一个 Gateway 和同一套 CLI。

点击截图可以查看原图。

## 总览

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/APP-model-picker.png"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/APP-model-picker.png" alt="macOS model picker and benchmark window"></a><br>
      <sub>macOS · model catalog, capability state, selection and benchmark</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/CLI-Home.png"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/CLI-Home.png" alt="Codex Mixin full-screen terminal dashboard"></a><br>
      <sub>TUI · gateway, providers, quota, token usage, TTFT and throughput</sub>
    </td>
  </tr>
</table>

## Models and Services · 模型与服务

在 macOS 上，Provider 配置、模型发现、能力检查、选模型和测速都在同一个窗口里完成。连接设置和模型选择改完后，点一次“应用更改”一起保存。

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/APP-ProviderSet.png"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/APP-ProviderSet.png" alt="Models and Services connection settings"></a><br>
      <sub>Connection · credentials, DUCX auth, auxiliary model and advanced options</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/APP-ProviderModelList.png"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/APP-ProviderModelList.png" alt="Models and Services model list"></a><br>
      <sub>Models · selection, capability state, context window, TTFT and throughput</sub>
    </td>
  </tr>
</table>

## Menu bar and notifications · 菜单栏与通知

菜单栏里可以看到 Gateway 状态、Provider 额度和 Token 用量，常用操作也在这里。后台发现有模型新增或下线时，macOS 会弹出系统通知。

<table>
  <tr>
    <td width="34%" align="center">
      <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/APP-MainMenu.png"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/APP-MainMenu.png" alt="Codex Mixin macOS menu bar"></a><br>
      <sub>Menu bar · lifecycle, quota, token usage, updates and logs</sub>
    </td>
    <td width="66%" align="center">
      <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/APP-Notify.png"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/APP-Notify.png" width="520" alt="macOS model change notification"></a><br>
      <sub>Notification · added and removed models with a compact Provider summary</sub>
    </td>
  </tr>
</table>

## Fusion and native review · Fusion 与原生 Review

Fusion 有两种用法：让多个模型按 `Panel → Judge → Final` 协作，或者按本地时间切换模型（Time Rotation）。中间结果可以直接在 Codex 的原生 Review 界面里查看。

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/APP-MultiModelFusion.png"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/APP-MultiModelFusion.png" alt="Fusion multi-model orchestration settings"></a><br>
      <sub>Multi-model orchestration · 1–8 Panel models, Judge and Final</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/APP-TimeFusion.png"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/APP-TimeFusion.png" alt="Fusion time rotation settings"></a><br>
      <sub>Time rotation · per-range routing with a default model</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/fusion-review.png"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/fusion-review.png" width="720" alt="Interactive Fusion Review inside Codex"></a><br>
      <sub>Native review · expandable Panel and Judge results inside Codex</sub>
    </td>
  </tr>
</table>

## Full-screen TUI · 全屏终端控制台

不带参数运行 `codex-mixin` 就会打开 TUI，鼠标和键盘都能操作。首次配置、Provider、模型、测速、Fusion、客户端集成、更新、修复和日志都可以在这里完成。

### Home

[![TUI Home dashboard](https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/CLI-Home.png)](https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/CLI-Home.png)

### Setup

[![TUI setup workspace](https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/CLI-Setup.png)](https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/CLI-Setup.png)

### Providers

[![TUI provider workspace](https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/CLI-Providers.png)](https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/CLI-Providers.png)

### Models

[![TUI model selection](https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/CLI-models.png)](https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/CLI-models.png)

### Speed

[![TUI model benchmark](https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/CLI-Speed.png)](https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/CLI-Speed.png)

### Fusion

[![TUI Fusion orchestration](https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/CLI-Fusion.png)](https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/CLI-Fusion.png)

### Apps

[![TUI application integrations](https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/CLI-Apps.png)](https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/CLI-Apps.png)

### System

[![TUI system maintenance](https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/CLI-System.png)](https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/CLI-System.png)

### Logs

[![TUI diagnostics and logs](https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/CLI-Logs.png)](https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/CLI-Logs.png)

## Mobile remote control · 移动端远程控制

在手机上远程创建 Codex task 时，可以直接选官方模型，也可以选 Codex Mixin 管理的自定义模型。

<p align="center">
  <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/Mobile_Choice.PNG"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/Mobile_Choice.PNG" width="360" alt="Select a Codex Mixin model when creating a remote task from mobile"></a><br>
  <sub>Mobile · choose an official or Mixin-managed model</sub>
</p>

## About · 关于

About 页面显示版本、Build 号、GitHub 链接，以及一张在本机生成的 Mixin 卡片，卡片可以保存或分享。

<p align="center">
  <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/APP-About.png"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/APP-About.png" width="640" alt="Codex Mixin about window"></a><br>
  <sub>About · version, build, project link and local Mixin card</sub>
</p>

下一步：[安装](Installation) · [快速开始](Quick-Start) · [Provider 与模型](Providers-and-Models)


## 高级：用 ECH 访问官方 GPT（实验）

macOS 和 Windows 的高级菜单里有「启用 ECH 代理访问 GPT」，默认关闭。打开时会先检查连接，检查不通过或运行中连接失败，就自动关闭、改回直连，并显示原因。日志能区分启用前的检查和真实的 HTTP/WebSocket 请求。它可以和 TUN 一起用，但不保证走某个中继出口或在某个地区可用。用法和验证方法见 [ECH、日志与 TUN](ECH-GPT-Access)。

官方模型选择器的数据直接来自 [OpenAI Codex 公共仓库](Official-Model-Catalog)，和本机的 Codex CLI 版本及其缓存无关。
