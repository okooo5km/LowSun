<p align="center"><img src="images/icon.png" width="128" alt="Low Sun"></p>
<h1 align="center">Low Sun Mac 和 Windows 原生版</h1>
<p align="center">滑板速降游戏 <a href="https://claude.ai/artifact/Ad1AgixsAzWAp4y6p6zkCA">Low Sun</a> 的原生移植版。</p>
<p align="center"><a href="https://github.com/okooo5km/LowSun/releases/latest"><b>下载最新版本</b></a></p>
<p align="center"><a href="README.md">English</a> · 简体中文</p>

![Low Sun](images/screenshot.webp)

## 署名

**原作者是 [Brandon Galang（@brandongalang）](https://x.com/brandongalang)。** 原版是用 Claude Opus 5.6 做的 WebGPU 网页游戏，以公开的 Claude Artifact 形式发布，[在浏览器里就能玩](https://claude.ai/artifact/Ad1AgixsAzWAp4y6p6zkCA)，[原帖在这里](https://x.com/brandongalang/status/2135105706399613052)。

Mac 版和 Windows 版由 [@okooo5km](https://x.com/okooo5km) 制作，是非官方的移植作品：Mac 版用 Swift + Metal 重写，Windows 版用 C++ + Direct3D 12 重写。海岸、峡谷、森林三条赛道以及人物和声音都来自原版，权利归原作者所有；「黄河二十二湾」是我们新加的赛道，部分素材取自原版。本项目与 Brandon Galang 和 Anthropic 没有隶属关系，也未经其背书。如果你是原作者，希望调整或下架任何内容，请提 issue。

## 原生版多了什么

- 新赛道「黄河二十二湾」，从甘肃的黄土石林一路滑进黄河边的村子
- 影子竞速：和自己最快的一趟同场赛跑
- 登录同一账号，在 Mac 和 Windows 之间同步每条赛道的最快用时、最高得分和最快影子
- 游戏内更新：边玩边下载，想重启时再重启
- 在线排行榜，不强制登录，网页上也能看：[lowsun.5km.tech](https://lowsun.5km.tech)
- 支持 4K 和高刷新率屏幕，带超分和动态分辨率
- 窗口和全屏，Mac 版还有无边框模式
- 画质、声音、按键设置，还有性能浮层
- 支持键盘和手柄，按键图标会跟着手柄类型变
- 中英双语

## 安装

**Mac** 打开 [LowSun.dmg](https://github.com/okooo5km/LowSun/releases/latest/download/LowSun.dmg)，把图标拖进「应用程序」。应用已签名并通过苹果公证。

**Windows**

- **安装版（推荐）** 运行 [LowSun-Setup.exe](https://github.com/okooo5km/LowSun/releases/latest/download/LowSun-Setup.exe)，装好后从开始菜单启动。默认装到 `%LOCALAPPDATA%\Programs\Low Sun`，无需管理员权限。可在 Windows「设置 → 应用」中卸载，默认保留成绩、影子录像和设置。
- **免安装版** 把 [LowSun-Windows-x64.zip](https://github.com/okooo5km/LowSun/releases/latest/download/LowSun-Windows-x64.zip) 完整解压到有写入权限的目录，再运行 `LowSun.exe`。请保留整个文件夹，方便游戏内更新。

两个版本共用存档。覆盖安装前请先退出游戏。安装程序和游戏都没有代码签名。若出现「Windows 已保护你的电脑」，请先核对下载文件的 SHA-256 与[发布页](https://github.com/okooo5km/LowSun/releases/latest)一致，再点「更多信息 → 仍要运行」。

## 系统要求

| | Mac | Windows |
|---|---|---|
| 系统 | macOS 26 或更高版本 | 64 位 Windows 10 21H2 或更新 |
| 硬件 | Apple 芯片 | 支持 DirectX 12（功能级别 12_0）的显卡 |
| 测试过 | M5 Pro、M1 Pro | RTX 3070、RX 7900 XT |

下面是我们的测试设备，不是游戏的上限。两台 PC 都已经跑满屏幕的刷新率，换刷新率更高的屏幕，帧率可能还会更高。画面经超分放大到输出分辨率。

| 我们的测试设备 | 输出 | 平均 |
|---|---|---|
| MacBook Pro 14 英寸，M1 Pro（「中」预设） | 3024×1964，120 Hz | 103～117 帧 |
| RTX 3070（默认画质） | 3840×2400，60 Hz | 60 帧 |
| RX 7900 XT（默认画质） | 3840×2160，120 Hz | 120 帧 |

在 M1、M2 上想要更清晰，可以选「高」预设，或把帧率上限设成 60。

## 操作

| 动作 | 按键 |
|---|---|
| 转向 | ← → 或 A D |
| 抱团加速 | ↑ 或 W |
| 侧滑 | 空格、Shift、↓ 或 S |
| 开关影子竞速 | G |
| 有新版时，查看更新 | U |
| 重新开始 | R |
| 暂停 | Esc 或 P |
| 隐藏界面 | H |
| 性能浮层 | F |
| 全屏 | Mac：⌃⌘F 或 ⌥回车 · Windows：Alt+回车 |

按键可以在设置里改。选赛道的界面上，← → 换赛道，Q / E 换地图，空格一律出发，回车按下带橙框的按钮。

两个平台都能用手柄。游戏会认出 Xbox、PlayStation 和任天堂手柄，显示对应的按键图标；认错了可以在「设置 → 操控」里手动选。用任天堂图标时，右边的 A 确认，下边的 B 返回。

我们真正拿来玩过的手柄只有盖世小鸡 Nova 2 Lite，Xbox 模式，走无线接收器。从 1.2 起，Windows 版也能直接读取 PS4、PS5 和 Switch Pro 手柄，但只做过模拟测试。如果手柄在 Windows 上不对劲，可以运行 `LowSun.exe --no-hid`，只认 Xbox 类手柄，也欢迎提 issue 告诉我们。

## Windows 版说明

- 没有帧生成和无边框模式。
- 每条路线第一次进会多等几秒，显卡驱动在准备着色器。
- 还没测过：HDR 显示器、插拔显示器、睡眠唤醒、Intel 显卡和较老的 AMD 显卡。
- 设置和成绩在 `%APPDATA%\LowSun`；日志和崩溃记录在 `%LOCALAPPDATA%\LowSun`，只留在你的电脑上。

## 排行榜和隐私

登录不是必须的。验证码通过邮件发送，数据库里只存邮箱的加盐哈希，不存原文。昵称、头像、平台和最好成绩会公开显示。从 1.3.1 起，登录后每条赛道最快的有效影子录像会上传到你的账号，供你在其他设备上使用。录像仅本人可读取，不会显示在排行榜上。游客录像保存在本机。

源码暂未公开。
