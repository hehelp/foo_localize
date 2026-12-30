[English](README.md) · **中文**

# 动态多语引擎（foo_localize）

采用非破坏性本地化方案，无需修改任何官方原版程序及 DLL 文件。通过加载纯文本的外置 JSON 语言包，即可在运行时动态接管并替换界面文本。内置简体中文；其他语言可以下载他人分享的语言包，或自己编写 JSON 字典。

深度兼容标准 Win32 控件、JScript 脚本面板及现代 WebView2 前端 UI。

英文显示名 **Dynamic Multilingual Engine**。

当前组件版本：`1.8.0`。

本仓库只托管**编译包说明**和开源的语言包 JSON，不公开插件源码。安装包在仓库的 **[Releases](https://github.com/hehelp/foo_localize/releases)** 页。

## 更新

### 1.8.0（2026-12-28）

- 语言包管理改为多列树表（原文、场景、译文），显示词条总数和未翻译数。捕鱼词条移到单独的窗口
- 场景译文：同一原文在菜单、按钮、标签、窗口标题等位置可以用不同译文，也可以限定组件。场景列自动显示原文出现过的位置
- 数字占位符：原文和译文里用 `{d}` 代表整数、`{f}` 代表小数，一条词条就能翻译一类文字，例如 `Back by {d} seconds`。可在右键菜单里把已有词条的数字换成占位符
- 正则词条（高级）：占位符不够用时，可以用正则表达式匹配
- 内置语言包只保留简体中文和英文模板。已经安装的其他语言包不会被删除，但不再随升级补充词条
- 可以新建、重命名、另存语言包，也可以从其他语言包合并词条，不改已有译文
- 「我要贡献翻译」改名为「分享语言包」：可选任意 JSON 文件，填写语言包名称和说明
- 下载窗口默认显示全部语言，选中语言包即可预览和搜索。去掉评分和评语
- 插件自身的界面语言改为 JSON 文件，放在 `foo-lang/ui/`，可以自行增加语言。翻译包移到 `foo-lang/translate/`，旧文件在启动时自动移动
- 捕鱼不再收集播放状态行、控件默认名和纯数值，旧记录可一键清理
- Windows：修复对话框顶部的输入框内容被当成菜单文字翻译的问题
- Windows：修复双击原文或场景时，总是编辑第一行译文的问题

### 1.7.1（2026-10-07）

- 启动后自动检查更新，并匿名上报插件界面语言和当前翻译目标语言
- 修复勾选「启用 Zero Bus 服务」时，若未安装或未启动 Zero Bus，插件会闪退的问题

### 1.7.0（2026-10-01）

- Windows / macOS：`查看 → 动态多语引擎` 增加「下载语言包」和「我要贡献翻译」
- 下载窗口按所选语言列出社区语言包（贡献者、上传时间、词条数、大小、评分），并可查看评语。可下载，或下载后立刻切换
- 同一语言可以有多份语言包。编辑已下载的云端包时，会另存为本地修改版，不覆盖原文件
- 可评价已下载的语言包。换电脑或重装后，可用邮箱验证码找回自己上传的记录
- 下载、上传、评价三个窗口会记住列表列宽。下载窗口可手动刷新服务端列表
- 云端地址：https://foo-lang.klyrics.cn

### 1.6.1（2026-09-27）

- Windows：修复首选项树里其它插件的页面节点（如 foo_zero_bus 的「Zero Bus」）被显示成整条窗口标题（如「偏好页：Zero Bus」）的问题；译文使用全角冒号时也能正确识别
- macOS：「动态多语引擎」偏好页高度按内容自适应，不再撑满整个屏幕
- 简中词典：统一 Zero Bus / JSplitter 首选项窗口标题译文

### 1.6（2026-09-17）

- Windows / macOS：在线翻译进度对话框支持记忆并恢复窗口位置，优化控件间距与尺寸（窗口宽度缩减为 3/4），文案提示更新为「共有 %u 条待翻译词条」
- Windows / macOS：语言包管理右键菜单明确为「在线翻译全部原文...」与「在线翻译全部未翻原文...」
- Windows / macOS：首选项高级规则编辑界面增加自适应布局度量，根据中英文标签长度动态调整控件位置与尺寸，彻底解决「类名/控件 ID/菜单 ID/译文」等标签被截断的问题
- Windows：修复动态翻译开启时，第三方插件（如图片右键插件等）弹出上下文子菜单可能失效/消失的 Win32 菜单句柄与状态处理问题
- Windows：新增 ARM64EC 架构的 CMake 构建支持，扩展多架构编译支持
- 语言包词典同步更新

### 1.5.4（2026-09-15）

- Windows / macOS：通过 Zero Bus 提供 翻译服务，服务名:`plugin.localize`（需安装 [foo_zero_bus](https://github.com/hehelp/foo_zero_bus)）
- Windows：不再翻译桌面歌词 / 浮窗 / 任务栏等歌词叠加窗口，避免把菜单词「Preferences」画进歌词

### 1.5.3（2026-09-13）

- 修复查词的误判bug：「Klyrics」不再误中 「`Klyrics\nProduct version ...`」

### 1.5.2（2026-09-13）

- Windows：COM `Enable`/`Disable` 只控制挂钩换字（可带 hwnd），不再改用户「启用多语引擎」
- Windows：`EnableTranslation`/`DisableTranslation` 只控制 `Translate()` 查词；插件关着也能查词典
- Windows：`IsPluginEnabled()` 只读用户勾选；`Skip()` 不再挡住 `Translate()`



### 1.5.1（2026-09-13）

- Windows：JSplitter / Spider Monkey Panel 可正常创建 `FooLocalize.Engine`（不再因缺少类型信息失败）
- Windows：JS 示例同时支持 JScript Panel 3 与 JSplitter；请用方法调用，例如 `engine.IsEnabled()`、`engine.Translate("Play")`
- Windows：修复 JS 面板声明范围后，其它已本地化对话框（如 JSplitter 配置）单选框文字重影



### 1.5.0（2026-09-13）

- 语言包支持更精确的匹配：可以附件匹配条件，同一原文在不同场景关联不同译文
- Windows：可翻译 WebView2 页面文字（精确匹配，默认关），含 placeholder / title / alt 与按钮 value
- 升级后把内置语言包的新词条合并进已有 `foo-lang` 文件，不覆盖用户改过的译文



### 1.4.1（2026-09-06）

- 语言包管理窗口：右键可分别复制原文、译文到剪贴板
- 简中词典补充约 99 条（列头、Klyrics、可视化、Cover Art Archive 等），并同步到繁/日/俄/西/德/法



### 1.4.0（2026-09-06）

- 在线翻译：可以在语言包管理窗口，使用在线翻译引擎，自动翻译原文
- Windows / macOS：首选项可选在线翻译引擎（Google / 百度）并填写 AppID、密钥
- macOS：语言包管理窗口与 Windows 对齐（预览、合并、改译文、在线翻译）



### 1.3.0（2026-09-05）

- 独立语言包管理窗口：选包预览、合并到目标语言、列表内直接改译文
- Windows：新增「翻译 DUI 主菜单」开关（默认开，须同时开「翻译菜单」）；绘制按顶栏词与 BeginPaint 窗口区分，减少首选项叠字
- Windows：翻译播放列表只作用于主窗口，避免 YouTube「页面中搜寻」等插件对话框重影
- 简中词典补：Playing / Artist/album / Title / track artist / Track no
- 语言包管理、DUI 开关与内容轨范围仅 Windows；macOS 行为与 1.2.2 相同



### 1.2.2（2026-09-04）

- Windows x64：修复 1.2.1 误把几乎所有界面文本当成无效指针，导致运行时字符串和 Default UI 主菜单不翻译



### 1.2.1（2026-09-04）

- Windows：修复其它插件弹出系统文件对话框时崩溃（`SetWindowTextW` 收到 `(LPWSTR)-1` 哨兵）



### 1.2.0（2026-09-04）

- Windows：可开关「启用静态资源动态翻译」，字符串表与对话框模板按词典替换
- Windows：JScript Panel / Spider Monkey Panel 可用 `new ActiveXObject("FooLocalize.Engine")` 翻译自绘文本
- Windows：Default UI 顶栏启动即为译文，窗口不再为此抖动
- 静态资源与 COM 仅 Windows；macOS 行为与 1.1.0 相同



### 1.1.0（2026-09-03）

- 可分别开关：翻译菜单、翻译对话框、翻译播放列表和媒体库
- 播放列表 / 媒体库列头可译；查词去掉零宽空格等格式符，并识别 `%year%` / `%length%`
- Windows：主菜单按译文量宽；对话框不再英文叠中文；SysLink 链接文字可译
- macOS：语言列表挂在 `查看 → 动态多语引擎` 下，与 Windows 一致



### 1.0.0（2026-09-02）

- 首发：Windows 32 / 64 位与 macOS
- 主菜单、右键菜单、首选项、对话框、窗口标题可按语言包替换
- `查看 → 动态多语引擎 → 语言` 热切换；开发者模式把未译词条写入 `harvest.txt`
- 内置简中、繁中、日、俄、西、德、法及英文模板；首次启动写入 `foo-lang`（不覆盖已有文件）



## 截图



### Windows

![组件列表](screenshot/win/install-zh.png)

![查看菜单](screenshot/win/menu-item-zh.png)

![首选项](screenshot/win/setting-zh.png)

![语言包管理](screenshot/win/manage-zh.png)

![下载语言包](screenshot/win/download_packs-zh.png)

![分享语言包](screenshot/win/upload_packs-zh.png)

### macOS

![组件列表](screenshot/macOS/install-zh.png)

![查看菜单](screenshot/macOS/view-item-zh.png)

![首选项](screenshot/macOS/setting-zh.png)

![语言包管理](screenshot/macOS/manage-zh.png)

## 支持的播放器


| 项目  | 要求                                     |
| --- | -------------------------------------- |
| 系统  | Windows 10 / 11；macOS 11+              |
| 播放器 | **foobar2000 2.0 及以上**（32 位与 64 位均可）   |
| 不支持 | foobar2000 1.x；Windows 组件不能装到 Mac，反之亦然 |


32 位与 64 位是两份 DLL，不能混用。


| 播放器                     | 组件文件                     | 安装目录                                                        |
| ----------------------- | ------------------------ | ----------------------------------------------------------- |
| foobar2000 2.x **32 位** | `foo_localize.dll`       | `%APPDATA%\foobar2000-v2\user-components\foo_localize\`     |
| foobar2000 2.x **64 位** | `foo_localize.dll`       | `%APPDATA%\foobar2000-v2\user-components-x64\foo_localize\` |
| foobar2000 **Mac**      | `foo_localize.component` | `~/Library/foobar2000-v2/user-components/`                  |


语言包在用户配置目录，不进官方程序目录：


| 系统      | 语言包目录                               |
| ------- | ----------------------------------- |
| Windows | `%APPDATA%\foobar2000-v2\foo-lang\` |
| macOS   | `~/Library/foobar2000-v2/foo-lang/` |


目录里有两个子目录：

- `translate/`：翻译目标语言包，foobar2000 界面用
- `ui/`：插件自身的界面语言。简体中文内置在组件里，其他语言（如 `en-US.json`）放在这里

1.7.1 及更早版本的语言包直接放在 `foo-lang` 下，升级后首次启动会自动移到 `translate/`。




## 安装

1. 打开 **[Releases](https://github.com/hehelp/foo_localize/releases)**，下载 `foo_localize-1.8.0.fb2k-component`（foobar 官方组件封装：一份 zip，内含 32 位、64 位与 macOS，安装时按架构自选）。
2. 在 foobar：**文件 → 首选项 → 组件 → 安装**，选中该文件。
3. 也可把对应架构的 DLL / `.component` 拷到上表目录后**完全退出再打开** foobar2000。

首次启动会把内置语言包写到 `foo-lang/translate/`。升级后，内置包里新增的词条会补进已有文件，**已有词条不会被改动**，你改过的译文不会丢。

64 位 Windows 常见路径：

```
C:\Users\<用户名>\AppData\Roaming\foobar2000-v2\user-components-x64\foo_localize\foo_localize.dll
C:\Users\<用户名>\AppData\Roaming\foobar2000-v2\foo-lang\translate\
```

foobar 正在运行时无法覆盖 DLL，请先退出再拷。

## 使用

- **总开关**：初次安装后默认关闭。先 `查看 → 动态多语引擎 → 启用多语引擎`，或在首选项里勾选启用。
- **范围**：可分别开关「翻译菜单」「翻译 DUI 主菜单」「翻译对话框」「翻译播放列表和媒体库」。Windows 另有「启用静态资源动态翻译」（受总开关约束，默认开）和「翻译 WebView 页面文字」（默认关）。
- **切语言**：`查看 → 动态多语引擎 → 语言`，或 **文件 → 首选项 → 显示 → 动态多语引擎** 里选「翻译目标语言」。在语言包管理里换包只用于编辑，不会改变目标语言。
- **开发者模式**：同在 `查看 → 动态多语引擎`。
- 开发者模式会把未翻译的界面英文追加到 `foo-lang/harvest.txt`。在「语言包管理」的「捕鱼词条」窗口里可以直接翻译并添加到语言包。
- **语言包管理**：编辑译文、设置场景译文、把数字换成占位符、编辑正则词条、在线翻译，也可以新建、重命名、另存语言包，或从其他语言包合并词条。
- **下载 / 分享语言包**：同在 `查看 → 动态多语引擎`。下载前可以预览全部词条；分享时填写昵称、语言包名称和说明；邮箱可不填，不公开，只用于找回自己的分享记录。

`en-US-template.json` 的译文全是空字符串，选它等于显示英文原文，适合当自制语言包的底板。

换语言后菜单和对话框会立刻重刷；个别自绘控件可能要再打开一次窗口才重画。

## 语言包规范

界面英文是键，译文在 JSON。空值 = 画面显示原文。不要用空字符串表示「隐藏」。


| 规则      | 说明                                                                                           |
| ------- | -------------------------------------------------------------------------------------------- |
| 精确匹配    | 按界面原文查找；大小写可折叠，行首 `•` / 首尾空白与零宽格式符会去掉后再查                                                     |
| `@name` | 语言包名称，显示在语言菜单、语言包管理和分享窗口，不参与替换 |
| 场景译文 | 用 `scenes` 让同一原文在不同位置或组件里使用不同译文 |
| 数字 | `{d}` 代表整数，`{f}` 代表整数或小数，例如 `"Back by {d} seconds": "后退 {d} 秒"`；不含占位符的词条优先 |
| 正则词条 | 高级用法：用 `@regex` 翻译占位符描述不了的文字，其他词条优先 |
| 菜单加速键   | 原文里 `\t` 后面是快捷键，只译前面的可见文字                                                                    |
| 空译文     | 不翻译，保留英文                                                                                     |
| 不译      | 歌名、文件名、播放列表名、路径、网址、`foobar2000`、`foo_*`、`ReFacets`、`UPnP`、`FFmpeg`、字体名、Title Formatting、配置脚本 |
| 首次写入    | `foo-lang/translate/` 里没有该文件时，写出完整的内置包 |
| 升级      | 只补上缺少的词条，不改已有词条；要恢复某份内置包，先备份再删该文件后重启 |
| 补词      | 开发者模式 → 语言包管理 → 捕鱼词条 → 添加到语言包 |


本仓库 `[dict/](dict/)` 与组件内置种子一致，可对照或另存新语言。编写说明：[语言包编写指南](docs/lang-pack.md)。

随附文件：


| 文件                    | 显示名                |
| --------------------- | ------------------ |
| `zh-CN.json`          | 简体中文               |
| `en-US-template.json` | English (template) |


Windows **Columns UI 状态栏**音量格目前画的是 `-3.00 dB`，没有可替换的 `volume` 单词，这条暂时搁置。

## 首选项

**文件 → 首选项 → 显示 → 动态多语引擎**

可开关引擎、翻译范围（含 DUI 主菜单）、打开开发者模式、选择「本插件语言」与「翻译目标语言」，以及在线翻译引擎 / AppID / 密钥。点「语言包管理」可在独立窗口编辑词条。查看菜单分组名跟本插件语言走：中文 **动态多语引擎**，英文 **Dynamic Multilingual Engine**。

## 给其他组件的 API

C++ 组件：头文件和可编译示例在 `[sdk/](sdk/README.md)`。把 `[sdk/foo_localize_api.h](sdk/foo_localize_api.h)` 拷进你的工程，用 `localize_api::tryGet` 查询/切换语言、翻译字符串；实现 `localize_notify` 并 `FB2K_SERVICE_FACTORY` 即可在语言切换时收到广播。完整插件示例：`[sdk/sample/](sdk/sample/README.md)`。

JScript Panel 3（仅 Windows）：把 `[sdk/foo_localize.js](sdk/foo_localize.js)` 贴进面板。用 `new ActiveXObject("FooLocalize.Engine")` 和 `gr.WriteText`（与快乐歌词相同）。未安装本组件时 `try/catch` 回退英文。

若已安装 [Zero Bus](https://github.com/hehelp/foo_zero_bus)，本组件还会注册 `plugin.localize`（Windows / macOS）。见 [Zero Bus](docs/zero-bus.md)。

说明见 [组件 API](docs/api.md)。English: [docs/api.en.md](docs/api.en.md)。