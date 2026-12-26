# GES2953 COCKPIT

[English](README.en.md) · [安装与升级](INSTALL.md)

《星际公民》Windows x64 座舱仪表盘。把飞船仪表放到第二块屏幕、手机或平板上，也可以离线试排布局。

**稳定版 6.0.2**　[国内下载 · CNB](https://cnb.cool/GESLEE9933/GES2953-COCKPIT/-/releases) · [GitHub 下载安装包](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/download/windows-stable-v6.0.2/GES2953-COCKPIT-6.0.2-Setup-x64.exe) · [本版日志与校验值](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v6.0.2)

已安装的用户可在启动器或仪表盘打开「在线更新」，保存编辑后选择「立即更新并重启」。

## 6.0.2 更新要点

- 恢复主窗左侧磨砂导航，动态背景只在控制中心的「准备启动」横幅内播放。
- 本次升级首次启动将开启本机 Game.log 读取，包括此前已关闭的用户。仅在本机读取新增通知，日志不上传。在连接诊断或播报高级设置中关闭后会保留选择。

**历次稳定版日志**　[6.0.2](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v6.0.2) · [6.0.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v6.0.1) · [6.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v6.0.0) · [5.0.8](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.8) · [5.0.7](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.7) · [5.0.6](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.6) · [5.0.5](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.5) · [5.0.4](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.4) · [5.0.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.1) · [5.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.0) · [3.1.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.1.1) · [3.1.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.1.0) · [3.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.0.0) · [2.2.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.2.0) · [2.0.2](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.2) · [2.0.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.1) · [2.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.0) · [1.8.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.8.0) · [1.7.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.7.1) · [1.6.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.6.0) · [1.4.2](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.2) · [1.4.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.1) · [1.4.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.0) · [1.3.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.3.0)

## 快速上手

- **多屏画布**　把仪表拖到目标屏幕，在编辑器按 F1 查看图文教程。
- **离线预览**　无需启动游戏即可预览正常飞行、战斗受损、量子航行和紧急报警。预览不会发送指令。
- **移动副屏**　用手机或平板扫码，在浏览器打开，无需安装应用。在电脑上确认只读或完整船控，之后可调整或撤销授权。
- **语音与外设**　可选艾希的卡通、经典声线或自定义语音，支持妙联宝 MiraBox 和 Elgato Stream Deck 配套插件。

本仓库仅分发软件和签名更新清单。请勿在公开页面提交口令、日志或个人配置。

本项目是银河探索协会制作的非官方免费工具，与 Cloud Imperium Games 或 Roberts Space Industries 无隶属关系。仅限非商业使用。许可及第三方声明随安装包提供。遥测用于仪表显示，开启副屏后可发送到配对设备。设置保存在本机，卸载时可选择清除。游戏连接需要本地遥测服务，模拟数据仅供预览。

## 隐私与统计

两项默认关闭，可在「全局设置 → 隐私与统计」分别开启或关闭。开启后，启动器将所选数据发送到第三方 PostHog Cloud 美国服务器（us.i.posthog.com），供 GES2953 团队分析。

- 使用统计帮助改进常用功能，包括运行时长、功能和组件使用情况、显示端类型及更新结果。
- 错误与崩溃报告帮助定位故障，包括模块、事件类型、错误码和次数。

每项使用独立随机 ID，附软件版本、运行环境和统计时间。每次启动后，各项从授权生效起 15 分钟后首次尝试发送，之后每 24 小时一次。正常退出或关机时也会尝试发送，不等待网络。待发数据只在内存中汇总，发送失败即丢弃。可预览或一键清除全部待发数据，清除后已开启的项目重新累计。最近一次尝试的时间和结果保存在本机，关闭对应开关时清除。接收方可见连接 IP，项目设置为不将 IP 存入事件。关闭后立即停止该项上报，清除待发数据和 ID，已送达的数据无法撤回。可在同一页展开「数据如何发送」查看流程和示例。

支持和隐私联络入口为 https://github.com/liq60072-cmd/GES2953-COCKPIT/issues 。公开留言仅请求联系，勿提交个人资料、设备序列号、配对码、游戏口令或日志。
