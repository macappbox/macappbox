<div align="center">

# MacAppBox · 苹果软件盒子

**专注 macOS 工具与开源生态的独立开发者项目。**

本站只做两件事：认真做自己的 Mac 应用，认真整理真正开源、值得用的 Mac 软件。

[🌐 官网](https://www.macappbox.com) · [🚀 自研 App：LaunchBox](https://macappbox.github.io/launchbox/) · [📚 开源清单：OpenApps](https://macappbox.github.io/openapps/)

</div>

---

## 关于 MacAppBox

MacAppBox（苹果软件盒子）是一个面向 macOS 用户的软件项目与内容站，由独立开发者维护。我们相信好的工具应该**好用、透明、尊重用户**——不靠捆绑、不靠诱导、不牺牲隐私。

围绕这个理念，我们做了两条线：

- **自研应用**：从零设计、原生实现的 macOS 工具，细节按真机实测反复打磨。
- **开源收集**：一个持续维护的 macOS 开源应用索引，帮大家找到免费、可审计、无订阅陷阱的好软件。

> 我们只提供自研软件与开源/免费软件的官方获取渠道，不提供、也不推广任何破解补丁、激活器或盗版内容。

---

## 🚀 自研 App

### LaunchBox — 把启动台，做成你喜欢的样子

一款从零独立实现的 **Launchpad 风格启动台**，原生 AppKit + Swift 5.10 打造，专为 macOS 14 Sonoma 及以上系统设计。系统启动台在 macOS 26 上变成了 Spotlight 的样子，LaunchBox 保留了全屏网格那套熟悉手感，并把尺寸、曲线与命中框重新校准。

**核心能力**

- 🧊 **真机级排版** — 可见图标 115pt、两侧留白 16%、七列五行，尺寸与留白实时可调，默认即系统尺寸
- ⌨️ **输入即达** — 中文名、英文名、首字母、Bundle ID 都能搜，`gc` 直接找到 Google Chrome，回车启动
- 🖱️ **六种翻页，一种手感** — 滚轮、触控板、侧键、拖拽、贴边跨页与动画，共用连续横移与吸附回弹
- 📁 **拖一拖就整理好** — 长按 0.5 秒进入编辑态，排序、合并文件夹、3×3 九宫格图标
- 🧹 **纯净卸载** — 应用与可明确归属的残留一起进废纸篓，逐条列出、随时恢复，系统应用禁止卸载
- 🌍 **七种语言即时切换** — 简体中文 / English / Français / Deutsch / 日本語 / Русский / Español

**技术细节**

| 项目 | 说明 |
|------|------|
| 技术栈 | 原生 AppKit + Swift 5.10 |
| 系统要求 | macOS 14.0 Sonoma 或更高 |
| 架构 | Universal（Apple Silicon + Intel） |
| 授权 | 授权版，提供 30 天试用，按设备记录 |
| 质量 | 248 项纯逻辑单元测试 |

**获取方式**

- 官网与下载：<https://macappbox.github.io/launchbox/>
- 产品介绍：<https://www.macappbox.com/a/launchbox.html>

> LaunchBox 是正版授权软件，提供试用，不是破解软件。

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
