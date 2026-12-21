<div align="center">

# MacAppBox · 苹果软件盒子

**专注 macOS 工具与开源生态的独立开发者项目。**

我们认真做自己的 Mac 应用，也认真整理真正开源、值得用的 Mac 软件。

[🌐 官网](https://www.macappbox.com) · [🚀 自研 App](https://www.macappbox.com/#apps) · [📚 开源清单：OpenApps](https://macappbox.github.io/openapps/)

</div>

---

## 关于 MacAppBox

MacAppBox（苹果软件盒子）是一个面向 macOS 用户的软件项目与内容站，由独立开发者维护。我们相信好的工具应该**好用、透明、尊重用户**——不靠捆绑、不靠诱导、不牺牲隐私。

围绕这个理念，我们做了两条线：

- **自研应用**：从零设计、原生实现的 macOS 工具，细节按真机实测反复打磨。目前已有 **11 款自研 App**，覆盖系统工具、效率、影音、办公、健康等场景。
- **开源收集**：一个持续维护的 macOS 开源应用索引，帮大家找到免费、可审计、无订阅陷阱的好软件。

> 我们只提供自研软件与开源/免费软件的官方获取渠道，不提供、也不推广任何破解补丁、激活器或盗版内容。

---

## 🚀 自研 App 矩阵

全部由 MacAppBox 独立研发，原生实现，注重隐私与细节。

| App | 定位 | 版本 | 系统要求 |
|-----|------|------|----------|
| **[LaunchBox](https://www.macappbox.com/a/launchbox.html)** | Launchpad 风格启动台 | — | macOS 14+ |
| **[WallHome](https://www.macappbox.com/a/wallhome.html)** | 动态视频壁纸 | v0.1.3 | macOS 12+ |
| **[MacCleanBox](https://www.macappbox.com/a/maccleanbox.html)** | 系统清理与优化 | v1.0.3 | macOS 14+ |
| **[LookAnyway](https://www.macappbox.com/a/lookanyway.html)** | 智能护眼休息提醒 | v1.5.0 | macOS 13+ |
| **[MathOCR](https://www.macappbox.com/a/mathocr.html)** | 公式截图识别转 LaTeX | v1.1.0 | macOS 12+ |
| **[SoundPort](https://www.macappbox.com/a/soundport.html)** | 按应用音量与多设备输出音频控制台 | v1.0.0 | — |
| **[MacTTPlayer](https://www.macappbox.com/a/macttplayer.html)** | 支持千千静听皮肤的音乐播放器 | v0.1.1 | — |
| **[简看 CAD](https://www.macappbox.com/a/cadviewer.html)** | 轻量 DWG/DXF 看图与测量 | v0.1.0 | macOS 13+ |
| **[IPTVBox](https://www.macappbox.com/a/iptvbox.html)** | IPTV 直播播放器 | v1.0.0 | — |
| **[BatteryBox](https://www.macappbox.com/a/batterybox.html)** | 电池健康度查询与充电限制 | v1.2 | — |
| **[RadioBox](https://www.macappbox.com/a/radiobox.html)** | 中国电台在线收听 | v1.0.0 | macOS 14+ |

### 焦点 App：LaunchBox — 把启动台，做成你喜欢的样子

一款从零独立实现的 **Launchpad 风格启动台**，原生 AppKit + Swift 5.10 打造，专为 macOS 14 Sonoma 及以上系统设计。系统启动台在 macOS 26 上变成了 Spotlight 的样子，LaunchBox 保留了全屏网格那套熟悉手感，并把尺寸、曲线与命中框重新校准。

**核心能力**

- 🧊 **真机级排版** — 可见图标 115pt、两侧留白 16%、七列五行，尺寸与留白实时可调
- ⌨️ **输入即达** — 中文名、英文名、首字母、Bundle ID 都能搜，`gc` 直接找到 Google Chrome
- 🖱️ **六种翻页，一种手感** — 滚轮、触控板、侧键、拖拽、贴边跨页与动画共用连续横移与吸附回弹
- 📁 **拖一拖就整理好** — 长按 0.5 秒进入编辑态，排序、合并文件夹、3×3 九宫格图标
- 🧹 **纯净卸载** — 应用与可明确归属的残留一起进废纸篓，逐条列出、随时恢复
- 🌍 **七种语言即时切换** — 简体中文 / English / Français / Deutsch / 日本語 / Русский / Español

**技术细节**：原生 AppKit + Swift 5.10 · macOS 14+ · Universal（Apple Silicon + Intel）· 248 项单元测试 · 授权版提供 30 天试用

- 官网与下载：<https://macappbox.github.io/launchbox/>
- 产品介绍：<https://www.macappbox.com/a/launchbox.html>

### 其余自研 App 速览

<details>
<summary><b>WallHome</b> · 动态视频壁纸 — 把 Mac 桌面变成一扇会呼吸的窗</summary>

原生 Swift 动态壁纸应用，把循环视频铺满桌面层，常态 CPU 占用低于 2%。支持多显示器独立壁纸或镜像、自定义 MP4 导入、锁屏动态壁纸、在线目录懒下载与关键词搜索。免登录、无广告、无追踪，最低 macOS 12。v0.1.3 · [详情](https://www.macappbox.com/a/wallhome.html)

</details>

<details>
<summary><b>MacCleanBox</b> · 系统清理与优化 — 完全免费的专业级系统管家</summary>

17 类垃圾文件智能清理，覆盖系统与用户缓存、主流浏览器数据、常用应用缓存、Xcode 开发工具产物、34 种项目构建残留、Apple Silicon 专属缓存等。另有应用卸载、磁盘分析、启动项管理、DNS 检测与 Finder 缓存刷新。极简流程：扫描 → 查看 → 勾选 → 清理。macOS 14+，v1.0.3 · [详情](https://www.macappbox.com/a/maccleanbox.html)

</details>

<details>
<summary><b>LookAnyway</b> · 智能护眼休息提醒 — 知道什么时候"闭嘴"的提醒应用</summary>

基于 20-20-20 规则，装完即用、无需任何系统授权。七个场景自动暂停（会议、录屏、全屏、视频、空闲、指定应用、冷却），通过打字检测、麦克风占用等判断绕过权限弹窗。纯 Swift + SwiftUI + AppKit 手写、零第三方依赖、菜单栏常驻。含 Screen Score 统计、多种节奏预设与全屏休息界面。macOS 13+，v1.5.0 · [详情](https://www.macappbox.com/a/lookanyway.html)

</details>

<details>
<summary><b>MathOCR</b> · 公式截图识别 — 框选即转 LaTeX，一键插入 Word</summary>

菜单栏常驻，全局快捷键框选公式即转可编辑 LaTeX。三种识别引擎（快速 / 混排离线 / AI 高精度）按场景切换，前两种完全本地运行、图片不出机。内置公式编辑器与 MathJax 实时预览，可一键以 Word 原生公式对象插入并自动编号，支持复制 SVG、导出 PNG/MathML。Intel 与 Apple Silicon，macOS 12+，v1.1.0 · [详情](https://www.macappbox.com/a/mathocr.html)

</details>

<details>
<summary><b>SoundPort 音控台</b> · 按应用音量与多设备输出音频控制台</summary>

菜单栏音频控制台，把 macOS 分散的音量控制集中到一个面板。为每个应用独立调音量与静音（四档增益 1×–4×），经聚合设备把同一应用镜像输出到多台设备，灵活路由应用到指定输出。10 段参量均衡器（32 Hz–16 kHz、±18 dB、16 种预设）、1024 点实时频谱、立体声电平表，界面支持 8 种语言。v1.0.0 · [详情](https://www.macappbox.com/a/soundport.html)

</details>

<details>
<summary><b>MacTTPlayer</b> · 支持千千静听皮肤的音乐播放器</summary>

直接加载千千静听原始 `.skn` 皮肤文件，无需转换，在现代 Mac 上重现经典界面。加入在线歌词与在线刮削（自动补全封面与元数据）等现代功能，专注本地高品质曲库的纯粹听歌体验。v0.1.1 · [详情](https://www.macappbox.com/a/macttplayer.html)

</details>

<details>
<summary><b>简看 CAD</b> · 轻量 Mac DWG/DXF 看图与测量工具</summary>

秒开 DXF / DWG / DWF / DWFX / XPS 图纸，流畅平移缩放、带网格底图。真正的测量工具：距离、角度、面积，实时显示坐标与缩放比例。图层显示/隐藏/隔离与搜索，一键导出 PNG/PDF。本地优先，无账号、无云端上传，明/暗主题与中英双语。macOS 13+，v0.1.0 · [详情](https://www.macappbox.com/a/cadviewer.html)

</details>

<details>
<summary><b>IPTVBox</b> · macOS IPTV 直播播放器</summary>

原生 SwiftUI 编写，深色三栏界面。自动识别 M3U/M3U8 与 TXT/DIYP 双格式播放列表，同一频道多线路合并、失败自动切换，支持画中画、全屏与音量记忆。内置开箱即用的直播源，可自定义添加任意源或导入本地文件（GB18030 编码自动回退）。快捷键齐全，Core/Player/Views 分层清晰便于二次开发。v1.0.0 · [详情](https://www.macappbox.com/a/iptvbox.html)

</details>

<details>
<summary><b>BatteryBox</b> · Mac 电池健康度查询与充电限制工具</summary>

菜单栏电池管理应用，把分散的电池信息集中展示：设计/实际容量、健康度百分比、循环次数、温度、充电功率与电流电压、剩余续航。核心的充电上限设置（如 80%）可减少长期满电损耗，延长电池寿命。适合长期插电办公的 MacBook 用户。原生 M 芯片，v1.2 · [详情](https://www.macappbox.com/a/batterybox.html)

</details>

<details>
<summary><b>RadioBox</b> · 中国电台在线收听</summary>

原生 SwiftUI 电台应用，只做中国台，全中文界面、无账号、无推荐算法。内置 116 个精选台（央广、CRI、CCTV 伴音、各省市交通/音乐/新闻台），并接入 Radio Browser 公共库（900+ 国内电台）。多关键词 AND 搜索、收藏与最近播放、定时关闭、系统媒体键控制，播放失败有明确重试提示。macOS 14+，v1.0.0 · [详情](https://www.macappbox.com/a/radiobox.html)

</details>

> 上述 App 均为 MacAppBox 自研的正版软件，通过官网页面提供获取渠道，非破解软件。

---

## 📚 开源项目

### OpenApps — macOS 开源应用收集

收录真正开源、装在 macOS 上就能用的应用。所有数据维护在 `data/apps.json`，README 与网页均由脚本生成。

- **309 个应用**，覆盖 **12 个分类**（效率工具、系统与硬件、开发者工具、影音、笔记、通讯、AI 客户端、浏览器、安全与网络、实用小工具、设计与图像、游戏）
- **收录标准**：源码公开在 GitHub 且带可识别开源许可证、提供 macOS 可用形态；不收录纯命令行、闭源或「源码可见但无许可」项目；已归档项目标注 ⚠️ 并逐步移出，超过一年未提交标注 ⏳
- **Star 数**每日同步 GitHub 实时数据
- 许可证：MIT

**在线浏览**：<https://macappbox.github.io/openapps/>　·　**参与贡献**：欢迎通过 Issue 投稿或 Pull Request 提交应用。

---

## 🔗 相关链接

| 资源 | 地址 |
|------|------|
| MacAppBox 官网 | <https://www.macappbox.com> |
| LaunchBox 官网 | <https://macappbox.github.io/launchbox/> |
| OpenApps 在线浏览 | <https://macappbox.github.io/openapps/> |
| OpenApps 仓库 | <https://github.com/macappbox/openapps> |

---

<div align="center">

用原生代码认真做工具，用开源精神认真做整理。

</div>
