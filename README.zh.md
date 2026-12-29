# Lambda23 Aqua

[English](README.md) | 简体中文 | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Español](README.es.md)

我有点怀念老 Mac OS X 的样子——Tiger 时代的 Aqua 界面，细条纹加水晶按钮——所以把它在 Obsidian 里重做了一遍。纯 CSS，什么都不打包：没有素材、没有字体、没有图片，全靠渐变和阴影，像 2005 年那样。

![Aqua 明亮模式](screenshots/main.png)

这不是 Tahoe 或 Liquid Glass，也不是 Apple Notes 的黄——这是 2005 年的 Tiger，水晶时代。

做的时候我一直想着一件事：主题应该原生、优雅、基本无感，不挡路。你写东西的时候如果注意到主题的存在，那它多半做错了。所以外壳是明明白白的 Aqua，但笔记本身保持安静——灰桌子上一张白纸、Lucida 风格的字体，没有什么跟你的文字抢注意力。

## 有什么

- **细条纹窗口外壳**：标题栏、工具栏、标签井、ribbon、状态栏、弹窗、命令面板
- **水晶按钮**：光泽胶囊，主操作是蓝色发光的默认按钮；开关和滑杆是果冻质感
- **红黄绿交通灯**：Mac 顺序、悬停出符号，Obsidian 自己画边框的地方都有；macOS 原生边框下就是系统真按钮
- **蓝色果冻滚动条**：细条纹轨道，带箭头按钮
- **Finder 源列表边栏**：蓝灰底、光泽蓝选中条、文件树里的 Aqua 文件夹图标，标签面板是干净的层级列表，嵌套标签缩进加引导线，计数安静地靠右对齐
- **胶囊搜索框**和凹陷输入井，老 Aqua 字段的样子
- **Graphite 外观**：就是当年系统偏好设置里 Blue / Graphite 那个选择，选中态、滚动条、标签全部跟着变灰，不只是换个强调色
- **深色模式**：经典 Aqua 没有深色，这是我做的诠释——石墨窗口，水晶控件保持可读，尽量像 Apple 当年会做的那个。我把页面、侧栏、边框的层级拉得比较开，保证好读；代码块是冷色凹井、引用是暖色纸面，一眼能分开；宽表格能横滚时，边缘会有阴影提示

不只是编辑器，每个表面都做了：标题、链接、标签、任务、callout 全类型、引用、Finder 列表式斑马表格、代码块与语法配色、安静凹井里的 Properties、Canvas、Bases、关系图、设置、菜单、通知，还有移动端——触控尺寸的水晶控件和源列表抽屉。

![Aqua 深色模式](screenshots/aqua-desktop-dark-reading.png)

![Graphite，另一个外观](screenshots/aqua-desktop-graphite-light.png)

![移动端，同样的水晶](screenshots/aqua-mobile-light.png)

## 选项

装 [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) 插件可以调：

- **外观**：Blue（默认）或 Graphite。Obsidian 自带的强调色设置在这里不生效，和当年的系统偏好设置一样，只有这两个选择
- **文档页面**：Sheet（默认，灰桌白纸，像 Tiger 的预览）或 Flat（铺满）
- **细条纹强度**：正常（默认）、淡、关
- **字体**：Lucida Grande 风格（默认）或系统默认。Lucida Grande 随 macOS 提供，Windows/Android 上自动回退系统字体，和截图会略有不同
- **界面字号**：11–16px（默认 13）

不装 Style Settings 也完整可用，默认值就是成品。

## 安装

社区目录已上架：**设置 → 外观 → 主题 → 管理**，搜 **Lambda23 Aqua** 安装启用。条目页：https://community.obsidian.md/themes/lambda23-aqua

也可以手动：把 `manifest.json` 和 `theme.css` 放进
`<你的库>/.obsidian/themes/Lambda23 Aqua/`，再到**设置 → 外观 → 主题**里选 **Lambda23 Aqua**。

需要 Obsidian 1.9.0 或更高。桌面和移动端都可用。

## 已知限制

- 编辑态引用右缘是直角、阅读态是圆角。Obsidian 编辑器逐行 DOM 没有首末行标记，逐行圆角更难看，所以保持现状。
- 水晶默认按钮上的白字达不到 WCAG AA 对比度，这是忠于原作；其他地方我都保证了可读。
- 交通灯只出现在 Obsidian 自己画窗口边框的地方；macOS 原生边框下是系统真按钮。

## 许可与声明

GPL-3.0。Copyright (C) 2026 lambda23kimi。

Lambda23 Aqua 是独立的致敬主题，灵感来自经典 Mac OS X Aqua 界面，不含任何 Apple 素材、字体或资源，所有效果都是 CSS 画的。与 Apple Inc. 无隶属或背书关系。Mac OS X 与 Aqua 是 Apple Inc. 的商标。
