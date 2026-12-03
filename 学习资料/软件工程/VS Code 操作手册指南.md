# VS Code 操作手册指南

> 面向日常开发的系统操作指南。基于 Windows + macOS 双平台，快捷键以 **Windows / Linux** 为主，括号内标注 **macOS**（如 `Ctrl+P` / `Cmd+P`）。
> VS Code 版本迭代较快，个别快捷键或菜单位置可能随版本变化，一切以实际界面和「键盘快捷方式」（`Ctrl+K Ctrl+S`）为准。
> 标注 💡 的是提升效率的技巧，标注 ⚠️ 的是易踩坑或需谨慎的操作。

---

## 目录

- [0. 阅读说明](#ch0)
- [1. VS Code 是什么](#ch1)
- [2. 安装与初次配置](#ch2)
- [3. 界面全景](#ch3)
- [4. 命令面板：一切操作的入口](#ch4)
- [5. 文件、文件夹与工作区](#ch5)
- [6. 代码编辑核心技巧](#ch6)
- [7. 多光标与列（框）选择](#ch7)
- [8. IntelliSense 与代码导航](#ch8)
- [9. 搜索与替换](#ch9)
- [10. 格式化、注释与代码折叠](#ch10)
- [11. Emmet 与代码片段（Snippets）](#ch11)
- [12. 集成终端](#ch12)
- [13. 扩展（Extensions）](#ch13)
- [14. Git 版本控制](#ch14)
- [15. 调试（Debugging）](#ch15)
- [16. 任务（Tasks）](#ch16)
- [17. 设置与个性化（settings.json）](#ch17)
- [18. 键盘快捷方式与键位定制](#ch18)
- [19. 分屏、多编辑器与窗口管理](#ch19)
- [20. 远程开发](#ch20)
- [21. 效率工作流与最佳实践](#ch21)
- [22. 常用快捷键速查表](#ch22)
- [23. 故障排查与资源](#ch23)

---

<a id="ch0"></a>
## 0. 阅读说明

本手册的几条约定：

| 约定 | 含义 |
| --- | --- |
| `Ctrl+P` | Windows / Linux 快捷键 |
| `Cmd+P` | macOS 快捷键（Command 键，⌘） |
| `Alt` / `Option` | Windows 的 Alt 对应 macOS 的 Option（⌥） |
| 💡 | 提升效率的技巧或隐藏功能 |
| ⚠️ | 易踩坑、破坏性或需谨慎的操作 |
| `反引号` | 界面元素、命令、文件名、配置键 |

**三个最重要的入口，先记住它们，后面会反复用到：**

1. **命令面板** `Ctrl+Shift+P` —— 几乎任何功能都能在这里搜到并执行。
2. **快速打开文件** `Ctrl+P` —— 按文件名跳转，支持模糊匹配。
3. **键盘快捷方式** `Ctrl+K Ctrl+S` —— 查询和修改所有快捷键。

> 核心理念：**手尽量不离键盘**。VS Code 的设计哲学是「命令驱动」，绝大多数操作都有快捷键或命令面板入口。

---

<a id="ch1"></a>
## 1. VS Code 是什么

Visual Studio Code（简称 VS Code）是微软推出的一款**免费、开源、跨平台**的轻量级代码编辑器。它介于「记事本」和「重型 IDE」之间：启动快、占用低，又通过扩展生态获得了接近 IDE 的能力。

**核心特点：**

- **跨平台**：Windows / macOS / Linux 全支持。
- **语言无关**：内置支持 JavaScript、TypeScript、Python、Java、C/C++、Go、Rust、PHP 等，通过扩展可支持更多。
- **扩展生态**：Microsoft Marketplace 上有数万款扩展（语言支持、主题、工具集成等）。
- **内置 Git、调试器、终端、任务系统**：开箱即用，不必切换工具。
- **远程开发**：可直连 SSH 服务器、容器、WSL 进行开发。

**配套的"家族成员"（不要混淆）：**

| 名称 | 说明 |
| --- | --- |
| VS Code | 本文主角，桌面代码编辑器 |
| Visual Studio | 微软的重量级 IDE，功能更全但更重，主要用于 .NET / C++ 大型项目 |
| VS Code Insiders | 每日构建版，尝鲜新功能，与正式版可共存 |
| Code - OSS | VS Code 的开源内核（去掉微软专有组件），VSCodium 等发行版基于此 |

---

<a id="ch2"></a>
## 2. 安装与初次配置

### 2.1 安装

- **Windows**：推荐下载 User Setup（用户版，无需管理员权限）或 System Setup。安装向导中建议勾选：
  - ✅ 将"通过 Code 打开"添加到文件/文件夹右键菜单
  - ✅ 将 Code 添加到 PATH（方便命令行用 `code .` 打开目录）
  - ✅ 注册为受支持文件类型的默认编辑器（按需）
- **macOS**：下载 `.dmg`，拖入 Applications；或在终端用 Homebrew：`brew install --cask visual-studio-code`
- **Linux**：推荐用官方 `.deb` / `.rpm` 包，或 Snap：`sudo snap install code --classic`

### 2.2 命令行启动

安装并加入 PATH 后，可在终端使用：

```bash
code .              # 用 VS Code 打开当前目录
code <文件名>        # 打开某个文件
code <文件夹路径>    # 打开某个文件夹
code -n             # 新窗口打开
code --list-extensions   # 列出已安装扩展
```

### 2.3 初次配置向导

首次启动会引导你：

1. **选择配色主题**（Color Theme）：`Ctrl+K Ctrl+T` 可随时更换。
2. **选择文件图标主题**：需先安装图标扩展（如 Material Icon Theme）。
3. **设置中文界面**（可选）：安装扩展 **Chinese (Simplified) Language Pack**，弹出的提示里点 "Yes" 重启即可；或命令面板执行 `Configure Display Language`。
4. **登录 / 同步设置**（可选）：用 GitHub / Microsoft 账号登录，开启 **Settings Sync**，可在多设备间同步设置、扩展、快捷键、代码片段。命令面板执行 `Settings Sync: Turn On`。

### 2.4 更新

默认自动更新。也可手动：命令面板 → `Update: Check for Updates`。

---

<a id="ch3"></a>
## 3. 界面全景

熟悉各个区域的名字，后面讲操作时才能对上号。

```
┌─────────────────────────────────────────────────────────┐
│  标题栏 / 菜单栏 (Title Bar)                              │
├──────┬──────────────────┬────────────────────────────────┤
│ 活   │   侧边栏           │        编辑器区域 (Editor)       │
│ 动   │  (Side Bar)       │  ┌──────────────────────────┐  │
│ 栏   │  资源管理器/搜索/   │  │ 标签页 (Tabs)             │  │
│(Activity│ Git/调试/扩展    │  │ 面包屑 (Breadcrumbs)       │  │
│ Bar) │                  │  │                          │  │
│      │                  │  │  代码编辑区                │  │
│      │                  │  │                          │  │
│      │                  │  │  小地图 (Minimap) 右侧      │  │
│      │                  │  └──────────────────────────┘  │
├──────┴──────────────────┴────────────────────────────────┤
│  面板 (Panel)：终端 / 问题 / 输出 / 调试控制台              │
├─────────────────────────────────────────────────────────┤
│  状态栏 (Status Bar)：分支、错误数、行列号、编码、语言等       │
└─────────────────────────────────────────────────────────┘
```

| 区域 | 作用 | 显示/隐藏快捷键 |
| --- | --- | --- |
| 活动栏 Activity Bar | 最左侧图标栏，切换侧边栏视图 | 右键可自定义显示项 |
| 侧边栏 Side Bar | 资源管理器、搜索、源代码管理、运行调试、扩展 | `Ctrl+B` |
| 编辑器 Editor | 主要写代码区域，支持多标签、分屏 | — |
| 面板 Panel | 底部：终端、问题、输出、调试控制台 | `Ctrl+J` |
| 状态栏 Status Bar | 底部信息条，显示分支、错误/警告、光标位置、编码、换行符、语言模式 | — |

**活动栏五个默认视图：**

| 视图 | 快捷键 | 说明 |
| --- | --- | --- |
| 资源管理器 Explorer | `Ctrl+Shift+E` | 文件树、大纲、时间线 |
| 搜索 Search | `Ctrl+Shift+F` | 全局搜索替换 |
| 源代码管理 Source Control | `Ctrl+Shift+G` | Git 面板 |
| 运行和调试 Run and Debug | `Ctrl+Shift+D` | 调试面板 |
| 扩展 Extensions | `Ctrl+Shift+X` | 扩展市场 |

💡 **面板切换**：`Ctrl+J` 显示/隐藏底部面板；`Ctrl+`` ` 直接聚焦到集成终端。

💡 **Zen Mode（禅模式）**：`Ctrl+K Z`，隐藏一切干扰，只留代码。连按两次 `Esc` 退出。

---

<a id="ch4"></a>
## 4. 命令面板：一切操作的入口

命令面板是 VS Code 的"万能搜索框"，**忘记任何快捷键时，都用这里找**。

| 操作 | 快捷键 |
| --- | --- |
| 打开命令面板 | `Ctrl+Shift+P` / `Cmd+Shift+P` |
| 快速打开文件 | `Ctrl+P` / `Cmd+P` |
| 转到文件中的符号 | `Ctrl+Shift+O` / `Cmd+Shift+O` |

**用法：**

- `Ctrl+Shift+P` → 输入命令名（支持中英文、模糊匹配）→ `Enter` 执行。
- `Ctrl+P` → 输入文件名快速打开； ещё更强大：
  - 输入 `文件名:行号` 直接跳到指定行，如 `main.py:42`
  - 输入 `@符号名` 跳到文件中的符号（`Ctrl+P` 后输入 `@`）
  - 输入 `>命令` 等价于打开命令面板
- `Ctrl+Shift+P` 中输入 `>` 开头即命令模式；`Ctrl+P` 直接是文件模式。

💡 **最近使用的命令**：打开命令面板时会显示最近用过的命令，重复操作很方便。

💡 **`Ctrl+Shift+O` 里输入 `:`** 可以按符号类型分组显示（类、方法、变量等）。

---

<a id="ch5"></a>
## 5. 文件、文件夹与工作区

### 5.1 基本操作

| 操作 | 快捷键 |
| --- | --- |
| 新建文件 | `Ctrl+N` |
| 打开文件 | `Ctrl+O` |
| 打开文件夹 | `Ctrl+K Ctrl+O` |
| 保存 | `Ctrl+S` |
| 另存为 | `Ctrl+Shift+S` |
| 全部保存 | `Ctrl+K S` |
| 关闭当前文件 | `Ctrl+W` |
| 关闭所有文件 | `Ctrl+K Ctrl+W` |
| 关闭已保存的编辑器 | `Ctrl+K U` |

### 5.2 工作区（Workspace）

**文件夹 vs 工作区：**

- 直接用 `code .` 打开一个文件夹，VS Code 把它当作一个「单文件夹工作区」。
- **多根工作区（Multi-root Workspace）**：把多个不相关的文件夹放进同一个窗口，适合前后端分离、monorepo 等场景。

**创建多根工作区：**

1. 命令面板 → `Workspaces: Add Folder to Workspace...`，依次添加文件夹。
2. 命令面板 → `Workspaces: Save Workspace As...`，保存为 `.code-workspace` 文件。
3. 以后双击该文件或用 `code 名称.code-workspace` 打开即可。

`.code-workspace` 是 JSON 格式，可为每个文件夹单独配置：

```json
{
  "folders": [
    { "name": "后端", "path": "server" },
    { "name": "前端", "path": "web" }
  ],
  "settings": {
    "editor.fontSize": 14
  }
}
```

### 5.3 资源管理器技巧

- **文件树导航**：`Ctrl+Shift+E` 聚焦资源管理器，然后用方向键浏览，`Enter` 打开。
- **在资源管理器中定位当前文件**：`Ctrl+Shift+E` 或命令面板 `File: Reveal in Explorer`（状态栏也可点）。
- **文件树里快速新建文件/文件夹**：选中目录后按 `N` 类新建？实际上右键菜单更可靠；macOS 可用拖动。
- 💡 **面包屑导航 Breadcrumbs**：编辑器顶部的路径导航，点击可快速在文件/符号间跳转。`Ctrl+Shift+;` 切换显示，配置 `breadcrumbs.enabled`。
- 💡 **大纲视图 Outline**：在资源管理器底部展开，显示当前文件的符号结构（函数、类等），`Ctrl+Shift+O` 与之对应。

---

<a id="ch6"></a>
## 6. 代码编辑核心技巧

### 6.1 光标移动

| 操作 | Windows | macOS |
| --- | --- | --- |
| 行首 / 行尾 | `Home` / `End` | `Cmd+←` / `Cmd+→` |
| 按单词移动 | `Ctrl+←` / `Ctrl+→` | `Option+←` / `Option+→` |
| 文件开头 / 结尾 | `Ctrl+Home` / `Ctrl+End` | `Cmd+↑` / `Cmd+↓` |
| 向上 / 下移动一行 | `↑` / `↓` | `↑` / `↓` |
| 滚动到光标可见 | `Ctrl+L`（选中行）另见下 | — |

### 6.2 行操作（超高频）

| 操作 | Windows | macOS |
| --- | --- | --- |
| 复制当前行（不选中） | `Shift+Alt+↑/↓` | `Shift+Option+↑/↓` |
| 移动当前行上下 | `Alt+↑/↓` | `Option+↑/↓` |
| 删除当前行 | `Ctrl+Shift+K` | `Cmd+Shift+K` |
| 在下方插入一行 | `Ctrl+Enter` | `Cmd+Enter` |
| 在上方插入一行 | `Ctrl+Shift+Enter` | `Cmd+Shift+Enter` |
| 选中当前行 | `Ctrl+L` | `Cmd+L` |
| 合并下一行到当前行 | `Ctrl+J` | `Cmd+J`（注意与面板切换冲突时以编辑区为准） |

### 6.3 撤销与重做

- 撤销：`Ctrl+Z` / `Cmd+Z`
- 重做：`Ctrl+Y` 或 `Ctrl+Shift+Z` / `Cmd+Shift+Z`
- 💡 **光标位置也能撤销**：`Ctrl+Z` 连续按可回到之前的编辑位置（配合 `editor.undoGrouping`）。

### 6.4 缩进与空白

| 操作 | 快捷键 |
| --- | --- |
| 增加 / 减少缩进 | `Tab` / `Shift+Tab`（选中多行时成块缩进） |
| 缩进（另一种） | `Ctrl+]` / `Ctrl+[` |
| 删除行尾空白 | 命令面板 `Trim Trailing Whitespace` |
| 转换缩进为空格/制表符 | 状态栏右下角点击「空格: 4」→ `Convert Indentation to Spaces/Tabs` |
| 切换换行符 CRLF / LF | 状态栏点击 `CRLF` / `LF` |

💡 **保存时自动格式化/清理**：在 settings.json 里配置（见 §17 示例）：`"files.trimTrailingWhitespace": true`、`"files.insertFinalNewline": true`。

---

<a id="ch7"></a>
## 7. 多光标与列（框）选择

这是 VS Code 最强大的效率特性之一，务必掌握。

### 7.1 多光标

| 操作 | Windows | macOS |
| --- | --- | --- |
| 添加光标（任意位置点击） | `Alt+Click` | `Option+Click` |
| 在上方/下方添加一行光标 | `Ctrl+Alt+↑/↓` | `Cmd+Option+↑/↓` |
| 选中所有相同的匹配项 | `Ctrl+Shift+L` | `Cmd+Shift+L` |
| 把当前选中加入下一个匹配项 | `Ctrl+D` | `Cmd+D` |
| 跳过当前匹配项，选下一个 | `Ctrl+K Ctrl+D` | `Cmd+K Cmd+D` |
| 退出多光标 | `Esc` | `Esc` |

**典型场景：批量重命名变量**

1. 双击选中变量名。
2. 按 `Ctrl+D` 逐个把后续同名变量加入多光标（或 `Ctrl+Shift+L` 一次性全选）。
3. 直接输入新名字，所有光标同时修改。

### 7.2 列（框）选择

- **鼠标拖拽**：`Shift+Alt+拖拽`（Win）/ `Shift+Option+拖拽`（Mac），拉出一个矩形选区。
- **键盘**：`Ctrl+Shift+Alt+↑/↓`（Win）/ `Cmd+Shift+Option+↑/↓`（Mac）。
- 💡 选中矩形后可直接输入、删除，实现多行对齐插入。

---

<a id="ch8"></a>
## 8. IntelliSense 与代码导航

### 8.1 IntelliSense 智能提示

| 操作 | 快捷键 |
| --- | --- |
| 手动触发建议 | `Ctrl+Space` |
| 参数提示 | `Ctrl+Shift+Space` |
| 查看快速信息（悬停） | `Ctrl+K Ctrl+I` |
| 显示下一个建议 / 上一个 | `↓` / `↑` |
| 确认选中建议 | `Tab` 或 `Enter` |
| 关闭建议 | `Esc` |

💡 输入时会自动弹出建议，用 `Tab` 补全。语言服务（如 Pylance、TypeScript）会提供类型、签名、文档等丰富信息。

### 8.2 代码导航

| 操作 | 快捷键 |
| --- | --- |
| 转到定义 | `F12` |
| 预览定义（小窗口，不跳转） | `Alt+F12` |
| 查看引用 | `Shift+F12` |
| 查看实现 | `Ctrl+F12` |
| 后退 / 前进（导航历史） | `Alt+←` / `Alt+→` |
| 跳到指定行 | `Ctrl+G` |
| 跳到文件中的符号 | `Ctrl+Shift+O` |
| 在文件中查找引用/定义（右键菜单更全） | 右键 → `Go to...` |

💡 ** peek（窥视）**：`Alt+F12` 在编辑器内弹出定义预览，看完 `Esc` 关闭，不打断思路。

💡 **调用层次结构 Call Hierarchy**：命令面板 `Calls to / from Symbol`，查看函数调用链。

### 8.3 重构与快速修复

| 操作 | 快捷键 |
| --- | --- |
| 快速修复 / 代码操作（灯泡💡） | `Ctrl+.` |
| 重构 | `Ctrl+Shift+R` |
| 重命名符号（F2） | `F2` |
| 格式化文档 | `Shift+Alt+F` |

> ⚠️ `F2` 重命名是"语义级"重命名（语言服务支持时），比手动替换安全；但如果语言服务未正确加载，可能只改当前文件，改完务必检查。

---

<a id="ch9"></a>
## 9. 搜索与替换

### 9.1 文件内查找替换

| 操作 | 快捷键 |
| --- | --- |
| 查找 | `Ctrl+F` |
| 查找下一个 / 上一个 | `Enter` / `Shift+Enter` |
| 替换 | `Ctrl+H` |
| 替换并查找下一个 | `Ctrl+Shift+1`（在替换框中） |

查找框中的开关：
- `Aa` 区分大小写
- `ab` 全字匹配
- `.*` 使用正则表达式
- 💡 选中一段文本后按 `Ctrl+F`，会自动把它作为搜索词。

### 9.2 全局搜索（跨文件）

| 操作 | 快捷键 |
| --- | --- |
| 全局搜索 | `Ctrl+Shift+F` |
| 在资源管理器选中文件中搜索 | 资源管理器右键 → `Find in Selected Files` |

**高效用法：**

- **包含/排除文件**：用 `files to include`（如 `*.py`）和 `files to exclude`（如 `node_modules, dist`）缩小范围。
- **正则搜索**：启用 `.*`，如 `\bTODO\b`。
- **搜索结果可批量替换**：展开替换框，点 `Replace All`（⚠️ 谨慎，先审阅结果）。
- 💡 `files.exclude` 和 `search.exclude` 设置可永久排除某些目录（见 §17）。

---

<a id="ch10"></a>
## 10. 格式化、注释与代码折叠

### 10.1 格式化

| 操作 | Windows | macOS |
| --- | --- | --- |
| 格式化整个文档 | `Shift+Alt+F` | `Shift+Option+F` |
| 格式化选中内容 | `Ctrl+K Ctrl+F` | `Cmd+K Cmd+F` |

- 首次格式化会让你选择默认格式化程序（如 Prettier、内置格式化器）。
- 💡 **保存时自动格式化**：设置 `"editor.formatOnSave": true`（见 §17）。
- 调整单个文件的格式化器：右键 → `Format Document With...`。

### 10.2 注释

| 操作 | Windows | macOS |
| --- | --- | --- |
| 切换行注释 | `Ctrl+/` | `Cmd+/` |
| 切换块注释 | `Shift+Alt+A` | `Shift+Option+A` |

### 10.3 代码折叠

| 操作 | 快捷键 |
| --- | --- |
| 折叠 / 展开当前区域 | `Ctrl+Shift+[` / `Ctrl+Shift+]`（Win）；`Cmd+Option+[` / `Cmd+Option+]`（Mac） |
| 折叠所有 | `Ctrl+K Ctrl+0` |
| 展开所有 | `Ctrl+K Ctrl+J` |
| 折叠到第 N 级 | `Ctrl+K Ctrl+2` … `Ctrl+K Ctrl+6` |
| 折叠所有块注释 | `Ctrl+K Ctrl+/` |

> 💡 二级快捷键（如 `Ctrl+K Ctrl+0`）的按法：先按下 `Ctrl+K` 松开，再按 `Ctrl+0`。

---

<a id="ch11"></a>
## 11. Emmet 与代码片段（Snippets）

### 11.1 Emmet（前端必备）

Emmet 通过缩写快速生成 HTML/CSS，默认内置，输入缩写后按 `Tab` 展开。

```html
<!-- 输入 div.container>ul>li*3 然后 Tab -->
<div class="container">
  <ul>
    <li></li>
    <li></li>
    <li></li>
  </ul>
</div>
```

```html
<!-- 输入 ! 然后 Tab，生成完整 HTML5 骨架 -->
```

CSS 缩写同理，如 `m10` → `margin: 10px;`，`bgc` → `background-color: #000;`。

### 11.2 用户代码片段 Snippets

把常用代码模板保存为片段，输入前缀即可补全。

**创建步骤：**

1. 命令面板 → `Preferences: Configure User Snippets`。
2. 选择语言（如 `python.json`）或新建全局片段文件。
3. 按 JSON 格式编写，例如：

```json
{
  "Print debug": {
    "prefix": "pdbg",
    "body": [
      "print('DEBUG: ${1:message} =', ${1:message})",
      "$0"
    ],
    "description": "打印调试信息"
  },
  "For loop": {
    "prefix": "fori",
    "body": [
      "for ${1:i} in range(${2:10}):",
      "    $0"
    ]
  }
}
```

4. 在代码里输入 `pdbg` → `Tab` 展开。

**片段语法要点：**

- `${1:xxx}` / `${2:yyy}`：制表位（Tab 停靠点），按 `Tab` 依次跳转，`:` 后是默认文本。
- `$0`：最终光标位置。
- `${1:message}` 出现多次会联动修改。
- `$TM_FILENAME`、`$CURRENT_YEAR` 等是内置变量。

💡 用扩展 **snippet converter** 可把常用代码快速转成 snippet 格式。

---

<a id="ch12"></a>
## 12. 集成终端

### 12.1 打开与切换

| 操作 | 快捷键 |
| --- | --- |
| 打开/聚焦终端（新建） | `Ctrl+`` ` / `Cmd+`` ` |
| 新建终端 | `Ctrl+Shift+`` ` |
| 切换终端面板显示 | `Ctrl+J` |
| 终端中复制 / 粘贴 | `Ctrl+Shift+C` / `Ctrl+Shift+V` |
| 终止当前终端 | 垃圾桶图标或命令面板 `Terminal: Kill the Active Terminal Instance` |
| 向上/下滚动 | `Ctrl+↑` / `Ctrl+↓` |

💡 终端默认打开的是系统默认 shell（PowerShell / bash / zsh），可在设置里指定 `terminal.integrated.defaultProfile.windows` 等。

### 12.2 实用技巧

- **多个终端**：`+` 新建，右侧下拉列表切换，可重命名（右键 → Rename）。
- **分屏终端**：面板右上角拆分图标，或命令面板 `Terminal: Split Terminal`。
- **终端里点文件名/路径可跳转**（按住 `Ctrl` 点击）。
- **在终端中打开当前文件夹**：终端默认工作目录就是工作区根目录。
- **Send to Terminal**：选中代码后右键 → `Run Selection/Line in Terminal`（如 Python 交互式调试常用）。

---

<a id="ch13"></a>
## 13. 扩展（Extensions）

扩展是 VS Code 的灵魂。管理入口：`Ctrl+Shift+X`。

### 13.1 管理扩展

| 操作 | 方式 |
| --- | --- |
| 打开扩展市场 | `Ctrl+Shift+X` |
| 安装扩展 | 搜索 → 点 Install |
| 卸载 / 禁用 | 已安装列表 → 齿轮图标 → Uninstall / Disable |
| 更新全部 | 扩展视图 `...` → `Update All Extensions` |
| 命令行安装 | `code --install-extension 发布者.扩展名` |

⚠️ 只从 **Microsoft Marketplace**（官方）安装扩展，注意核对发布者，避免恶意扩展。企业环境可用 `.vsix` 离线安装：`code --install-extension xxx.vsix`。

### 13.2 推荐扩展清单

**通用效率：**

| 扩展 | 作用 |
| --- | --- |
| Chinese (Simplified) Language Pack | 简体中文界面 |
| EditorConfig for VS Code | 统一团队缩进/换行风格 |
| Prettier - Code formatter | 通用代码格式化 |
| GitLens — Git supercharged | 增强 Git：行内 blame、历史、对比 |
| Todo Tree | 集中显示 TODO / FIXME 注释 |
| Bracket Pair Colorizer 2（新版内置） | 括号配对着色（VS Code 1.61+ 已内置同类功能） |
| Path Intellisense | 路径自动补全 |
| Material Icon Theme / Seti UI | 文件图标主题 |

**语言/框架（按需）：**

| 语言 | 扩展 |
| --- | --- |
| Python | Python、Pylance、Jupyter |
| JavaScript/TS | 内置支持 + ESLint、ES7+ React/Redux/React-Native snippets |
| Java | Extension Pack for Java |
| C/C++ | C/C++ (Microsoft)、CMake Tools |
| Go | Go |
| Rust | rust-analyzer |
| Docker | Docker |
| Markdown | Markdown All in One、Markdown Preview Enhanced |

**远程/协作：**

| 扩展 | 作用 |
| --- | --- |
| Remote - SSH | 连接远程服务器 |
| Dev Containers | 在容器中开发 |
| WSL | Windows 子系统 Linux 开发 |
| Live Share | 多人实时协作编辑/调试 |

💡 扩展装多了会拖慢启动。定期用扩展视图的 `@disabled`、`@outdated`、`@builtin` 筛选清理；不用就禁用而非卸载（保留配置）。

---

<a id="ch14"></a>
## 14. Git 版本控制

VS Code 内置 Git，日常提交不必离开编辑器。

### 14.1 初始化与克隆

- 命令面板 → `Git: Clone`，输入仓库地址，选择本地目录。
- 已有文件夹：`初始化存储库` 按钮或命令面板 `Git: Initialize Repository`。

### 14.2 源代码管理面板（`Ctrl+Shift+G`）

面板分区：

- **更改（Changes）**：已修改但未暂存的文件。悬停文件可点 `+` 暂存（等同 `git add`），`-` 放弃更改。
- **暂存的更改（Staged Changes）**：已暂存，等待提交。
- 顶部输入框写提交信息，`✓` 提交（等同 `git commit`）。

**每行旁的小标记：**

- `U` 未跟踪，`M` 修改，`D` 删除，`A` 新增，`R` 重命名。
- 点击文件打开 diff 视图（左旧右新），可在 diff 中直接暂存某个改动块。

### 14.3 常用 Git 命令（命令面板）

| 命令 | 作用 |
| --- | --- |
| `Git: Commit` / `Git: Commit (Amend)` | 提交 / 修正上次提交 |
| `Git: Pull` / `Git: Push` | 拉取 / 推送 |
| `Git: Fetch` | 获取远端更新 |
| `Git: Create Branch` / `Git: Checkout to...` | 建分支 / 切换分支 |
| `Git: Merge Branch...` | 合并分支 |
| `Git: Stash` / `Git: Stash Pop` | 储藏 / 恢复储藏 |
| `Git: View History (GitLens)` | 查看历史（需 GitLens） |
| `Git: Undo Last Commit` | 撤销上次提交 |

💡 **状态栏左下角**显示当前分支名，点击可切换分支；同步箭头显示本地与远端的 ahead/behind 数量。

### 14.4 解决合并冲突

冲突文件在编辑器中以 `<<<<<<<` / `=======` / `>>>>>>>` 标记，并提供内联操作按钮：

- `Accept Current Change`（保留我的）
- `Accept Incoming Change`（保留对方的）
- `Accept Both Changes`（都保留）
- `Compare Changes`（对比）

解决后在源代码管理面板暂存并提交。

> ⚠️ 更复杂的 Git 操作（rebase、交互式暂存、回滚已推送历史）建议在终端用 Git 命令完成，详见工作区的《Git 命令手册.md》。

---

<a id="ch15"></a>
## 15. 调试（Debugging）

### 15.1 快速开始

1. 打开要调试的文件。
2. 按 `F5` 或点击运行调试视图（侧边栏虫子图标）→ `Run and Debug`。
3. 首次会让你选择调试器（Python、Node.js、C++ 等）。
4. VS Code 通常在项目根生成 `.vscode/launch.json`。

### 15.2 调试控制

| 操作 | 快捷键 |
| --- | --- |
| 开始 / 继续 | `F5` |
| 切换断点 | `F9` |
| 单步跳过（Step Over） | `F10` |
| 单步进入（Step Into） | `F11` |
| 单步跳出（Step Out） | `Shift+F11` |
| 重启 | `Ctrl+Shift+F5` |
| 停止 | `Shift+F5` |

### 15.3 断点

- **行断点**：行号左侧红点，或 `F9`。
- **条件断点**：右键断点 → `Edit Breakpoint`，设置条件表达式或命中次数。
- **函数断点 / 异常断点**：在调试视图的 BREAKPOINTS 区添加。
- 💡 调试时可悬停变量查看值，或在调试控制台输入表达式求值。

### 15.4 launch.json 示例（Python）

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: 当前文件",
      "type": "debugpy",
      "request": "launch",
      "program": "${file}",
      "console": "integratedTerminal",
      "cwd": "${workspaceFolder}",
      "args": []
    }
  ]
}
```

**常用变量：**

| 变量 | 含义 |
| --- | --- |
| `${workspaceFolder}` | 当前工作区根目录 |
| `${file}` | 当前打开的文件 |
| `${fileDirname}` | 当前文件所在目录 |
| `${env:NAME}` | 环境变量 NAME |

💡 Node.js 调试通常无需 launch.json，直接打个断点按 `F5` 即可（自动检测）。

---

<a id="ch16"></a>
## 16. 任务（Tasks）

任务用于把命令行脚本（构建、编译、测试）集成进 VS Code。

### 16.1 运行任务

- 命令面板 → `Tasks: Run Task`
- 运行构建任务：`Ctrl+Shift+B`（对应 `tasks.json` 中 `group: {kind: "build", isDefault: true}` 的任务）

### 16.2 tasks.json 示例

放在 `.vscode/tasks.json`：

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "运行单元测试",
      "type": "shell",
      "command": "python -m pytest tests/",
      "group": { "kind": "test", "isDefault": true },
      "problemMatcher": [],
      "presentation": { "reveal": "always" }
    },
    {
      "label": "构建",
      "type": "shell",
      "command": "npm run build",
      "group": { "kind": "build", isDefault: true }
    }
  ]
}
```

💡 把 `problemMatcher` 配好（如 `$gcc`、`$tsc`），任务输出中的错误/警告会显示在「问题面板」，点击可跳转到对应代码行。

---

<a id="ch17"></a>
## 17. 设置与个性化（settings.json）

### 17.1 两种设置方式

- **设置 UI**：`Ctrl+,` 打开图形界面，搜索关键字勾选。
- **settings.json**：命令面板 → `Preferences: Open User Settings (JSON)`，直接编辑 JSON，更强大。

**设置的三个层级（优先级从高到低）：**

1. **工作区设置** `.vscode/settings.json` —— 只对当前项目生效，可随仓库提交，团队共享。
2. **用户设置** User Settings —— 对当前用户所有项目生效。
3. **默认设置** —— 内置默认值。

💡 项目专属规则（如缩进、格式化器、排除目录）应写进工作区设置，方便团队统一。

### 17.2 常用 settings.json 配置

```json
{
  // ===== 编辑器外观 =====
  "workbench.colorTheme": "Default Dark+",
  "workbench.iconTheme": "material-icon-theme",
  "editor.fontSize": 14,
  "editor.fontFamily": "'Cascadia Code', 'Microsoft YaHei', monospace",
  "editor.fontLigatures": true,
  "editor.lineHeight": 22,
  "editor.cursorStyle": "line",
  "editor.renderWhitespace": "selection",
  "editor.rulers": [80, 120],          // 竖线参考线
  "editor.minimap.enabled": true,
  "breadcrumbs.enabled": true,

  // ===== 编辑行为（强烈推荐） =====
  "editor.tabSize": 4,
  "editor.insertSpaces": true,
  "editor.detectIndentation": false,   // 关闭自动检测，强制用 tabSize
  "editor.wordWrap": "on",
  "editor.formatOnSave": true,         // 保存时自动格式化
  "editor.formatOnPaste": false,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit" // 保存时自动修复 ESLint 问题
  },
  "editor.bracketPairColorization.enabled": true,  // 括号着色（新版内置）
  "editor.guides.bracketPairs": true,

  // ===== 文件 =====
  "files.autoSave": "afterDelay",      // 自动保存：off/afterDelay/onFocusChange/onWindowChange
  "files.autoSaveDelay": 1000,
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true,
  "files.exclude": {                   // 资源管理器中隐藏
    "**/.git": true,
    "**/__pycache__": true,
    "**/*.pyc": true
  },
  "search.exclude": {                  // 全局搜索中排除
    "**/node_modules": true,
    "**/dist": true,
    "**/build": true
  },

  // ===== 终端 =====
  "terminal.integrated.fontSize": 13,
  "terminal.integrated.defaultProfile.windows": "PowerShell",

  // ===== 其他 =====
  "explorer.confirmDelete": false,
  "git.autofetch": true,
  "git.confirmSync": false,
  "workbench.startupEditor": "newUntitledFile",
  "update.mode": "default"
}
```

> 💡 settings.json 支持 `//` 注释（JSONC），不用担心写注释报错。左侧设置 UI 里改的项会自动同步到这里。

### 17.3 按语言定制设置

针对特定语言覆盖全局设置：

```json
{
  "[python]": {
    "editor.tabSize": 4,
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "ms-python.black-formatter"
  },
  "[javascript]": {
    "editor.tabSize": 2
  }
}
```

---

<a id="ch18"></a>
## 18. 键盘快捷方式与键位定制

- 打开快捷键编辑器：`Ctrl+K Ctrl+S`
- 修改某项：右键 → `Change Keybinding` → 按下新组合键 → `Enter`。
- 删除/重置：右键 → `Remove Keybinding` / `Reset Keybinding`。
- 搜索某项命令的快捷键：在快捷键编辑器里搜命令名。

所有自定义存储在 `keybindings.json`（命令面板 → `Preferences: Open Keyboard Shortcuts (JSON)`）：

```json
[
  {
    "key": "ctrl+shift+u",
    "command": "editor.action.transformToUppercase",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+alt+n",
    "command": "workbench.action.terminal.new"
  }
]
```

💡 `when` 是触发条件（如 `editorTextFocus` 表示焦点在编辑器）。💡 想找回被覆盖的默认键位，在快捷键编辑器里搜命令，右键 `Reset Keybinding`。

---

<a id="ch19"></a>
## 19. 分屏、多编辑器与窗口管理

### 19.1 分屏编辑

| 操作 | 快捷键 |
| --- | --- |
| 向右拆分编辑器 | `Ctrl+\` |
| 关闭当前编辑器组 | `Ctrl+K Ctrl+W` |
| 关闭其他组 | `Ctrl+K Ctrl+...` |
| 聚焦第 1/2/3 个编辑器组 | `Ctrl+1` / `Ctrl+2` / `Ctrl+3` |
| 把当前文件移到新窗口 | 命令面板 `Move Editor into New Window` |

💡 拖拽标签页到编辑器左右/上下边缘即可分屏；拖到另一个组即可移动文件。

### 19.2 多窗口与标签

| 操作 | 快捷键 |
| --- | --- |
| 新窗口 | `Ctrl+Shift+N` |
| 新窗口打开当前文件夹 | `Ctrl+Shift+N` 后再 `Ctrl+K Ctrl+O` |
| 在打开的编辑器间切换 | `Ctrl+Tab`（弹出最近列表）/ `Ctrl+PageDown`、`Ctrl+PageUp` |
| 重新打开已关闭的文件 | `Ctrl+Shift+T` |

### 19.3 比较文件

- 资源管理器中选中两个文件 → 右键 `Compare Selected`。
- 命令面板 → `File: Compare Active File With...`。
- Diff 视图支持逐块切换（箭头按钮）和内联显示切换。

---

<a id="ch20"></a>
## 20. 远程开发

VS Code 的远程扩展让"本地编辑、远程运行"成为无缝体验。

| 扩展 | 场景 |
| --- | --- |
| **Remote - SSH** | 通过 SSH 连接远程 Linux 服务器 |
| **Dev Containers** | 在 Docker 容器内开发，环境可复现 |
| **WSL** | 在 Windows Subsystem for Linux 中开发 |
| **Remote - Tunnels** | 无公网 IP 时通过隧道连接 |

### 20.1 Remote - SSH 基本流程

1. 安装 **Remote - SSH** 扩展。
2. 确保本机已配置好 SSH（`~/.ssh/config` 或 `ssh user@host` 可连通）。
3. `Ctrl+Shift+P` → `Remote-SSH: Connect to Host...` → 输入 `user@host`。
4. 连接成功后，左下角状态栏显示 `SSH: host`。
5. `File → Open Folder` 打开远程服务器上的目录，之后所有编辑、终端、调试都在远程执行，本地只负责界面。

💡 远程场景下，扩展分"本地装"和"远程装"两类，状态栏扩展视图里可分别管理。

### 20.2 Dev Containers

在项目根放 `.devcontainer/devcontainer.json`，定义镜像和工具，然后命令面板 `Dev Containers: Reopen in Container`。适合团队统一开发环境，"在我机器上能跑"的问题从根上解决。

---

<a id="ch21"></a>
## 21. 效率工作流与最佳实践

### 21.1 键盘优先的习惯

1. 忘记快捷键就用 `Ctrl+Shift+P` 搜，用几次自然记住。
2. 用 `Ctrl+P` 替代鼠标点文件树。
3. 用 `Ctrl+D` / `Ctrl+Shift+L` 批量改，而不是逐个手敲。
4. 用 `F2` 语义重命名，用 `F12` 跳定义，用 `Ctrl+.` 修错误。

### 21.2 工作区卫生

- 每个项目用独立窗口（Folder/Workspace），避免一个窗口塞太多无关项目。
- 把 `.vscode/` 下的 `settings.json`、`launch.json`、`tasks.json`、`extensions.json`（推荐扩展列表）纳入版本控制，团队共享环境配置。
- 用 `.editorconfig` 统一跨编辑器的缩进/编码规范。

### 21.3 性能与稳定性

- 扩展不是越多越好，禁用不用的。
- 大项目卡顿时，用 `Ctrl+Shift+P` → `Developer: Show Running Extensions` 排查哪个扩展拖慢启动。
- ⚠️ 遇到诡异问题，先试命令面板 `Developer: Reload Window`，多数能恢复。
- 定期清理全局存储目录中的缓存（谨慎操作，先备份）。

### 21.4 备份与同步

- 开启 **Settings Sync**（设置、扩展、快捷键、片段、UI 状态跨设备同步）。
- 把 `settings.json`、`keybindings.json`、`snippets/` 纳入个人 dotfiles 仓库备份。

---

<a id="ch22"></a>
## 22. 常用快捷键速查表

> Windows 写法；macOS 将 `Ctrl`→`Cmd`、`Alt`→`Option`，个别见正文标注。

### 新手必记

| 快捷键 | 功能 |
| --- | --- |
| `Ctrl+Shift+P` | 命令面板 |
| `Ctrl+P` | 快速打开文件 |
| `Ctrl+S` | 保存 |
| `Ctrl+,` | 打开设置 |
| `Ctrl+K Ctrl+S` | 键盘快捷方式 |
| `Ctrl+`` ` | 打开/聚焦终端 |
| `Ctrl+B` | 显示/隐藏侧边栏 |

### 编辑

| 快捷键 | 功能 |
| --- | --- |
| `Ctrl+Z` / `Ctrl+Y` | 撤销 / 重做 |
| `Ctrl+X` / `Ctrl+C` / `Ctrl+V` | 剪切 / 复制 / 粘贴 |
| `Shift+Alt+↑/↓` | 复制行 |
| `Alt+↑/↓` | 移动行 |
| `Ctrl+Shift+K` | 删除行 |
| `Ctrl+/` | 切换行注释 |
| `Shift+Alt+F` | 格式化文档 |

### 多光标

| 快捷键 | 功能 |
| --- | --- |
| `Alt+Click` | 添加光标 |
| `Ctrl+Alt+↑/↓` | 上下添加光标 |
| `Ctrl+D` | 添加下一个匹配项 |
| `Ctrl+Shift+L` | 选中所有匹配项 |
| `Shift+Alt+拖拽` | 列选择 |
| `Esc` | 退出多光标 |

### 导航

| 快捷键 | 功能 |
| --- | --- |
| `Ctrl+G` | 跳到指定行 |
| `Ctrl+Shift+O` | 跳到符号 |
| `F12` / `Alt+F12` | 转到定义 / 预览定义 |
| `Shift+F12` | 查看引用 |
| `F2` | 重命名符号 |
| `Alt+←/→` | 后退 / 前进 |
| `Ctrl+F` / `Ctrl+H` | 查找 / 替换 |
| `Ctrl+Shift+F` | 全局搜索 |

### 视图与面板

| 快捷键 | 功能 |
| --- | --- |
| `Ctrl+Shift+E` | 资源管理器 |
| `Ctrl+Shift+F` | 搜索 |
| `Ctrl+Shift+G` | 源代码管理 |
| `Ctrl+Shift+D` | 运行和调试 |
| `Ctrl+Shift+X` | 扩展 |
| `Ctrl+J` | 显示/隐藏面板 |
| `Ctrl+\` | 拆分编辑器 |
| `Ctrl+1/2/3` | 聚焦编辑器组 |
| `Ctrl+W` | 关闭文件 |
| `Ctrl+Tab` | 切换最近文件 |
| `Ctrl+K Z` | 禅模式 |

### 调试

| 快捷键 | 功能 |
| --- | --- |
| `F5` | 开始 / 继续 |
| `F9` | 切换断点 |
| `F10` / `F11` | 单步跳过 / 进入 |
| `Shift+F11` | 单步跳出 |
| `Shift+F5` | 停止 |
| `Ctrl+Shift+B` | 运行构建任务 |

---

<a id="ch23"></a>
## 23. 故障排查与资源

### 23.1 常见问题速解

| 现象 | 排查方向 |
| --- | --- |
| 界面突然变卡 | `Developer: Show Running Extensions` 找元凶；禁用可疑扩展；`Reload Window` |
| 中文乱码 | 状态栏检查文件编码，点它 → `Reopen with Encoding` / `Save with Encoding`（通常选 UTF-8） |
| 换行符混乱（CRLF/LF） | 状态栏点击 `CRLF`/`LF` 切换；设置 `"files.eol": "\n"` |
| 智能提示不工作 | 确认装了对应语言扩展（如 Python 装 Pylance）；`Developer: Restart Language Server` |
| 保存没反应/文件被占用 | 检查文件是否被其他程序锁定；以管理员身份运行 |
| 快捷键失效 | `Ctrl+K Ctrl+S` 搜该命令，看是否被覆盖；`Reset Keybinding` |
| 远程连不上 | 先确认命令行 `ssh user@host` 能连通；检查 `~/.ssh/config` 权限 |

### 23.2 官方资源

- 官网：https://code.visualstudio.com
- 官方文档：https://code.visualstudio.com/docs
- 快捷键速查 PDF：官网搜索 "keyboard shortcuts cheat sheet"（可按 Windows/macOS/Linux 下载打印）
- 扩展市场：https://marketplace.visualstudio.com
- GitHub 仓库：https://github.com/microsoft/vscode

### 23.3 内置"隐藏帮助"

- 命令面板输入 `help` 可看到大量内置帮助命令。
- `Help: Welcome` 回到欢迎页，里面有交互式入门教程。
- `Preferences: Open Settings (UI)` 里每项设置都有说明。

---

> **结语**：VS Code 的学习曲线在于「快捷键 + 命令面板 + 扩展」三件事。先记住 §0 的三个入口，再按 §22 速查表逐步把高频操作变成肌肉记忆，最后按需配置扩展与 settings.json。坚持一周键盘优先，效率会有质变。

*文档版本：基于 VS Code 1.8x / 1.9x 编写 · 最后更新：2026-11-17*
