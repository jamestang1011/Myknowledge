# Streamlit 参考手册

> **版本基线**：Streamlit **1.67.0**（2026-11-05 发布）｜官方支持 Python **3.11 – 3.15**  
> **适用环境**：Windows 11（PowerShell / Git Bash / CMD）为主，macOS、Linux 命令一并给出  
> **核验说明**：本手册中的 CLI 命令、`config.toml` 默认值、100 个常用 API 均在**本机 Python 3.13.14 + Streamlit 1.67.0** 上逐项核验（详见 §1.6）  
> **约定**：标注 ⚠️ 的操作会改动环境或数据，执行前先确认；代码块内一律使用英文半角引号  
> **官方文档**：<https://docs.streamlit.io> ｜ **API 速查**：<https://docs.streamlit.io/develop/api-reference>

---

## 目录

| 章节                  | 内容                                   |
| ------------------- | ------------------------------------ |
| [0](#0-一分钟速查)       | 一分钟速查表                               |
| [1](#1-安装)          | 安装、环境隔离、版本锁定、本机环境实测                  |
| [2](#2-配置)          | 五级配置优先级、config.toml、主题、secrets.toml  |
| [3](#3-运行与命令)       | `streamlit run` 语法、全部子命令、端口排查、Docker |
| [4](#4-开发手册)        | 执行模型、API 速查表、缓存、状态、布局、多页、连接          |
| [5](#5-可运行案例)       | 8 个可直接运行的完整案例                        |
| [6](#6-测试与部署)       | AppTest、Community Cloud、Docker、上线清单  |
| [7](#7-排错-faq)      | 常见报错与解法（含本机实测的两个真实坑）                 |
| [8](#8-版本演进与废弃-api) | 1.64–1.67 关键变化、老教程修正                 |
| [9](#9-官方资源)        | 链接汇总                                 |

---

## 0. 一分钟速查

| 想做什么                          | 命令 / 代码                                                                |
| ----------------------------- | ---------------------------------------------------------------------- |
| 安装                            | `pip install streamlit`                                                |
| 升级                            | `pip install --upgrade streamlit`                                      |
| 看版本                           | `streamlit version`                                                    |
| 跑官方示例验证安装                     | `streamlit hello`                                                      |
| 运行应用                          | `streamlit run app.py`                                                 |
| 无入口参数（自动找 `streamlit_app.py`） | `streamlit run`                                                        |
| 换端口                           | `streamlit run app.py --server.port 8600`                              |
| 服务器 / 容器无头模式                  | `streamlit run app.py --server.headless=true --server.address=0.0.0.0` |
| 查看全部配置与默认值                    | `streamlit config show`                                                |
| 清空磁盘缓存                        | `streamlit cache clear`                                                |
| 停止服务                          | 终端内按 `Ctrl+C`                                                          |
| 绕过 PATH 问题                    | `python -m streamlit run app.py`                                       |
| 新建项目骨架                        | `streamlit init`                                                       |
| 查文档 / 装 AI 编码技能               | `streamlit docs` / `streamlit skills`                                  |
| 最小应用                          | `import streamlit as st` + `st.write("Hello world")`                   |

---

## 1. 安装

### 1.1 前置要求

| 项        | 要求                                                |
| -------- | ------------------------------------------------- |
| Python   | **3.11 – 3.15**（⚠️ 1.66 起因 3.10 EOL 不再支持，老机器需先升级） |
| 环境管理器    | 推荐 `venv`（Python 自带），也可用 conda / uv               |
| 包管理器     | `pip`（Python 自带）                                  |
| 编辑器      | VS Code / PyCharm 均可                              |
| macOS 额外 | Xcode command line tools                          |

### 1.2 推荐流程：venv + pip

```bash
# 1) 进入项目目录
cd myproject

# 2) 创建虚拟环境
python -m venv .venv

# 3) 激活（按终端三选一）
.venv\Scripts\activate.bat          # Windows CMD
.venv\Scripts\Activate.ps1          # Windows PowerShell
source .venv/bin/activate           # macOS / Linux

# 4) 安装
pip install streamlit

# 5) 验证
streamlit hello

# 6) 退出虚拟环境
deactivate
```

> **坑点（Windows PowerShell）**：首次激活若报「无法加载文件 Activate.ps1，因为在此系统上禁止运行脚本」，  
> 先执行 `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`，或改用 CMD 的 `activate.bat`。  
> 该命令只改当前用户策略，不影响系统全局。

### 1.3 其他安装方式

```bash
# conda
conda create -n st python=3.13
conda activate st
conda install -c conda-forge streamlit

# uv（更快）
uv venv && uv pip install streamlit

# 按需安装可选依赖（官方 extras）
pip install "streamlit[sql]"          # SQLAlchemy，配合 st.connection 使用
pip install "streamlit[performance]"  # 1.66 起 httptools 变为可选，装上保留 Uvicorn 快速 HTTP 解析器

# 国内镜像加速
pip install streamlit -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 1.4 版本锁定与升级

```bash
pip install streamlit==1.67.0         # 锁定版本（生产强烈建议）
pip install --upgrade streamlit       # 升级到最新
pip freeze > requirements.txt         # 导出依赖
pip install -r requirements.txt       # 按锁文件还原
```

`requirements.txt` 最小内容：

```txt
streamlit==1.67.0
pandas>=2.2
numpy>=2.0
```

> ⚠️ Streamlit 迭代很快（约每 2–4 周一个版本）。生产环境务必锁版本，  
> 否则某天重新部署时可能直接撞上 `st.grid`、`required` 之类的新参数变化或废弃 API。

### 1.5 验证安装

```bash
streamlit version          # 输出：Streamlit, version 1.67.0
python -c "import streamlit as st; print(st.__version__)"
streamlit hello            # 会自动打开浏览器展示官方示例
```

### 1.6 本机环境实测（重要：多解释器坑）

本机（Windows 11）实际检测到 **4 个 Python 解释器**，这是 `streamlit` 命令找不到的根源：

| 解释器          | 路径                                                                     | 实测结果                                                                                 |
| ------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| WorkBuddy 内置 | `C:\Users\Thinkpad\.workbuddy\binaries\python\versions\3.13.12\python` | `import streamlit` **失败**：`ModuleNotFoundError: No module named 'typing_extensions'` |
| 系统 Python    | `C:\Program Files\Python313\python.exe`                                | ✅ `streamlit 1.67.0` + `typing_extensions 4.16.0`，完全可用                               |
| Windows 商店占位 | `...\WindowsApps\python`                                               | 通常是跳转桩，不要用                                                                           |
| 用户级 Python   | `C:\Users\Thinkpad\AppData\Local\Python\bin\python`                    | 需另行确认                                                                                |

同时，`streamlit.exe` 确实存在于  
`C:\Users\Thinkpad\AppData\Roaming\Python\Python313\Scripts\streamlit.exe`，  
但该目录**不在当前 shell 的 PATH 里**，所以直接敲 `streamlit version` 会报 `command not found`；  
用绝对路径调用它是正常的（`Streamlit, version 1.67.0`）。

**结论与建议**（本机专用，不改环境即可用）：

```bash
# 方案 A：明确使用系统解释器（推荐）
"C:/Program Files/Python313/python.exe" -m streamlit run app.py

# 方案 B：把 user-site 的 Scripts 目录加入 PATH 后再用短命令
export PATH="$PATH:/c/Users/Thinkpad/AppData/Roaming/Python/Python313/Scripts"
streamlit run app.py

# 方案 C：给内置解释器补齐缺失依赖（⚠️ 会改动环境，先确认再执行）
python -m pip install typing_extensions
```

> **自检三步法**（换任何一台机器都适用）：  
> `where python` / `which -a python` 看有几个解释器 → `python -c "import sys; print(sys.executable)"` 看当前用哪个 →  
> `python -m pip show streamlit` 看包装在哪个 `Location`。三者对不上，就是问题的源头。  
> **始终用同一个解释器执行 `pip install` 和 `streamlit run`**，可避开 90% 的 Windows 环境问题。

---

## 2. 配置

### 2.1 五级优先级（低 → 高）

官方定义的 5 种配置方式，**后者覆盖前者**：

1. **全局配置**：`~/.streamlit/config.toml`（Windows：`%userprofile%\.streamlit\config.toml`）
2. **项目配置**：`$CWD/.streamlit/config.toml`（运行命令时所在目录）
3. **脚本级配置**：入口文件所在目录下的 `.streamlit/config.toml`
4. **环境变量**：`STREAMLIT_<SECTION>_<OPTION>`（全大写下划线）
5. **命令行参数**：`--<section>.<option>=<value>`（优先级最高）

> 只有当「运行目录」与「入口文件所在目录」不同时，第 2、3 级才有区别。

### 2.2 配置文件路径

| 文件   | Windows                                  | macOS / Linux                  | 用途                   |
| ---- | ---------------------------------------- | ------------------------------ | -------------------- |
| 全局配置 | `C:\Users\<用户名>\.streamlit\config.toml`  | `~/.streamlit/config.toml`     | 个人开发机通用偏好            |
| 项目配置 | `<项目目录>\.streamlit\config.toml`          | `$CWD/.streamlit/config.toml`  | **随项目提交**，最常用        |
| 全局密钥 | `C:\Users\<用户名>\.streamlit\secrets.toml` | `~/.streamlit/secrets.toml`    | 本机凭据，不入仓库            |
| 项目密钥 | `<项目目录>\.streamlit\secrets.toml`         | `$CWD/.streamlit/secrets.toml` | ⚠️ 必须加入 `.gitignore` |

```bash
streamlit config show                      # 打印全部配置项 + 注释 + 默认值
streamlit config show > config.toml.bak    # 存一份模板备用
```

> **坑点**：`streamlit config show` 的输出**每一行都是注释掉的**（形如 `# port = 8501`），  
> 它是一份「说明文档」，直接另存为 `config.toml` 等于全部保持默认。要生效必须**删掉行首的 `#`**。

### 2.3 常用配置项速查（1.67.0 默认值）

| 段.项                                      | 默认值                         | 说明                                                                  |
| ---------------------------------------- | --------------------------- | ------------------------------------------------------------------- |
| `server.port`                            | `8501`                      | 监听端口                                                                |
| `server.address`                         | 未设置                         | 设置后只接受来自该地址的连接；容器里设 `0.0.0.0`                                       |
| `server.headless`                        | `false`                     | 是否自动开浏览器；Linux 无 DISPLAY 时自动为 `true`，容器必须显式设 `true`                 |
| `server.runOnSave`                       | `false`                     | 保存文件后自动重跑                                                           |
| `server.fileWatcherType`                 | `"auto"`                    | 文件监听方式，网络盘 / Docker 挂载可设 `"poll"`                                   |
| `server.baseUrlPath`                     | `""`                        | 子路径部署（反向代理场景）                                                       |
| `server.enableCORS`                      | `true`                      | 关闭会降低安全性                                                            |
| `server.corsAllowedOrigins`              | `[]`                        | CORS 白名单                                                            |
| `server.allowedHosts`                    | `[]`                        | 允许的 Host 头                                                          |
| `server.enableXsrfProtection`            | `true`                      | XSRF 防护                                                             |
| `server.maxUploadSize`                   | `200`                       | 上传文件上限，单位 MB                                                        |
| `server.maxMessageSize`                  | `200`                       | WebSocket 消息上限，单位 MB                                                |
| `server.enableStaticServing`             | `false`                     | 开启后可用 URL 访问运行目录下的 `static/` 文件                                     |
| `server.disconnectedSessionTTL`          | `120`                       | 断线后 Session State 保留秒数                                              |
| `server.cookieSecret`                    | 自动生成                        | ⚠️ 生产建议显式设置固定值                                                      |
| `server.enableAgentApi`                  | `false`                     | **1.67 新增（实验性）**：让 AI Agent 通过 HTTP / MCP 访问应用                      |
| `server.maxCacheDataSize`                | 未设置                         | **1.67 新增**：全应用 `st.cache_data` 内存总上限                               |
| `browser.serverAddress`                  | `"localhost"`               | 浏览器访问的主机名                                                           |
| `browser.serverPort`                     | 跟随 `server.port`            | 反代场景下对外端口                                                           |
| `browser.gatherUsageStats`               | `true`                      | 匿名统计，关闭见下方模板                                                        |
| `runner.magicEnabled`                    | `true`                      | 是否启用 magic（裸写变量自动显示）                                                |
| `runner.fastReruns`                      | `true`                      | 合并快速连续的重跑                                                           |
| `runner.enforceSerializableSessionState` | `false`                     | 开启后禁止 Session State 存不可序列化对象                                        |
| `runner.connectionDefaultTTL`            | 未设置                         | **1.67 新增**：`st.connection` 全局默认过期时间                                |
| `client.showErrorDetails`                | `"full"`                    | 可选 `"full"` / `"stacktrace"` / `"type"` / `"none"`；**生产设 `"none"`** |
| `client.toolbarMode`                     | `"auto"`                    | `"auto"` / `"developer"` / `"viewer"` / `"minimal"`                 |
| `client.showSidebarNavigation`           | `true`                      | 是否显示 `pages/` 多页导航                                                  |
| `logger.level`                           | `"info"`                    | `error` / `warning` / `info` / `debug`                              |
| `logger.messageFormat`                   | `"%(asctime)s %(message)s"` | 日志格式                                                                |
| `theme.base`                             | 未设置                         | `"light"` / `"dark"` 或自定义主题 TOML 路径                                 |
| `theme.primaryColor` 等                   | 未设置                         | 留空即用内置主题；**1.67 起默认主题换成了偏暖配色**                                      |

> 完整清单以 `streamlit config show` 为准。1.67 还包含 `server.agentWaitTimeout` /  
> `agentSessionTTL` / `agentMaxSessions` / `agentPreviewRows` 等 Agent API 相关项。

### 2.4 可直接使用的项目配置模板

`.streamlit/config.toml`：

```toml
[server]
port = 8501
headless = false
runOnSave = true
maxUploadSize = 500
# fileWatcherType = "poll"     # 源码在网络盘 / Docker 挂载卷时打开

[client]
showErrorDetails = "full"      # 上线前改为 "none"
toolbarMode = "developer"

[browser]
gatherUsageStats = false       # 关闭匿名统计

[theme]
base = "light"
primaryColor = "#C53948"
backgroundColor = "#FFFFFF"
secondaryBackgroundColor = "#F8F8F7"
textColor = "#2F2D2B"
font = "sans-serif"

[logger]
level = "info"
```

### 2.5 主题

```toml
[theme]
primaryColor = "#C53948"
backgroundColor = "#FFFFFF"
secondaryBackgroundColor = "#F8F8F7"
textColor = "#2F2D2B"
font = "sans-serif"

[theme.light]                  # 用户切到浅色时生效
primaryColor = "#C53948"

[theme.dark]                   # 用户切到深色时生效
primaryColor = "#CF4250"

[theme.sidebar]
backgroundColor = "#F8F8F7"
```

> `base`、`fontFaces`、`baseFontSize`、`baseFontWeight`、`showSidebarBorder` 等**不能**单独放进  
> `[theme.light]` / `[theme.dark]` 分表。多数颜色项可以。

### 2.6 密钥管理 `secrets.toml`

优先级：**全局 < 项目 < 脚本级**，按顶层 key 合并（同名 section 整体覆盖，不是逐字段合并）。

`.streamlit/secrets.toml`：

```toml
# 顶层键会自动成为环境变量
db_username = "Jane"
db_password = "mypassword"

[db_credentials]
username = "my_username"
password = "my_password"

[connections.pets_db]
url = "sqlite:///pets.db"
```

```python
import os
import streamlit as st

st.write("DB user:", st.secrets["db_username"])
st.write(st.secrets.db_credentials.username)          # 属性式访问
my_db.connect(**st.secrets.db_credentials)            # 整个 section 当 kwargs
st.write(os.environ["db_username"] == st.secrets["db_username"])  # 顶层键同时进 os.environ
```

> ⚠️ **必须**把 `.streamlit/secrets.toml` 写进 `.gitignore`。  
> 报错速查：无文件 → `FileNotFoundError`；键不存在 → `KeyError`；  
> 服务启动后才新建的 secrets 文件不会被监听，**重启服务**才能生效。

### 2.7 三种覆盖写法对照（同一个配置）

```toml
# 方式 A：config.toml
[client]
showErrorDetails = "none"
```

```bash
# 方式 B：环境变量（全大写 + 下划线 + STREAMLIT_ 前缀）
export STREAMLIT_CLIENT_SHOW_ERROR_DETAILS="none"          # macOS / Linux / Git Bash
$env:STREAMLIT_CLIENT_SHOW_ERROR_DETAILS="none"            # PowerShell
set STREAMLIT_CLIENT_SHOW_ERROR_DETAILS=none               # CMD
```


```bash
# 方式 C：命令行（与 TOML 同名、大小写一致）
streamlit run app.py --client.showErrorDetails="none" --server.port=8600
```

### 2.8 配置热更新

- 运行中修改 `.streamlit/config.toml` 会被当作源码变更处理：`server.runOnSave=true` 或界面勾选 "Always rerun" 时自动重跑。
- **主题与多数 client 配置**：下一次 rerun 生效。
- **`server.port` 等启动期读取的服务端配置**：⚠️ 必须重启服务。

---

## 3. 运行与命令

### 3.1 `streamlit run` 语法

```bash
streamlit run [<入口文件或目录>] [-- <配置选项>] [脚本参数]
```

- 不给入口文件 → 自动找当前目录的 `streamlit_app.py`
- 给目录 → 找该目录下的 `streamlit_app.py`
- 也可以直接给 **URL**（如 GitHub raw 链接）
- 配置选项形如 `--<section>.<option>=<value>`，`=` 或空格分隔都可以
- 脚本参数：推荐用 `--` 明确分隔（1.67 CLI 文档也支持直接跟位置参数）；`sys.argv[1:]` 只包含脚本参数，不含配置选项

```bash
# 等价的模块调用方式（PATH 有问题时最可靠）
python -m streamlit run app.py
```

### 3.2 全部 CLI 子命令

| 命令                      | 作用                                    |
| ----------------------- | ------------------------------------- |
| `streamlit run <file>`  | 运行应用（核心命令）                            |
| `streamlit hello`       | 运行官方示例应用，验证安装                         |
| `streamlit version`     | 显示版本                                  |
| `streamlit config show` | 显示所有配置项与默认值                           |
| `streamlit cache clear` | 清空磁盘缓存                                |
| `streamlit docs`        | 查询某条命令 / 打开官方文档                       |
| `streamlit help`        | 列出所有 CLI 命令                           |
| `streamlit init`        | 生成新应用的项目骨架                            |
| `streamlit skills`      | 安装官方 AI 编码 Agent 技能（让 AI 按当前 API 写代码） |

### 3.3 常用运行场景

```bash
# 本地开发
streamlit run app.py

# 自定义端口 + 自动重跑
streamlit run app.py --server.port=8600 --server.runOnSave=true

# 局域网 / 远程服务器 / 容器（必备三件套）
streamlit run app.py --server.address=0.0.0.0 --server.headless=true --server.port=8501

# 生产：隐藏错误堆栈、精简工具栏、上传放宽到 500MB
streamlit run app.py --client.showErrorDetails=none --client.toolbarMode=minimal --server.maxUploadSize=500

# 临时改主题色
streamlit run app.py --theme.primaryColor="#C53948" --theme.base=dark

# 直接跑远端脚本
streamlit run https://raw.githubusercontent.com/streamlit/demo-uber-nyc-pickups/master/streamlit_app.py

# 给脚本传参
streamlit run app.py -- --env prod --debug
# app.py 内：sys.argv[1:] == ["--env", "prod", "--debug"]

# 停止服务
# 终端内按 Ctrl+C（1.65 起即使脚本卡在循环里也能正常退出）
```

> **坑点**：参数写在 `--` 前面会被 Streamlit 当成自己的配置选项解析。  
> 传业务参数一律放 `--` 后面。

### 3.4 Windows 端口与进程排查

```powershell
# 查 8501 被谁占用
Get-NetTCPConnection -LocalPort 8501

# 端口 → 进程名
Get-Process -Id (Get-NetTCPConnection -LocalPort 8501).OwningProcess

# 结束占用进程（⚠️ 确认无误再执行）
Stop-Process -Id <PID> -Force
```

```bash
# Git Bash 下的等价写法
netstat -ano | findstr :8501
taskkill /PID <PID> /F
```

> 更完整的进程 / 端口命令参见工作区内《Windows11-PowerShell-进程与端口命令清单.md》。  
> 临时绕开占用最简单：`streamlit run app.py --server.port=8600`。

### 3.5 反向代理 / 子路径要点

```bash
streamlit run app.py --server.baseUrlPath=/myapp --server.enableXsrfProtection=true
```

反向代理（Nginx / Caddy）必须**放行 WebSocket**（`/stream` 路径下的 ws 连接），  
否则页面能打开但一直显示 "Connecting..."。健康检查端点为 `/_stcore/health`。

---

## 4. 开发手册

### 4.1 执行模型：一切问题的根源

> **用户每次与组件交互、每次改源码，Streamlit 都会把整个 Python 脚本从头到尾重跑一遍。**

```python
import streamlit as st
x = st.slider("x")          # 组件即变量
st.write(x, "squared is", x * x)
```

- 普通 Python 变量每次 rerun 都重置 → 需要跨 rerun 保存的值放 `st.session_state`
- 重活（读文件、查库、调 API）不加缓存会每次交互都重算 → 用 `@st.cache_data`
- 回调（`on_change` / `on_click`）**永远在脚本主体之前执行**
- 带 `key` 的组件会自动进入 Session State（`st.session_state[key]`）

### 4.2 收敛重跑的四种手段

| 手段                                      | 解决什么                                       | 适用        |
| --------------------------------------- | ------------------------------------------ | --------- |
| `@st.cache_data` / `@st.cache_resource` | 跳过重复计算                                     | 读数据、加载模型  |
| `st.form`                               | 把多个输入攒到一次提交                                | 表单填写      |
| `@st.fragment`                          | 只重跑函数体，不动全脚本                               | 局部刷新、实时指标 |
| `on_change="ignore"`                    | 组件改值但不触发 rerun（1.66 起覆盖所有 stateful widget） | 低价值交互     |

> `st.tabs` / `st.expander` / `st.popover` 的 `"ignore"` 是**默认值**，会关闭状态跟踪。

### 4.3 API 速查表（100 个 API 已在本机 1.67.0 逐个验证存在）

| 类别    | 常用 API                                                                                                                                                                                                                                                                                                                                                                                             |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 文本与展示 | `st.title` `st.header` `st.subheader` `st.write` `st.markdown` `st.caption` `st.text` `st.code` `st.latex` `st.json` `st.html` `st.divider` `st.badge` `st.help`                                                                                                                                                                                                                                   |
| 数据    | `st.dataframe` `st.data_editor` `st.table` `st.metric` `st.column_config.*`                                                                                                                                                                                                                                                                                                                        |
| 图表    | `st.line_chart` `st.bar_chart` `st.area_chart` `st.scatter_chart` `st.map` `st.altair_chart` `st.vega_lite_chart` `st.plotly_chart` `st.pydeck_chart` `st.graphviz_chart` `st.echarts_chart` `st.mermaid_chart` `st.pyplot`                                                                                                                                                                        |
| 输入组件  | `st.button` `st.download_button` `st.link_button` `st.checkbox` `st.toggle` `st.radio` `st.selectbox` `st.multiselect` `st.slider` `st.select_slider` `st.text_input` `st.text_area` `st.number_input` `st.date_input` `st.time_input` `st.datetime_input` `st.color_picker` `st.file_uploader` `st.camera_input` `st.audio_input` `st.pills` `st.segmented_control` `st.feedback` `st.chat_input` |
| 布局    | `st.sidebar` `st.columns` `st.tabs` `st.expander` `st.container` `st.popover` `st.dialog` `st.grid` `st.empty`                                                                                                                                                                                                                                                                                     |
| 状态与反馈 | `st.success` `st.info` `st.warning` `st.error` `st.exception` `st.progress` `st.spinner` `st.status` `st.toast` `st.balloons` `st.snow`                                                                                                                                                                                                                                                            |
| 媒体    | `st.image` `st.audio` `st.video` `st.pdf` `st.iframe`                                                                                                                                                                                                                                                                                                                                              |
| 执行流   | `st.rerun` `st.stop` `st.switch_page` `st.page_link` `st.navigation` `st.Page` `st.form` `st.form_submit_button` `st.fragment`                                                                                                                                                                                                                                                                     |
| 缓存与状态 | `st.cache_data` `st.cache_resource` `st.session_state` `st.query_params` `st.context` `st.user`                                                                                                                                                                                                                                                                                                    |
| 连接与密钥 | `st.connection` `st.secrets`                                                                                                                                                                                                                                                                                                                                                                       |
| 对话    | `st.chat_message` `st.chat_input`                                                                                                                                                                                                                                                                                                                                                                  |
| 全局设置  | `st.set_page_config`                                                                                                                                                                                                                                                                                                                                                                               |

> 1.67 起 `st.selectbox` 支持 `icon=`，`st.Page` 支持 `help=`；  
> `st.date_input` / `st.time_input` / `st.datetime_input` / `st.text_area` / `st.selectbox` 等新增 `required=` 阻止空值提交。

### 4.4 页面配置

```python
import streamlit as st

st.set_page_config(
    page_title="数据看板",
    page_icon=":material/bar_chart:",
    layout="wide",                       # "centered" | "wide"
    initial_sidebar_state="expanded",    # "auto" | "expanded" | "collapsed"
    menu_items={"About": "内部工具 v1.0"},
)
```

> ⚠️ `st.set_page_config` 必须是脚本中**第一个 Streamlit 调用**，每个页面只能设置一次基本配置  
> （1.67 允许在入口文件与页面脚本中多次调用做「叠加式」配置）。

### 4.5 缓存

**1.67.0 真实签名**（以下两行是签名说明，不是可执行代码）：

```text
st.cache_data(func=None, *, ttl=None, max_entries=None, max_size=None,
              show_spinner=True, show_time=False, persist=None,
              hash_funcs=None, scope="global", refresh_mode="foreground")

st.cache_resource(func=None, *, ttl=None, max_entries=None,
                  show_spinner=True, show_time=False, validate=None,
                  hash_funcs=None, on_release=None,
                  scope="global", refresh_mode="foreground")
```

| 对比    | `@st.cache_data`            | `@st.cache_resource`           |
| ----- | --------------------------- | ------------------------------ |
| 用途    | 可序列化的数据：DataFrame、数组、列表、字符串 | 不可序列化的全局资源：ML 模型、DB 连接、文件句柄、线程 |
| 返回值   | 每次调用返回**副本**                | 返回**同一个实例**（单例）                |
| 修改返回值 | 安全                          | ⚠️ 直接改到缓存对象，必须线程安全             |
| 默认选择  | **拿不准就用这个**                 | 仅在确实需要共享资源时用                   |

```python
import pandas as pd
import streamlit as st

@st.cache_data(ttl=3600, max_entries=100, show_spinner="加载数据中...", max_size="500MB")
def load_data(url: str) -> pd.DataFrame:
    return pd.read_csv(url)

@st.cache_resource
def get_model():
    from transformers import pipeline
    return pipeline("sentiment-analysis")

st.cache_data.clear()        # 清空该函数/全部 data 缓存
st.cache_resource.clear()
```

参数要点：

- `ttl`：过期秒数 / `timedelta` / `"1d"`；查库、调 API **一定要设**，避免读到陈旧数据
- `max_entries`：最多缓存条目数，满了淘汰最旧
- `max_size`：**1.67 新增**，按序列化后大小限制（如 `"500MB"`），超出按 LRU 淘汰；全局上限用 `server.maxCacheDataSize`
- `scope="session"`：缓存只对当前会话可见，断开即清除
- `hash_funcs`：自定义不可哈希对象的哈希方式，如 `hash_funcs={np.ndarray: str}`
- `show_spinner=False` / `"自定义文案"`：加载提示
- ⚠️ `st.cache_data` 底层用 `pickle`，只缓存可信数据；`st.cache_resource` 的返回值必须线程安全
- 1.64 起两个装饰器都支持 `async def`，缓存的是 `await` 后的结果

### 4.6 Session State 与回调

```python
import streamlit as st

# 初始化（字典式 / 属性式都可以）
if "count" not in st.session_state:
    st.session_state.count = 0

def increment():
    st.session_state.count += 1

def add_step():
    st.session_state.count += st.session_state.step

st.button("加一", on_click=increment)               # 回调先于脚本主体执行
st.number_input("步长", value=1, key="step")       # key 自动进 Session State
st.button("按步长加", on_click=add_step)
st.write("当前计数：", st.session_state.count)
```

```python
# 回调带 args / kwargs
def update(sign=1, step=1):
    st.session_state.count += sign * step

st.button("加", on_click=update, args=(1,))
st.button("减", on_click=update, args=(-1,))
st.button("加 5", on_click=update, kwargs={"sign": 1, "step": 5})
```

规则与限制：

- 未初始化的键直接读会抛异常；用 `st.session_state.get("k", 默认值)` 更安全
- **不能**通过 Session State 反向设置这些组件的值：`st.button`、`st.download_button`、  
  `st.form_submit_button`、`st.link_button`、`st.file_uploader`、`st.camera_input`、  
  `st.audio_input`、`st.data_editor`、`st.form` 的 key、图表 selection
- 生命周期：标签页关闭 / 刷新即丢失；断线后服务端保留 `server.disconnectedSessionTTL`（默认 120 秒）；服务重启全丢
- 需要跨会话持久化 → 写数据库 / 文件 / Redis，不要指望 Session State

### 4.7 表单

```python
import streamlit as st

with st.form("query_form", clear_on_submit=False):
    keyword = st.text_input("关键词", required=True)   # 1.67 新增 required
    limit = st.slider("返回条数", 10, 200, 50)
    submitted = st.form_submit_button("查询")
if submitted:
    st.write(f"查询 {keyword}，返回 {limit} 条")
```

- 表单内组件交互**不触发 rerun**，只有提交时整体重跑一次
- `st.form_submit_button` 必须放在 `with st.form(...)` 内
- 表单 vs fragment：**表单是攒输入，fragment 是缩小重跑范围**

### 4.8 Fragment 局部重跑（1.37+）

**1.67.0 真实签名**：`st.fragment(func=None, *, run_every=None, parallel=False, key=None)`

```python
import streamlit as st

@st.fragment(run_every="10s")          # 每 10 秒自动刷新该函数，不动其他部分
def live_panel():
    st.metric("在线人数", get_online_count())

live_panel()

@st.fragment(key="charts")             # 允许外部回调精确重跑这个 fragment
def charts():
    st.line_chart(get_data(st.session_state.region))

charts()
st.selectbox("Region", ["North", "South"], key="region",
             on_change=lambda: st.rerun("charts"))
```

限制：

- `st.rerun("<key>")` **只能在 widget 回调里调用**，写在脚本主体 / fragment 体内会报错
- `parallel=True` 只在 full-app rerun 时并发；自动触发的 fragment rerun 仍是顺序执行
- ⚠️ 缓存和 fragment **不能装饰同一个函数**
- fragment 的返回值在局部重跑时被忽略；跨 fragment 共享数据用 Session State
- 副作用（Session State 修改、写文件）在多次局部重跑中是**累加**的

### 4.9 布局

```python
import streamlit as st

col1, col2 = st.columns(2, gap="medium", vertical_alignment="center")
with col1:
    st.write("左栏")
col2.write("右栏")

tab1, tab2 = st.tabs(["概览", "明细"])
with tab1:
    st.write("概览内容")

with st.expander("更多说明"):
    st.caption("折叠内容")

with st.popover("设置"):
    st.checkbox("显示高级选项")

ph = st.empty()          # 占位容器，后续 .write() 会替换内容
```

**1.67 新增 `st.grid`（响应式网格）**，签名：

```text
st.grid(columns="auto", *, min_column_width="auto", wrap=True, gap="small",
        vertical_alignment="top", border=False, row_height="content",
        width="stretch", height="content", key=None, dense=False)
```


```python
grid = st.grid(4, border=True, gap="medium")
grid.metric("Revenue", "$1.2M", "+8%")
grid.metric("Pipeline", "$4.8M", "+12%")
with grid.cell(column_span="all"):        # 跨整行的单元格
    st.markdown("**说明**")
```

> 选择依据：**已知固定分栏**用 `st.columns`；**重复卡片 / 指标墙 / 画廊且需要随宽度折行**用 `st.grid`；  
> 自然宽度工具栏用 `st.container(horizontal=True)`。

### 4.10 多页应用（推荐 `st.Page` + `st.navigation`）

目录结构：

```none
your-repository/
├── streamlit_app.py        # 入口：路由
├── pages/
│   ├── dashboard.py
│   └── settings.py
└── .streamlit/
    └── config.toml
```

`streamlit_app.py`：

```python
import streamlit as st

st.set_page_config(page_title="数据平台", layout="wide")

dashboard = st.Page("pages/dashboard.py", title="看板", icon=":material/dashboard:", default=True)
settings = st.Page("pages/settings.py", title="设置", icon=":material/settings:", help="应用参数")

pg = st.navigation({"数据": [dashboard], "系统": [settings]}, position="sidebar")
pg.run()                       # ⚠️ 必须调用 .run()，否则页面不执行
```

要点：

- `st.navigation` 每次运行**只能调用一次**，且必须在入口文件里
- `position` 可选 `"sidebar"` / `"top"` / `"hidden"`；`position="hidden"` 配合 `st.page_link` 自建导航
- 传字典即可给导航分组；结合 `st.session_state` 可实现登录后才显示某些页（权限控制）
- `st.Page(..., visibility="hidden")` 隐藏页面但仍可通过 URL / `st.switch_page` 访问
- 老的 `pages/` 目录自动发现机制仍可用，但官方推荐 `st.navigation`

### 4.11 数据连接与密钥

```bash
pip install "streamlit[sql]"
```

`.streamlit/secrets.toml`：

```toml
[connections.pets_db]
url = "sqlite:///pets.db"
```

```python
import streamlit as st
from sqlalchemy import text

conn = st.connection("pets_db", type="sql")

with conn.session as s:
    s.execute(text("CREATE TABLE IF NOT EXISTS pets (name TEXT, kind TEXT);"))
    s.commit()

df = conn.query("SELECT * FROM pets", ttl="1h")   # 生产务必设 ttl
st.dataframe(df)

conn.reset()      # 连接失效时重建
```

- 内置连接类型：SQL 方言（基于 SQLAlchemy 2.0+）、Snowflake；另有可安装的云存储 / Google Sheets 连接
- 连接对象默认用 `st.cache_resource` **永不过期**；可用 `ttl=` 或 1.67 新增的 `runner.connectionDefaultTTL` 统一设置  
  |  |  |  
  | --- | --- |
- 多环境切换：`st.connection("env:DB_CONN", "sql")` + 环境变量 `DB_CONN=local|staging`
- 参数优先级：代码 kwargs > `st.secrets` > 数据源自身配置

### 4.12 主题与自定义 CSS

```python
import streamlit as st

st.markdown("""
<style>
[data-testid="stMain"] { max-width: 1200px; }
</style>
""", unsafe_allow_html=True)
```

> ⚠️ `unsafe_allow_html=True` 有 XSS 风险，只用于可信内容；DOM 选择器是内部实现，  
> 版本升级可能失效（1.66 起 `section[data-testid="stMain"]` 应去掉标签名）。  
> 能用 `[theme]` 配置解决的，不要写 CSS。

### 4.13 性能与工程实践清单

1. 所有 I/O 密集函数加 `@st.cache_data(ttl=...)`；资源型对象用 `@st.cache_resource`
2. 交互频繁但只需局部更新的区块用 `@st.fragment`
3. 多输入表单用 `st.form`，避免每敲一个字就全量重跑
4. 大数据集用 `st.dataframe`（虚拟化渲染），不要用 `st.table`（全量 DOM）
5. 上传大文件前调 `server.maxUploadSize`
6. 生产设 `client.showErrorDetails="none"`、`browser.gatherUsageStats=false`
7. 密钥放 `secrets.toml` / 环境变量，**永不入仓库**
8. 锁版本 `requirements.txt`，升级前先看 Release notes
9. 用 `AppTest` 给关键交互写回归测试（见 §6.1）
10. ⚠️ 不要把 Service Account、API Key 写进脚本，也不要依赖 `python app.py` 直接运行（会缺运行时上下文）

---

## 5. 可运行案例

> 每个案例保存为独立 `.py` 文件后，用 `streamlit run <文件名>.py` 运行；  
> 除标注外均**不依赖外网**，数据用 numpy / pandas 本地生成。

### 案例 1 · 最小应用（Hello + 第一个交互）

```python
# hello_app.py
import streamlit as st

st.set_page_config(page_title="Hello", page_icon="🎈")
st.title("我的第一个 Streamlit 应用")
st.write("Hello world")

name = st.text_input("你的名字", value="World")
x = st.slider("选一个数", 0, 100, 25)
st.write(f"{name}，{x} 的平方是 {x * x}")

if st.checkbox("显示示例图表"):
    st.line_chart([1, 3, 2, 5, 4, 7, 6])
```

```bash
streamlit run hello_app.py
```

**要点**：组件即变量；勾选 checkbox 会触发整脚本重跑，但 `x` 的值由组件状态保留。

---

### 案例 2 · CSV 数据探索看板（缓存 + 上传 + 筛选 + 下载）

```python
# csv_dashboard.py
import io
import numpy as np
import pandas as pd
import streamlit as st

st.set_page_config(page_title="CSV 探索看板", layout="wide")
st.title("CSV 数据探索看板")

@st.cache_data(show_spinner="正在读取数据...", max_size="200MB")
def read_csv(file_bytes: bytes) -> pd.DataFrame:
    return pd.read_csv(io.BytesIO(file_bytes))

@st.cache_data(ttl=600)
def demo_data(seed: int = 42) -> pd.DataFrame:
    rng = np.random.default_rng(seed)
    dates = pd.date_range("2026-01-01", periods=180, freq="D")
    return pd.DataFrame({
        "日期": dates,
        "地区": rng.choice(["华东", "华南", "华北", "西南"], len(dates)),
        "销售额": rng.normal(12000, 2500, len(dates)).round(2),
        "订单数": rng.integers(50, 300, len(dates)),
    })

uploaded = st.file_uploader("上传 CSV（不上传则用内置示例数据）", type=["csv"])
df = read_csv(uploaded.getvalue()) if uploaded else demo_data()
st.caption(f"数据规模：{len(df):,} 行 × {len(df.columns)} 列")

num_cols = df.select_dtypes(include="number").columns.tolist()
with st.sidebar:
    st.header("筛选")
    cat_col = st.selectbox("分组列", ["<不分组>"] + df.columns.tolist())
    num_col = st.selectbox("数值列", num_cols) if num_cols else None

c1, c2, c3 = st.columns(3)
c1.metric("行数", f"{len(df):,}")
if num_col:
    c2.metric(f"{num_col} 均值", f"{df[num_col].mean():,.2f}")
    c3.metric(f"{num_col} 最大", f"{df[num_col].max():,.2f}")

tab1, tab2, tab3 = st.tabs(["数据预览", "图表", "导出"])
with tab1:
    st.dataframe(df, use_container_width=True, hide_index=True)
with tab2:
    if num_col:
        st.subheader("趋势")
        st.line_chart(df[[num_col]].head(200))
        if cat_col != "<不分组>":
            st.subheader(f"按 {cat_col} 汇总")
            st.bar_chart(df.groupby(cat_col)[num_col].mean())
    else:
        st.info("数据中没有数值列，无法绘图。")
with tab3:
    st.download_button(
        "导出为 CSV",
        df.to_csv(index=False).encode("utf-8-sig"),
        "result.csv",
        "text/csv",
    )
```

**要点**：`@st.cache_data` 让上传后的解析只做一次；`ttl` 控制示例数据新鲜度；  
`utf-8-sig` 保证导出的 CSV 在 Excel 里打开中文不乱码。

---

### 案例 3 · Session State 与回调（计数器 + 表单）

```python
# counter_app.py
import datetime
import streamlit as st

st.title("计数器：Session State 与回调")

if "count" not in st.session_state:
    st.session_state.count = 0
    st.session_state.last_updated = "尚未更新"

def add(sign: int):
    st.session_state.count += sign * st.session_state.step
    st.session_state.last_updated = datetime.datetime.now().strftime("%H:%M:%S")

def reset():
    st.session_state.count = 0
    st.session_state.last_updated = datetime.datetime.now().strftime("%H:%M:%S")

st.number_input("步长", value=1, step=1, key="step")
c1, c2, c3 = st.columns(3)
c1.button("加", on_click=add, args=(1,))
c2.button("减", on_click=add, args=(-1,))
c3.button("清零", on_click=reset)
st.metric("当前计数", st.session_state.count)
st.caption(f"最后更新：{st.session_state.last_updated}")

st.divider()
st.subheader("表单：攒够输入再重跑")

with st.form("profile", clear_on_submit=True):
    user = st.text_input("姓名", required=True)
    dept = st.selectbox("部门", ["技术", "产品", "运营"])
    submitted = st.form_submit_button("提交")
if submitted:
    st.success(f"已登记：{user} / {dept}")
```

**要点**：普通变量每次交互都重置，只有 `st.session_state` 能跨 rerun；  
回调在脚本主体之前执行；表单内的输入不会逐次触发重跑。

---

### 案例 4 · Fragment 局部刷新（实时指标）

```python
# live_app.py
import time
import numpy as np
import streamlit as st

st.set_page_config(page_title="局部刷新", layout="wide")
st.title("Fragment 局部刷新示例")

@st.fragment(run_every="3s")
def live_metrics():
    rng = np.random.default_rng(int(time.time()) // 3)
    c1, c2, c3 = st.columns(3)
    c1.metric("在线人数", f"{int(1000 + rng.normal(0, 30))}",
              delta=f"{int(rng.normal(0, 8))}")
    c2.metric("QPS", f"{rng.uniform(200, 260):.1f}")
    c3.metric("刷新时间", time.strftime("%H:%M:%S"))
    st.line_chart(rng.random(20))

with st.sidebar:
    operator = st.text_input("操作人", value="demo")

live_metrics()
st.caption(f"操作人：{operator}｜上方卡片每 3 秒单独刷新，不会清空左侧输入框")
```

**要点**：`run_every` 的刷新只在 fragment 内发生，整脚本不重跑；  
如果改成不用 fragment，左侧输入框每 3 秒会被打断一次。

---

### 案例 5 · 多页应用（st.navigation + 分组 + 登录态）

先建目录与文件：

```none
multipage/
├── streamlit_app.py
└── reports/
    ├── overview.py
    └── detail.py
```

`streamlit_app.py`：

```python
import streamlit as st

st.set_page_config(page_title="报表平台", layout="wide")

def login():
    if st.button("登录"):
        st.session_state.logged_in = True
        st.rerun()

def logout():
    st.write("已登录")
    if st.button("退出"):
        st.session_state.logged_in = False
        st.rerun()

if "logged_in" not in st.session_state:
    st.session_state.logged_in = False

overview = st.Page("reports/overview.py", title="总览", icon=":material/dashboard:", default=True)
detail = st.Page("reports/detail.py", title="明细", icon=":material/table_rows:", help="逐行数据")

if st.session_state.logged_in:
    pg = st.navigation({"报表": [overview, detail], "账号": [st.Page(logout, title="退出")]})
else:
    pg = st.navigation([st.Page(login, title="登录")])
pg.run()
```

`reports/overview.py`：

```python
import numpy as np
import streamlit as st

st.header("总览")
st.metric("本月订单", "12,480", delta="+8%")
st.line_chart(np.random.default_rng(7).random(30))
```

`reports/detail.py`：

```python
import numpy as np
import pandas as pd
import streamlit as st

st.header("明细")
st.dataframe(pd.DataFrame(np.random.default_rng(3).random((50, 4)),
                          columns=["A", "B", "C", "D"]))
```

```bash
cd multipage && streamlit run streamlit_app.py
```

**要点**：`st.Page` 既接受文件路径也接受函数；`pg.run()` 缺了页面不会执行；  
按登录态动态改变 `st.navigation` 的页面列表即可做权限控制。

---

### 案例 6 · SQLite 连接 + secrets.toml

```bash
pip install "streamlit[sql]"
mkdir .streamlit
```

`.streamlit/secrets.toml`：

```toml
[connections.pets_db]
url = "sqlite:///pets.db"
```

`db_app.py`：

```python
import streamlit as st
from sqlalchemy import text

conn = st.connection("pets_db", type="sql")

with conn.session as s:
    s.execute(text("CREATE TABLE IF NOT EXISTS pets (name TEXT, kind TEXT);"))
    s.execute(text("DELETE FROM pets;"))
    for name, kind in {"旺财": "狗", "咪咪": "猫", "小白": "兔"}.items():
        s.execute(text("INSERT INTO pets VALUES (:n, :k);"),
                  params=dict(n=name, k=kind))
    s.commit()

st.title("SQLite 连接示例")
st.dataframe(conn.query("SELECT * FROM pets", ttl=60))

with st.form("add_pet"):
    name = st.text_input("名字", required=True)
    kind = st.selectbox("种类", ["狗", "猫", "兔"])
    if st.form_submit_button("新增"):
        with conn.session as s:
            s.execute(text("INSERT INTO pets VALUES (:n, :k);"),
                      params=dict(n=name, k=kind))
            s.commit()
        conn.query.clear()          # 让查询结果缓存失效
        st.rerun()
```

**要点**：`conn.query()` 默认用 `st.cache_data` **无限期缓存**，写操作后必须清缓存或设 `ttl`；  
⚠️ 记得把 `.streamlit/secrets.toml` 加入 `.gitignore`。


### 案例 8 · AppTest 自动化测试

目录：

```none
myproject/
├── app.py
└── tests/
    └── test_app.py
```

`app.py`：

```python
import streamlit as st

st.session_state.beans = st.session_state.get("beans", 0)
st.title("Bean counter")
addend = st.number_input("Beans to add", 0, 10)
if st.button("Add"):
    st.session_state.beans += addend
st.markdown(f"Beans counted: {st.session_state.beans}")
```

`tests/test_app.py`：

```python
from streamlit.testing.v1 import AppTest

def test_increment_and_add():
    at = AppTest.from_file("../app.py").run()
    at.number_input[0].increment().run()
    at.button[0].click().run()
    assert at.markdown[0].value == "Beans counted: 1"

def test_selectbox_defaults():
    at = AppTest.from_string(
        'import streamlit as st; st.selectbox("A", [1, 2, 3], None)'
    ).run()
    assert at.selectbox[0].value is None
    assert at.selectbox[0].options == ["1", "2", "3"]
```

```bash
pip install pytest
cd myproject
pytest tests/
```

**要点**：每次模拟交互后都要显式 `.run()`；`AppTest.from_file()` 的相对路径以**调用它的 Python 文件**为基准，  
不是 `pytest` 的执行目录；1.67 起 AppTest 支持 `st.data_editor`、`st.chat_input` 文件上传、  
设置 `st.user` / `st.context`。

---

## 6. 测试与部署

### 6.1 本地测试命令汇总

```bash
pip install pytest
pytest tests/                       # 跑 AppTest 用例
streamlit cache clear               # 缓存导致行为异常时先清
python -m py_compile app.py         # 只做语法检查，不启动服务
```

### 6.2 Streamlit Community Cloud

```none
your-repo/
├── streamlit_app.py       # 入口文件（必填，部署时指定）
├── requirements.txt       # Python 依赖（必填）
├── .streamlit/
│   └── config.toml        # 可选
└── pages/                 # 可选
```

流程：代码推 GitHub → 在 Community Cloud 控制台点 **Create app** →  
选仓库 / 分支 / 入口文件 → 在 Secrets 管理界面粘贴 `secrets.toml` 内容 → **Deploy**。

> Community Cloud **不保证本地文件持久化**，SQLite 文件可能被清理；生产请用外部数据库。

### 6.3 Docker

`Dockerfile`：

```dockerfile
FROM python:3.13-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8501
HEALTHCHECK --interval=30s --timeout=5s CMD \
  python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8501/_stcore/health')" || exit 1

CMD ["streamlit", "run", "streamlit_app.py", \
     "--server.port=8501", \
     "--server.address=0.0.0.0", \
     "--server.headless=true"]
```

```bash
docker build -t my-streamlit-app .
docker run -d --name st-app -p 8501:8501 \
  -v "%cd%/.streamlit:/app/.streamlit" my-streamlit-app   # Windows CMD 传入 secrets
docker logs -f st-app
docker stop st-app && docker rm st-app
```

> 容器内务必 `--server.headless=true --server.address=0.0.0.0`，否则外部访问不到；  
> 源码放在挂载卷且文件变更检测失效时，加 `--server.fileWatcherType=poll`。

### 6.4 上线检查清单

- [ ] `requirements.txt` 锁定 `streamlit==1.67.0` 及全部依赖
- [ ] `client.showErrorDetails="none"`，避免堆栈泄漏
- [ ] `secrets.toml` 未入仓库，凭据走环境变量 / Secrets 管理
- [ ] `server.cookieSecret` 设为固定值
- [ ] 反向代理放行 WebSocket，配置 `server.baseUrlPath` 与 `browser.serverAddress`
- [ ] 大文件上传调 `server.maxUploadSize` / `server.maxMessageSize`
- [ ] 所有外部数据读取都设了 `ttl`
- [ ] 关键交互有 AppTest 回归用例

---

## 7. 排错 FAQ

| 现象                                                         | 原因                                                                     | 解决                                                                                               |
| ---------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `streamlit: command not found`                             | `Scripts` 目录不在 PATH（**本机实测**：装在 user-site 的 `...\Python313\Scripts`）   | 用 `python -m streamlit ...`；或把该目录加进 PATH；或用绝对路径调 `streamlit.exe`                                 |
| `ModuleNotFoundError: No module named 'typing_extensions'` | 多解释器混用，当前 Python 加载了别的环境的包（**本机实测**：内置 Python 缺该依赖，系统 Python 有 4.16.0） | `python -m pip install typing_extensions`；更根本的是统一用 `C:\Program Files\Python313\python.exe` 安装和运行 |
| `Port 8501 is already in use`                              | 端口占用                                                                   | 查 `Get-NetTCPConnection -LocalPort 8501` 后结束进程，或换 `--server.port=8600`                           |
| PowerShell 激活 venv 报「禁止运行脚本」                               | 执行策略限制                                                                 | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`，或改用 CMD 的 `activate.bat`                   |
| 改了代码页面没更新                                                  | `runOnSave=false` 且未点 Rerun                                            | 界面勾选 "Always rerun"，或 `--server.runOnSave=true`                                                  |
| 交互后变量总是回到初始值                                               | 整脚本重跑，普通变量会重置                                                          | 用 `st.session_state` 或给组件加 `key`                                                                 |
| `StreamlitAPIException` 设置组件状态                             | 试图用 Session State 反向给 button / file_uploader / data_editor 赋值          | 这些组件只能通过用户交互改变                                                                                   |
| 缓存数据不更新                                                    | `st.cache_data` 命中旧结果                                                  | 加 `ttl`、调 `st.cache_data.clear()` 或 `streamlit cache clear`                                      |
| 上传大文件失败                                                    | 默认上限 200MB                                                             | `--server.maxUploadSize=500`（同时看 `maxMessageSize`）                                               |
| `secrets.toml` 报 `FileNotFoundError`                       | 文件不存在或放到错误目录                                                           | 确认在 `$CWD/.streamlit/` 或入口文件目录；新建后需**重启服务**                                                      |
| 页面一直 "Connecting..."                                       | 反代未转发 WebSocket                                                        | Nginx 加 `proxy_set_header Upgrade` / `Connection "upgrade"`                                      |
| 中文 CSV 在 Excel 里乱码                                         | 导出编码无 BOM                                                              | `df.to_csv(index=False).encode("utf-8-sig")`                                                     |
| `python app.py` 跑不出界面                                      | 缺少 Streamlit 运行时上下文                                                    | 必须用 `streamlit run app.py`（或 1.67 的 `st.App().run()` 启动器写法）                                      |
| 配置改了不生效                                                    | 服务端配置只在启动期读取                                                           | `server.port` 等需重启；主题/client 配置下一次 rerun 生效                                                      |

---

## 8. 版本演进与废弃 API

| 版本                        | 关键变化                                                                                                                                                                                                                                                            |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1.64.0**（2026-09-15）    | 新增 `st.echarts_chart`；支持 app 内 `async/await`；缓存装饰器支持 async；移除 `mapbox.token` 配置项（改用 `MAPBOX_API_KEY`）                                                                                                                                                           |
| **1.65.0**（2026-10-02）    | `alt` 无障碍参数覆盖多数图表/媒体；`on_change="ignore"` 扩展到更多组件；`st.dialog` 支持左右抽屉 `position`；新增 `theme.dataframeHeaderTextColor`                                                                                                                                             |
| **1.66.0**（2026-10-14）    | ⚠️ **Python 3.10 停止支持，最低 3.11**；支持 Python 3.15；`on_change="ignore"` 覆盖全部 stateful widget；`httptools` 改为可选（`streamlit[performance]`）；新增 `theme.paddingTop` / `paddingBottom`                                                                                     |
| **1.67.0**（2026-11-05，当前） | 新增 `st.grid` 响应式网格；`st.cache_data(max_size=...)` 与 `server.maxCacheDataSize`；部分 widget 新增 `required=`；`st.dialog(width=720)` 像素宽度；`st.Page(help=)`；`st.selectbox(icon=)`；实验性 `server.enableAgentApi`（Agent / MCP 访问应用）；`runner.connectionDefaultTTL`；默认主题换成偏暖配色 |

**老教程常见写法修正**：

| 老写法                                  | 现在应该写                                   |
| ------------------------------------ | --------------------------------------- |
| `@st.cache`                          | `@st.cache_data` / `@st.cache_resource` |
| `st.experimental_rerun()`            | `st.rerun()`                            |
| `st.experimental_get_query_params()` | `st.query_params`                       |
| `st.experimental_fragment()`         | `@st.fragment`                          |
| `st.experimental_connection()`       | `st.connection()`                       |
| `st.beta_*` / `st.experimental_memo` | 已移除                                     |
| `use_container_width=True`           | 大部分组件仍兼容，新代码推荐 `width="stretch"`        |
| `pages/` 目录自动多页                      | 推荐 `st.Page` + `st.navigation`          |

---

## 9. 官方资源

| 资源            | 链接                                                                              |
| ------------- | ------------------------------------------------------------------------------- |
| 文档首页          | <https://docs.streamlit.io>                                                     |
| 安装指南          | <https://docs.streamlit.io/get-started/installation>                            |
| 核心概念          | <https://docs.streamlit.io/get-started/fundamentals/main-concepts>              |
| API 参考        | <https://docs.streamlit.io/develop/api-reference>                               |
| CLI 命令        | <https://docs.streamlit.io/develop/api-reference/cli>                           |
| 配置项全集         | <https://docs.streamlit.io/develop/api-reference/configuration/config.toml>     |
| 配置优先级说明       | <https://docs.streamlit.io/develop/concepts/configuration/options>              |
| 缓存            | <https://docs.streamlit.io/develop/concepts/architecture/caching>               |
| Session State | <https://docs.streamlit.io/develop/concepts/architecture/session-state>         |
| Fragment      | <https://docs.streamlit.io/develop/concepts/architecture/fragments>             |
| 多页应用          | <https://docs.streamlit.io/develop/concepts/multipage-apps/page-and-navigation> |
| 密钥管理          | <https://docs.streamlit.io/develop/concepts/connections/secrets-management>     |
| AppTest       | <https://docs.streamlit.io/develop/concepts/app-testing/get-started>            |
| Release notes | <https://docs.streamlit.io/develop/quick-reference/release-notes>               |
| 社区论坛          | <https://discuss.streamlit.io>                                                  |

---

> 整理时间：2026-11-09 ｜ 核验环境：Windows 11 / Python 3.13.14 / Streamlit 1.67.0  
> 版本相关的内容以 `streamlit version` 与 `streamlit config show` 的实际输出为准。
