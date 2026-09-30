# 产品展示 · Product Tour

Codex Mixin 为 Windows 提供桌面 App，为 macOS 提供原生菜单栏 App，为 Linux、SSH 和远端开发机提供完整的全屏 TUI。各界面共享同一份配置、Gateway 和 CLI contract。

点击任意截图可查看原图。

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

macOS 在一个窗口中完成 Provider 配置、模型发现、能力检查、模型选择和测速。连接设置与模型选择通过一次“应用更改”提交。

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

菜单栏集中显示 Gateway 状态、Provider 额度、Token 用量和常用动作。后台发现模型新增或下线时，macOS 会发送系统通知。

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

Fusion 支持并行 `Panel → Judge → Final` 多模型编排，以及按本地时间路由的 Time Rotation。中间结果可以直接显示为 Codex 原生 Review。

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

不带参数运行 `codex-mixin` 即可打开支持鼠标和键盘的 TUI，覆盖首次配置、Provider、模型、测速、Fusion、客户端集成、更新、修复和日志。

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

远程创建 Codex task 时，可以直接选择官方模型或 Codex Mixin 托管的自定义模型。

<p align="center">
  <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/Mobile_Choice.PNG"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/Mobile_Choice.PNG" width="360" alt="Select a Codex Mixin model when creating a remote task from mobile"></a><br>
  <sub>Mobile · choose an official or Mixin-managed model</sub>
</p>

## About · 关于

About 页面展示版本、Build、GitHub 链接和本机生成的 Mixin 卡片；卡片可以保存或分享。

<p align="center">
  <a href="https://github.com/Edward-lyz/codex-mixin/blob/main/docs/assets/APP-About.png"><img src="https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/APP-About.png" width="640" alt="Codex Mixin about window"></a><br>
  <sub>About · version, build, project link and local Mixin card</sub>
</p>

下一步：[安装](Installation) · [快速开始](Quick-Start) · [Provider 与模型](Providers-and-Models)


## 高级：官方 GPT ECH 访问（实验）

macOS 和 Windows 的高级菜单提供「启用 ECH 代理访问 GPT」。默认关闭，启用前检查连接；失败自动关闭、回退直连并显示原因。
成功日志区分预检查和真实 HTTP/WebSocket 请求，可与 TUN 共存，但不保证某个中继出口或地区可用性。操作和验证方法见 [ECH、日志与 TUN](ECH-GPT-Access)。

官方模型选择器的元数据直接同步 [OpenAI Codex 公共仓库](Official-Model-Catalog)，不再依赖 Codex CLI 版本或其模型缓存。
