# GES2953 COCKPIT

[English](README.en.md) · [安装与升级](INSTALL.md)

《星际公民》Windows x64 座舱仪表盘。把飞船仪表放到第二块屏幕、手机或平板上，也可以离线试排布局。

**稳定版 5.0.0**　[国内下载 · CNB](https://cnb.cool/GESLEE9933/GES2953-COCKPIT/-/releases) · [GitHub 下载安装包](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/download/windows-stable-v5.0.0/GES2953-COCKPIT-5.0.0-Setup-x64.exe) · [本版日志与校验值](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.0)

已安装的用户可在启动器或仪表盘打开「在线更新」，保存编辑后选择「立即更新并重启」。

## 5.0.0 更新要点

- 在首页选择要运行的模块，例如「实时遥测」和「画布与组件」，点「启动所选」一起运行。每一行也能单独启停。自动恢复会记住上次连上游戏时的组合。没进游戏？点「离线预览」先看布局。
- 在画布中添加艾希。她会随播报做口型和表情，也会回应键鼠动作和飞行过载。想让她留在桌面上，可单独悬浮，调整大小和透明度，再开启鼠标穿透。
- 点首页「舰载伙伴」，为艾希选择卡通或经典声线。飞行、跃迁、战斗和生命体征变化都有对应播报。卡通声线还会介绍主要地点，偶尔在游戏内到账播报后接话。
- 在画布中添加物理挂件，选择造型或导入自己的图片，再调节绳长和阻尼。打开模拟预览，观察挂件如何随飞船运动摆动。已投放到桌面的组件也会同步预览。
- 在空白处拖框，或按住 Ctrl 点选增减组件，按住 Shift 可连续选择。选好后一起移动、对齐、等距排列或编组。「快速排列」可预览布局并保存模板。按 F1 查看图文教程。
- 屏幕提示与声音可分开设置。在「语音中心」按分类开关播报、调整音量、指定设备并试听。找到「到账提醒」一行，可单独调整游戏内到账的金币声和金额播报。
- 电脑和手机连到同一局域网。在「移动副屏」允许局域网连接，选择「仅语音」。手机扫码后点「接收电脑音频」，保持网页在前台。回电脑打开「语音中心 → 管理输出」，选手机并试听。可显示播放波形。仅语音不传画布，也不授予船控。
- 二维码和配对码到期自动刷新。连不上时，在「移动副屏」选择手机所在的网络，检查本机 HTTPS 和防火墙，或导出脱敏诊断报告。自定义快捷键在「按键面板 → 编辑布局」设置，键位自动分配。保存布局不会授权，重连后需在电脑重新授权。
- 在游戏「选项菜单」打开最右侧的「通讯、面部捕捉、VR & 头瞄」，滚到最底部。同机看仪表只需把「本地服务访问」设为「仅本地」，「游戏遥测」设为「是」。复制自己的访问口令，粘贴到座舱「游戏连接」。无需开启船控。
- 仪表读数不变时复用已有画面，减少桌面和移动副屏的重复绘制。断流后减少重复请求，避免反复扫描外设。隐藏或关闭媒体后减少后台加载。
- 修复地点介绍漏播、重置播报丢失声线、粘贴配对码缺位、浏览器反复重连、拖动快捷方式误打开和多选只移动一项。启动偏好保存失败会提示，更新失败后保留错误状态，重试仍会重新验签。
- 升级前请保存编辑并从托盘退出座舱。首次升级到 5.0 会开启已支持的播报场景，之后保留你的修改。想减少播报，可在「座舱播报 → 高级自定义」调整场景和频率。手机回到前台或重连后，请再次点「接收电脑音频」。

**历次稳定版日志**　[5.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.0) · [3.1.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.1.1) · [3.1.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.1.0) · [3.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.0.0) · [2.2.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.2.0) · [2.0.2](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.2) · [2.0.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.1) · [2.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.0) · [1.8.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.8.0) · [1.7.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.7.1) · [1.6.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.6.0) · [1.4.2](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.2) · [1.4.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.1) · [1.4.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.0) · [1.3.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.3.0)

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
