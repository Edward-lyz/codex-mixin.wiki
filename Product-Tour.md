# 产品展示

以下包含 v0.7.4 发版期间的 macOS App，以及当前开发版本的 Windows 原生 WinUI 3 实际界面。模型、版本与用量是采集时的状态，不是固定的可用清单。

## Windows 控制台与托盘

Windows 控制台顶部提供「模型与服务」「Agent 接入」「用量明细」「上下文」。在模型页选择供应商、查看模型能力与上下文窗口，勾选模型后应用更改。

![Windows 模型与服务](https://raw.githubusercontent.com/wiki/Edward-lyz/codex-mixin/assets/Windows-Console-Models.png)

托盘展示网关状态与供应商额度，可切换圆环或条形。面板优先显示上次成功读取的额度与更新时间，后台刷新；查询期间仍可打开控制台。浅色、深色模式跟随界面设置。

<img src="https://raw.githubusercontent.com/wiki/Edward-lyz/codex-mixin/assets/Windows-Tray.png" width="360" alt="Windows 浅色模式托盘与额度圆环">

「用量明细」统计经过 Mixin 网关的请求；供应商账号额度在托盘中查看。已经打开的 Agent 会话可能仍沿用启动时的连接配置，接入后应重新打开客户端并核对新请求是否经过网关。

「上下文」集中管理上下文引擎参数。设置改变并保存后，正在运行的网关会自动重启一次以应用配置；未运行的网关保持停止。

## macOS 界面

## 模型与服务

从菜单栏或托盘选择「打开控制台…」。在「模型与服务」选择服务商，查看模型、上下文与能力；连接设置在相邻标签中。添加服务商、刷新、选择模型并保存，是首次配置的主要操作。

![模型与服务](https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/APP-Console-Models-v074.png)

## Agent 接入

顶部切换到「Agent 接入」，查看已安装版本、接入状态与可用操作。开关用于接入或恢复；部分 Agent 只有安装检测或版本信息，没有可用的模型接入适配。

![Agent 接入](https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/APP-Console-Agents-v074.png)

## 用量明细

顶部切换到「用量明细」，选择 1 / 7 / 30 天与 Provider，可聚合或按 Provider 拆分。下方逐次回复展示缓存、思考、首字延迟与速度，帮助判断一次请求的实际消耗。

![用量明细](https://raw.githubusercontent.com/Edward-lyz/codex-mixin/main/docs/assets/APP-Console-Usage-v074.png)

统计口径和保留范围见 [用量与额度](Usage-and-Quota)。

## 菜单栏、托盘与 Web

菜单栏 / 托盘保留网关启停、额度速览与控制台入口，Fusion 和配置备份放在高级菜单。Windows 使用原生 WinUI 3，控制台还提供独立的「上下文」页面。

Linux 或远端机器运行 `codex-mixin panel`，在浏览器使用「概览」「模型与服务」「用量」「Agent」「Fusion」等页面。它替代了旧 TUI，安装与远程访问方法见 [安装](Installation)。

下一步：[快速开始](Quick-Start) · [供应商与模型](Providers-and-Models) · [Fusion](Fusion)
