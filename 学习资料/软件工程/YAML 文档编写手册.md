# YAML / YML 文档编写手册

> **规范基线**：YAML **1.2.2**（现行规范）｜同时覆盖仍广泛使用的 **YAML 1.1**（PyYAML、Ansible、部分 CI 解析器）  
> **适用环境**：Windows 11（VS Code / Git Bash / PowerShell）为主，命令跨平台通用  
> **核验说明**：本手册所有解析结论均在 **Windows 11 / Python 3.13.14** 上实测：**PyYAML 6.0.3**（YAML 1.1）、**ruamel.yaml 0.19.1**（YAML 1.2）、**yamllint 1.38.0**；全部 18 个 YAML 示例均通过语法校验（见 §10.3）  
> **约定**：标注 ⚠️ 的是高频坑点；代码块内一律使用英文半角引号；本机核验用库装在临时目录，未改动系统环境  
> **官方规范**：<https://yaml.org/spec/1.2.2/> ｜ **在线校验**：<https://www.yamllint.com>

---

## 目录

| 章节 | 内容 |
| --- | --- |
| [0](#0-一分钟速查) | 一分钟速查表 |
| [1](#1-认识-yaml) | 是什么、.yml 与 .yaml、版本差异、最小文件 |
| [2](#2-六条铁律) | 写之前必须记住的六条规则 |
| [3](#3-基本语法) | 映射、序列、嵌套、流式写法、注释、多文档 |
| [4](#4-标量类型与引号) | 三种字符串写法、必须加引号的场合、null / 数字 / 日期、显式标签 |
| [5](#5-多行文本块标量) | `\|` `>` 与 chomping 指示符 `+` `-` |
| [6](#6-锚点别名与合并键) | `&` `*` `<<` 复用配置，覆盖顺序与兼容性 |
| [7](#7-类型自动推断11-vs-12-实测对照-) | ★ 两版解析器逐项实测对照（最容易出错的一节） |
| [8](#8-高频坑点-top-20) | ★ 20 个真实坑与正确写法 |
| [9](#9-常见场景模板) | Compose / GitHub Actions / Kubernetes / Ansible / 应用配置 |
| [10](#10-校验与工具链) | 三层校验法、命令行工具、可运行校验脚本、编辑器、CI |
| [11](#11-团队编写规范) | 可直接落地的协作约定 |
| [12](#12-排错-faq) | 报错原文 → 原因 → 解决 |
| [13](#13-速查表) | 一页纸速查 |
| [14](#14-参考资源) | 规范与工具链接 |

---

## 0. 一分钟速查

| 想做什么 | 怎么写 |
| --- | --- |
| 键值对 | `key: value`（冒号后**必须**有空格） |
| 列表 | `- item`（短横线后**必须**有空格） |
| 嵌套 | 用 2 个空格缩进，**禁止 Tab** |
| 注释 | `# 注释`（`#` 前要有空格） |
| 字符串 | `"文本"` 或 `'文本'`；拿不准就加引号 |
| 多行文本 | `key: \|`（保留换行）/ `key: >`（折叠成空格） |
| 空值 | `key: null` 或 `key:`；空字符串要写 `key: ""` |
| 布尔 | 只用 `true` / `false`，**不要**写 `yes/no/on/off` |
| 数字 | `42`、`3.14`、`0x1F`；版本号一律 `"1.10"` |
| 复用配置 | `&anchor` 定义、`*anchor` 引用、`<<: *anchor` 合并 |
| 多份文档 | 用 `---` 分隔，用 `...` 结束 |
| 强制当字符串 | `key: !!str 123` 或直接加引号 |
| 快速校验 | `python -c "import yaml;yaml.safe_load(open('a.yml',encoding='utf-8'))"` |
| 风格检查 | `yamllint -d relaxed a.yml` |
| 语义检查 | `docker compose config` / `kubectl apply --dry-run=client -f x.yml` |

---

## 1. 认识 YAML

### 1.1 是什么

YAML（*YAML Ain't Markup Language*）是一种**面向人类可读**的数据序列化格式，用缩进表达层级，用来写配置文件、清单、工作流、数据交换文件。从 1.2 起它是 JSON 的超集（合法 JSON 通常也是合法 YAML），但没有 JSON 的花括号和引号负担。

典型用途：Docker Compose、GitHub Actions / GitLab CI、Kubernetes 清单、Ansible Playbook、OpenAPI、Spring / Django / 各类应用配置、`.pre-commit-config.yaml`、`.yamllint.yml`。

### 1.2 `.yml` 与 `.yaml`

两者**完全等价**，没有格式差异，只是扩展名不同。

| 扩展名 | 常见场景 |
| --- | --- |
| `.yml` | Docker Compose `docker-compose.yml`、GitHub Actions、Ansible、CI 配置（历史习惯） |
| `.yaml` | Kubernetes 清单、OpenAPI、较新的官方文档与工具默认 |

> 建议：**同一项目内统一一种**，不要混用。优先跟随生态惯例（`docker-compose.yml` / `action.yml` / `deployment.yaml`）。

### 1.3 版本差异（很重要）

| 版本 | 状态 | 主要使用者 | 关键差别 |
| --- | --- | --- | --- |
| YAML **1.1**（2005） | 旧规范，仍大量存在 | PyYAML、Ansible、Ruby Psych、部分 CI | `yes/no/on/off` 是布尔；`0777` 是八进制；`1:20` 是六十进制；支持合并键 `<<` |
| YAML **1.2 / 1.2.2**（2009/2021） | 现行规范 | ruamel.yaml、Go yaml.v3、js-yaml、GitHub Actions、K8s 生态 | 布尔只有 `true/false`；八进制写 `0o777`；`1e3` 是浮点；合并键**不在规范内**（但多数实现仍兼容） |

⚠️ **同一份文件，不同工具可能读出不同类型**。这是 YAML 绝大多数"玄学问题"的根源，详见 §7。写法原则：**不依赖自动类型推断，字符串一律显式加引号**。

### 1.4 最小可用文件

```yaml
# config.yml
name: "demo"
port: 8080
enabled: true
tags:
  - "web"
  - "prod"
```

等价 JSON：`{"name":"demo","port":8080,"enabled":true,"tags":["web","prod"]}`。

---

## 2. 六条铁律

1. **只用空格缩进，禁止 Tab**。实测：`a:\n\tb: 1` → `ScannerError: while scanning for the next token`。Tab 只能出现在引号内的字符串内容里。
2. **冒号后必须有空格、短横线后必须有空格**。`key:value` 整体是一个字符串；`-a` 也是一个普通字符串（实测 `'list': '-a'`），不会成为列表项。
3. **同一层级缩进必须一致**，建议全项目统一 2 空格。缩进量本身不规定，但不能这一层 2 格、下一层 3 格再跳回 2 格。
4. **拿不准就加引号**。凡含 `: `、` #`，或以 `{`、`[`、`*`、`&`、`!`、`%`、`@`、`#`、`|`、`>`、反引号等保留字符开头，或看起来像数字 / 布尔 / 日期 / 版本号的值，一律用引号。
5. **键必须唯一**。规范要求映射键唯一，但 PyYAML 等默认**静默取最后一个**（实测 `a: 1` + `a: 2` → `{'a': 2}`），不会报错 —— 必须靠 lint 检出。
6. **UTF-8 无 BOM、LF 换行、文件末尾留一个空行**。CRLF 解析器能接受（实测通过），BOM PyYAML 也能容忍，但 yamllint / 部分 Go 工具会报错或产生脏键名。

---

## 3. 基本语法

### 3.1 映射（map / 对象）

```yaml
name: "demo"
port: 8080
database:
  host: "127.0.0.1"
  port: 3306
```

键可以是中文、数字、带空格的字符串；含 `: ` 或 `#` 的键必须加引号：`"a: b": 1`（实测可正常解析）。

### 3.2 序列（seq / 数组）

```yaml
fruits:
  - "apple"
  - "banana"
  - "cherry"

# 序列项是映射
users:
  - name: "张三"
    role: "admin"
  - name: "李四"
    role: "viewer"
```

### 3.3 序列缩进的两种合法写法

```yaml
# 写法 A：缩进（推荐，缩进关系更直观）
list_a:
  - "a"
  - "b"

# 写法 B：与父键对齐（YAML 允许，yamllint 用 indent-sequences: consistent 约束）
list_b:
- "a"
- "b"
```

> 两者解析结果相同（实测 `{'list': ['a','b']}`）。⚠️ 同一文件内不要混用，团队选一种写进规范。

### 3.4 流式（flow）写法

```yaml
ports: [80, 443]
labels: {app: "web", env: "prod"}
matrix: [[1, 2], [3, 4]]
nested: [a, b, {x: 1}]
```

适合短列表；⚠️ flow 内逗号、花括号语义严格，多行复杂结构请改用块式写法。实测 `k: [a, b, {x: 1}]` → `{'k': ['a', 'b', {'x': 1}]}`。

### 3.5 注释

```yaml
# 整行注释
app: "demo"          # 行尾注释（# 前至少一个空格）
url: "https://a.com/#anchor"   # URL 里的 # 在引号内，不是注释
ref: value#suffix              # 实测：# 前无空格 → 整体是字符串 "value#suffix"
```

- 注释不参与解析，`tag resolution must not consider comments`（规范 §3.3）。
- ⚠️ `#` 前**没有**空格时不是注释开始，这是 `foo: bar#baz` 意外保留 `#baz` 的原因。
- 注释写给"为什么"，不要复述键名；临时关闭的配置用注释而不是删掉。

### 3.6 文档标记与多文档

```yaml
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: "a"
...
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: "b"
...
```

- `---`：开始一个新文档（最初用于分隔指令与内容）。
- `...`：结束文档但**不**开始新文档，常用于流式传输（K8s 清单里通常省略）。
- 单文档文件开头的 `---` 可省略；Kubernetes 多资源清单用 `---` 分隔。
- ⚠️ 多文档必须用 `yaml.safe_load_all()` / `loadAll()` 读取；用 `safe_load()` 会报  
  `ComposerError: expected a single document in the stream`（实测）。
- 文档指令：`%YAML 1.2`、`%TAG !e! tag:example.com,2026:` 写在 `---` 之前，日常配置很少用。

### 3.7 复杂键（了解即可）

YAML 允许用 `? key` 显式声明复杂键（如一个列表作为键），但映射到 Python/JS 的普通对象时会因"键不可哈希"失败（实测报 `ConstructorError: while constructing a mapping`）。**业务配置文件里不要使用**。

---

## 4. 标量、类型与引号

### 4.1 三种字符串写法

| 写法 | 示例 | 结果 | 说明 |
| --- | --- | --- | --- |
| 无引号（plain） | `name: demo` | `"demo"` | 最简洁，但**受自动类型推断影响** |
| 单引号 | `name: 'a\nb'` | `a\nb`（字面反斜杠 n） | 完全原样，只有 `''` 表示单个 `'` |
| 双引号 | `name: "a\nb"` | `a` + 换行 + `b` | 支持 `\n \t \" \\ \u4E2D` 等转义 |

```yaml
single: 'it''s ok'          # it's ok
double: "line1\nline2"      # 两行
plain: hello world          # hello world（空格无需引号）
escaped: "路径 C:\\temp"    # 路径 C:\temp
```

> 建议：**默认双引号**，需要大量反斜杠（正则、Windows 路径）时用单引号，纯标识符（键名、简单枚举）可不加引号。

### 4.2 必须加引号的场合（均为实测）

| 场景 | 错误写法 | 正确写法 |
| --- | --- | --- |
| 值里含 `: ` | `k: a: b` → 报 `mapping values are not allowed here` | `k: "a: b"` |
| 以特殊字符开头 | `k: @user` → `ScannerError`；`k: *x` → 未定义别名 | `k: "@user"` / `k: "*x"` |
| 模板 / 表达式 | `cmd: {{ name }}` → `ConstructorError` | `cmd: "{{ name }}"` |
| 版本号、编号 | `version: 1.10` → 浮点 `1.1` | `version: "1.10"` |
| 端口、时间比值 | `p: 22:22` → 整数 `1342` | `p: "22:22"` |
| 看起来像布尔 | `country: NO` → `False` | `country: "NO"` |
| 看起来像日期 | `date: 2026-11-10` → `datetime.date` 对象 | `date: "2026-11-10"` |
| 密码 / 密钥 | `pwd: 012345` → 八进制整数 | `pwd: "012345"` |
| 空字符串 | `k:` → `None` | `k: ""` |

`http://a.com/#x` 这类 URL **不加引号也能通过**（实测，因为冒号后不是空格、`#` 前无空格），但统一加引号更省心，也能避免将来改动时踩坑。

### 4.3 null、布尔、数字、日期

```yaml
# null：四种写法等价；键后留空也是 null
a: null
b: ~
c:
d: "null"       # 这是字符串，注意区分

# 布尔：只用 true / false（YAML 1.2 只认这两个及大小写变体）
debug: true
verbose: false

# 数字
int: 42
negative: -7
hex: 0x1F        # 31
octal: 0o17      # YAML 1.2 里是 15；⚠️ PyYAML 1.1 里是字符串
float: 3.14
exp: 1.0e+3
inf: .inf
nan: .nan

# 日期：多数实现自动转 date/datetime 对象（规范 core schema 本身不含 timestamp）
created: 2026-11-10
```

⚠️ `key:` = `null`，不是空字符串，也不是"忘记填值"。需要区分"未设置 / 空串"时，显式写 `null` 或 `""`。

### 4.4 显式类型标签

```yaml
str_version: !!str 1.10      # "1.10"（实测 !!str 123 → "123"）
str_bool: !!str true         # "true"
int_str: !!int "42"          # 42
bool_str: !!bool "true"      # True
float_str: !!float "3.14"    # 3.14
```

常用标签：`!!str` `!!int` `!!float` `!!bool` `!!null` `!!seq` `!!map` `!!binary` `!!timestamp` `!!set` `!!omap`。

⚠️ **自定义标签**（CloudFormation 的 `!Ref`、Ansible 的 `!vault` 等）需要对应解析器注册构造器：实测 `k: !mytag value` 用 `safe_load()` 会报  
`ConstructorError: could not determine a constructor for the tag '!mytag'`。这类文件必须用其官方工具校验，通用 lint 会误报。

---

## 5. 多行文本（块标量）

```yaml
script: |
  #!/bin/bash
  set -e
  echo "hello"
  echo "world"

description: >
  这是一段很长的说明，
  换行会被折叠成空格，
  适合写描述性文字。

no_trailing_newline: |-
  最后没有多余的换行

keep_blank_lines: |+
  保留末尾所有空行


indented: |2
    前两格空格会被保留为内容
  这一行决定基础缩进
```

### 5.1 样式与 chomping 对照（实测结果）

| 指示符 | 含义 | 实测 |
| --- | --- | --- |
| `\|` | 保留换行，末尾留 1 个换行 | `a\nb\n` |
| `\|-` | 保留换行，**去掉**末尾换行 | `a` |
| `\|+` | 保留换行与**全部**末尾空行 | `a\n\n\n` |
| `>` | 折叠换行成空格，末尾留 1 个换行 | `a b\n` |
| `>-` | 折叠且去掉末尾换行 | `a b\nc`（空行保留为分段） |
| `>+` | 折叠且保留全部末尾空行 | — |
| `\|2` / `>2` | 显式指定缩进量（相对父级） | 内容前的空格被保留 |

折叠规则（`>`）：连续非空行之间换行 → 空格；**空行**视为段落分隔（保留换行）；比基础缩进更深的行保留原样换行。

典型用途：`run: |`（CI 脚本）、SQL 语句、Nginx / Shell 配置、多行描述、内嵌证书。

⚠️ 块标量内容**必须比父键缩进更深**；内容里的 Tab 会引入难以察觉的空白问题。

---

## 6. 锚点、别名与合并键

```yaml
defaults: &defaults
  retries: 3
  timeout: 30
  headers:
    X-App: "demo"

staging:
  <<: *defaults
  timeout: 60        # 覆盖继承来的 30

production:
  <<: *defaults
  retries: 5
```

- `&name` 定义锚点，`*name` 引用（**同一份文档内**有效）。
- `<<: *name` 合并映射；可写 `<<: [*a, *b]` 按数组顺序合并，先出现的优先。
- **覆盖顺序**：本节点显式写的字段优先于被合并的值。实测 `child: {<<: *b, x: 9}` 且 `base.x = 1` → `child.x = 9`。
- 实测 `base: &b {x: 1}` + `child: {<<: *b, y: 2}` → `{'x': 1, 'y': 2}`。

⚠️ 三点注意：

1. **合并键是 YAML 1.1 的遗留特性，1.2.2 规范里没有**。PyYAML / ruamel.yaml 支持，但换解析器（尤其新兴工具）前要验证。
2. **锚点不能跨 `---` 文档边界**，跨文档引用报 `found undefined alias`。
3. 别名是**同一对象引用**而非深拷贝，某些实现里修改别名会影响原值；循环自引用会让简单程序死循环。
4. 可读性优先：超过 2 层继承就别用锚点了，重复几行比"猜配置从哪来"更划算。

---

## 7. 类型自动推断：1.1 vs 1.2 实测对照 ★

> **核验环境**：Windows 11 / Python 3.13.14 / PyYAML 6.0.3（实现 1.1）/ ruamel.yaml 0.19.1（`YAML(typ='safe', pure=True)`，实现 1.2）。  
> 下表是 `yaml.safe_load()` 后的**真实 Python 类型**，不是推测。

| 输入（不加引号） | PyYAML 1.1 | ruamel.yaml 1.2 | 结论 / 建议 |
| --- | --- | --- | --- |
| `yes` / `Yes` / `YES` | `True` | `'yes'` | ⚠️ 一律写 `true` / `false`，或加引号 |
| `no` / `NO` | `False` | `'no'` | ⚠️ **"挪威问题"**：国家代码 `NO` 被读成 `False` |
| `on` / `off` | `True` / `False` | `'on'` / `'off'` | ⚠️ GitHub Actions 的 `on:` 用 PyYAML 读会变成 `True` 键 |
| `y` / `n` | `'y'` / `'n'` | `'y'` / `'n'` | PyYAML 实测保留字符串，但**其他 1.1 实现可能是布尔**，仍应加引号 |
| `true` / `True` / `TRUE` | `True` | `True` | 两版一致，最安全 |
| `null` / `Null` / `~` / 空值 | `None` | `None` | 两版一致 |
| `0777` | `511`（八进制） | `777` | ⚠️ 权限、编号必须加引号 |
| `0o777` | `'0o777'`（字符串） | `511` | ⚠️ 八进制前缀只有 1.2 认 |
| `010` / `007` | `8` / `7` | `10` / `7` | ⚠️ 前导零编号必须加引号 |
| `0x1F` | `31` | `31` | 两版一致 |
| `1:20` | `80`（六十进制） | `'1:20'` | ⚠️ 端口映射 `22:22` → `1342`、`12:00` → `720` |
| `22:22` | `1342` | `'22:22'` | ⚠️ 典型端口写法事故 |
| `1e3` | `'1e3'`（字符串） | `1000.0` | ⚠️ 科学计数法跨版本不一致 |
| `1.0e3` | `'1.0e3'`（字符串） | `1000.0` | ⚠️ PyYAML 1.1 要写 `1.0e+3` 才是浮点 |
| `1.0e+3` | `1000.0` | `1000.0` | 需要浮点时用这种带小数点与正负号的写法 |
| `1.10` | `1.1` | `1.1` | ⚠️ 版本号 `"1.10"` ≠ `1.10` |
| `3.8` | `3.8` (float) | `3.8` (float) | Compose 里 `version: "3.8"` 要引号 |
| `1_000` | `1000` | `1000` | 两版一致（下划线分隔） |
| `.inf` / `.nan` | `inf` / `nan` | `inf` / `nan` | 两版一致 |
| `2026-11-10` | `datetime.date` | `datetime.date` | ⚠️ 两版实现都自动转日期；要字符串必须加引号 |
| `2026-11-10 12:00:00` | `datetime.datetime` | `datetime.datetime` | 同上 |
| `v1.10` | `'v1.10'` | `'v1.10'` | 加字母前缀可规避，但不如直接加引号 |

> **一句话结论**：`true/false`、纯整数、纯小数可以裸写；**其余一切"看起来像某种类型"的字符串，全部加引号**。  
> 规范 1.2 的 Core Schema 本身不含日期类型，但 PyYAML 与 ruamel.yaml 都会把 ISO 日期转成日期对象（实测），所以这条不能靠"我用的是 1.2 解析器"来豁免。

---

## 8. 高频坑点 Top 20

| # | 现象 | 原因 | 正确做法 |
| --- | --- | --- | --- |
| 1 | `on:` 读出来是 `True` | YAML 1.1 把 `on` 当布尔 | GitHub Actions 里照写 `on:`（其解析器是 1.2）；**用 PyYAML 处理时**记住键是 `True` |
| 2 | 国家代码 `NO` 变 `False` | 同上（Norway Problem） | `country: "NO"` |
| 3 | `version: 1.10` 变 `1.1` | 浮点解析 | `version: "1.10"` |
| 4 | 端口 `22:22` 变 `1342` | 1.1 六十进制 | `ports: - "22:22"` |
| 5 | `0777` 变 `511` | 1.1 前导零八进制 | `mode: "0777"` |
| 6 | `1e3` 有时是字符串 | 1.1/1.2 规则不同 | 写 `1.0e+3` 或加引号 |
| 7 | 日期字符串变 `date` 对象 | 实现自动推断 | `date: "2026-11-10"` |
| 8 | 缩进报错 `ScannerError` | 用了 Tab | 编辑器设置 "Insert Spaces"，全文件替换 Tab |
| 9 | `key:value` 没生效 | 冒号后缺空格，整体是字符串 | `key: value` |
| 10 | `-item` 不是列表项 | 短横线后缺空格 | `- item` |
| 11 | `k: a: b` 报错 | 未加引号的值里出现 `: ` | `k: "a: b"` |
| 12 | `cmd: {{ var }}` 报错 | `{` 开头被当 flow 映射 | `cmd: "{{ var }}"` |
| 13 | 注释没生效 / 内容被截断 | `#` 前有无空格决定是不是注释 | 行尾注释前加空格，内容里的 `#` 放进引号 |
| 14 | 改了配置没效果 | 重复键，后者静默覆盖前者 | 用 yamllint / 严格解析器查重 |
| 15 | `key:` 拿到 `None` 而不是空串 | 空值 = null | `key: ""` |
| 16 | 中文乱码 / 键名带 `\ufeff` | 文件编码或 BOM | 统一 UTF-8 无 BOM |
| 17 | 别名报 `found undefined alias` | 锚点未定义或跨 `---` 文档 | 锚点与引用放同一文档 |
| 18 | `safe_load` 报 `expected a single document` | 文件里有多个 `---` | 改用 `safe_load_all()` |
| 19 | `ConstructorError: could not determine a constructor` | 自定义标签 `!Ref` / `!vault` | 用对应平台的解析器或注册构造器 |
| 20 | 合并在某些工具里失效 | `<<` 不属于 1.2 规范 | 少用合并键；跨工具前验证 |

---

## 9. 常见场景模板

> 以下模板均可直接复制修改；已通过 `yaml.safe_load` / `safe_load_all` 语法校验。  
> ⚠️ 语法正确 ≠ 语义正确，仍要用对应平台的工具做语义校验（见 §10.2）。

### 9.1 Docker Compose（`docker-compose.yml`）

```yaml
services:
  web:
    image: nginx:1.27
    container_name: my-web
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      TZ: Asia/Shanghai
      DEBUG: "false"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    depends_on:
      - db
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:-changeme}
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

要点：端口映射加引号；`DEBUG: "false"` 加引号保证是字符串；环境变量 `${VAR:-default}` 是 Compose 自己的插值语法，YAML 层只是普通字符串。  
⚠️ Compose V2 起顶层 `version:` 已废弃，新文件不要再写。校验：`docker compose config`。

### 9.2 GitHub Actions（`.github/workflows/ci.yml`）

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.13"

      - name: Lint YAML
        run: |
          python -m pip install yamllint
          yamllint -d relaxed .

      - name: Only on push
        if: ${{ github.event_name == 'push' }}
        run: echo "pushed"
```

要点：**文件里就写 `on:`**，GitHub 自身按 1.2 解析，是正确的官方写法；只是用 PyYAML 读取时该键会变成 `True`。`python-version: "3.13"` 必须加引号，否则是浮点数。多行脚本用 `run: |`。校验：`actionlint`。

### 9.3 Kubernetes 清单（多文档）

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo
  labels:
    app: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo
  template:
    metadata:
      labels:
        app: demo
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            limits:
              cpu: "500m"
              memory: "256Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: demo
spec:
  type: ClusterIP
  selector:
    app: demo
  ports:
    - port: 80
      targetPort: 80
```

要点：`---` 分隔多个资源；资源量 `cpu: "500m"` 必须引号；读取用 `safe_load_all()` / `kubectl apply --dry-run=client -f file.yaml`。

### 9.4 Ansible Playbook

```yaml
- name: 部署 Web 服务
  hosts: webservers
  become: true
  vars:
    app_port: 8080
    app_env: "prod"
  tasks:
    - name: 安装 nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: 下发配置
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: 重启 nginx

  handlers:
    - name: 重启 nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

要点：顶层是**序列**（以 `- name:` 开头），不是映射；Ansible 基于 YAML 1.1，布尔统一写 `true/false` 而非 `yes/no`；Jinja 表达式 `{{ var }}` 必须加引号。校验：`ansible-playbook --syntax-check play.yml`。

### 9.5 应用配置（`config.yml`）

```yaml
app:
  name: "demo-service"
  version: "1.10"
  debug: false
  timezone: "Asia/Shanghai"
  log_level: "info"

database:
  host: "127.0.0.1"
  port: 3306
  user: "${DB_USER}"
  password: "${DB_PASSWORD}"
  pool:
    min: 2
    max: 20

features:
  - "export_csv"
  - "dark_mode"
```

要点：版本号、IP、含 `${...}` 的值都加引号（`$` 开头虽可裸写，但引号能避免模板引擎差异）；密钥不要写明文，用环境变量或密钥管理。

---

## 10. 校验与工具链

### 10.1 三层校验法

| 层次 | 检查什么 | 工具 |
| --- | --- | --- |
| ① 语法 | 缩进、引号、标签能否解析 | `yaml.safe_load` / `js-yaml` / 在线 yamllint |
| ② 风格 | 行长、缩进、重复键、行尾空格、文档起始 | `yamllint` |
| ③ 语义 | 字段是否符合该平台的 schema | `docker compose config`、`actionlint`、`kubectl --dry-run`、`ansible --syntax-check` |

> ⚠️ 只做第 ① 层远远不够：重复键、类型推断错误、`on:` 变布尔都是**语法完全合法**的。

### 10.2 常用命令

```bash
# --- Python 快速校验（语法层）---
python -m pip install pyyaml ruamel.yaml yamllint
python -c "import yaml; print(yaml.safe_load(open('config.yml', encoding='utf-8')))"
python -c "import yaml,sys; list(yaml.safe_load_all(open('k8s.yaml',encoding='utf-8'))); print('OK')"

# --- yamllint（风格层，本机实测 1.38.0）---
yamllint -d relaxed config.yml          # 宽松规则，先跑这个
yamllint .                              # 用仓库里的 .yamllint.yml
yamllint -f parsable .                  # 适合 CI 解析的输出

# --- 平台语义校验 ---
docker compose config                   # Compose
actionlint                              # GitHub Actions
kubectl apply --dry-run=client -f k8s.yaml
ansible-playbook --syntax-check play.yml

# --- 其他生态 ---
npx js-yaml config.yml                  # Node.js 解析
yq eval '.services.web.image' docker-compose.yml    # mikefarah/yq 查询
```

> **本机实测提示**：这台机器同时存在 WorkBuddy 内置 Python 3.13.12 与系统 `C:\Program Files\Python313\python.exe`（3.13.14）。  
> 系统解释器默认**未安装** PyYAML / ruamel.yaml / yamllint；本手册核验时用 `pip install --target <临时目录>` + `PYTHONPATH` 临时加载，未改动系统环境。  
> ⚠️ 装库和执行校验**必须用同一个解释器**：`python -m pip install xxx` 之后用 `python -c "..."` 验证，否则会重现"装了却 import 不到"的问题（详见《Streamlit 参考手册》§1.6 的多解释器坑）。

### 10.3 可运行的批量校验脚本

保存为 `check_yaml.py`，把待校验文件作为参数传入；不传参数则扫描当前目录及子目录下的 `*.yml` / `*.yaml`。

```python
import sys
from pathlib import Path
import yaml  # pip install pyyaml


def check(path: Path) -> list[str]:
    try:
        text = path.read_text(encoding="utf-8-sig")  # 兼容带 BOM 的文件
        docs = list(yaml.safe_load_all(text))        # 兼容多文档
        if any(d is None for d in docs):
            return [f"{path}: 存在空文档"]
        return []
    except (yaml.YAMLError, OSError, UnicodeError) as e:
        return [f"{path}: {e}"]


if __name__ == "__main__":
    files = [Path(p) for p in sys.argv[1:]] or sorted(Path(".").rglob("*.y*ml"))
    errors = [msg for f in files for msg in check(f)]
    print("\n".join(errors) if errors else f"OK: {len(files)} 个文件通过语法校验")
    sys.exit(1 if errors else 0)
```

> 本手册中的全部 18 个 YAML 示例即用此脚本（多文档示例走 `safe_load_all`）逐块校验通过。  
> ⚠️ `safe_load` 系列**不会**拒绝重复键；需要严格查重可用 `ruamel.yaml` 的 `allow_duplicate_keys = False`，或用 yamllint。

### 10.4 团队级 `.yamllint.yml`

```yaml
extends: default

rules:
  line-length:
    max: 120
    level: warning
  indentation:
    spaces: 2
    indent-sequences: consistent
  document-start: disable
  truthy:
    check-keys: false
  comments:
    min-spaces-from-content: 1

ignore: |
  .venv/
  node_modules/
```

- `extends: default` 开箱即用；`relaxed` 更宽松。
- `truthy.check-keys: false`：允许 `on:` 这类键名不被当作布尔问题（对 GitHub Actions 友好），但**值**里的 `yes/no` 仍会被检查。
- `indent-sequences: consistent` 强制列表缩进风格统一（§3.3 的两种写法只能选一种）。

### 10.5 编辑器与 CI

| 环节 | 做法 |
| --- | --- |
| VS Code | 装 **YAML（Red Hat）** 插件；开启 `yaml.validate`、`yaml.format.enable`；配合 Schema Store 自动补全 Compose / GHA / K8s 字段 |
| 编辑器设置 | 关闭 "Indent Using Tabs"；显示空白字符；保存时去掉行尾空格；`.editorconfig` 里设 `indent_style = space` / `indent_size = 2` / `charset = utf-8` / `end_of_line = lf` |
| Git | `.gitattributes` 加 `*.yml text eol=lf`、`*.yaml text eol=lf` |
| 提交前 | `.pre-commit-config.yaml` 挂 `adrienverge/yamllint` 与 `check-yaml` 钩子 |
| CI | 一条 `yamllint -f parsable .` + 各平台语义校验命令，失败即阻断合并 |
| 密钥 | `.env` / `secrets` 文件加入 `.gitignore`，配置文件里只放 `${VAR}` 占位符 |

---

## 11. 团队编写规范

- [ ] 统一扩展名（`.yml` 或 `.yaml`）、统一 2 空格缩进、统一序列缩进风格
- [ ] UTF-8 无 BOM、LF、文件末尾保留一个换行
- [ ] 字符串默认加双引号；只用 `true/false` 表示布尔；`null` 显式写
- [ ] 版本号、端口、时间、编号、国家代码、密码一律加引号
- [ ] 键名遵循所属平台惯例（`snake_case` / `kebab-case`），同级键按字母或逻辑顺序排列
- [ ] 注释写"为什么"，不写"是什么"；每个逻辑段落一行注释分隔
- [ ] 不写重复键；不跨文档用锚点；合并键不超过 1 层
- [ ] 超过 200 行考虑拆分文件；敏感值用环境变量，永不入仓库
- [ ] 提交前跑三层校验：语法 → yamllint → 平台语义
- [ ] `.yamllint.yml`、`.editorconfig`、`.gitattributes` 随仓库提交，让规则可自动执行

---

## 12. 排错 FAQ

| 报错 / 现象 | 原因 | 解决 |
| --- | --- | --- |
| `ScannerError: while scanning for the next token ... '\t'` | 缩进了 Tab | 换成空格；编辑器开启显示空白字符 |
| `ScannerError: mapping values are not allowed here` | 值里出现未加引号的 `: ` | 给整个值加引号，或改用块标量 |
| `ScannerError: found character '@' that cannot start any token` | 值以保留字符开头 | 加引号 |
| `ParserError: while parsing a block mapping` | 缩进层级错乱 / 少写冒号 | 检查上一行的缩进与冒号 |
| `ComposerError: expected a single document in the stream` | 文件里有多个 `---` | 用 `safe_load_all()` / 对应 API |
| `ComposerError: found undefined alias 'x'` | 锚点未定义，或跨 `---` 引用 | 把锚点与别名放同一文档 |
| `ConstructorError: could not determine a constructor for the tag '!xxx'` | 自定义标签（CloudFormation / Ansible vault） | 用平台自带解析器，或注册构造器 |
| `ConstructorError: while constructing a mapping` | `{{ var }}` 被当 flow 映射 | 加引号 `"{{ var }}"` |
| 值变成 `True` / `1.1` / `date` 对象 | 类型自动推断 | 加引号，或用 `!!str` |
| 改了配置没生效、值总是后一个 | 重复键静默覆盖 | yamllint / ruamel 严格模式查重 |
| 中文乱码、键名带不可见字符 | 编码 / BOM | 另存为 UTF-8 无 BOM |
| `yamllint` 报 `truthy` 但文件在 GitHub Actions 里是对的 | 1.1 规则把 `on:` 判为布尔 | `.yamllint.yml` 设 `truthy.check-keys: false` |
| CI 里 `run` 脚本报"命令找不到" | 块标量缩进不足 / Tab 混入 | 用 `\|-` 并检查每行至少比 `run:` 深 2 格 |
| Compose 报端口格式错误 | 端口被解析成六十进制整数 | 端口映射加引号 `"8080:80"` |

---

## 13. 速查表

| 分类 | 写法 | 结果 / 说明 |
| --- | --- | --- |
| 对象 | `k: v` | 冒号后必须有空格 |
| 数组 | `- v` | 短横线后必须有空格 |
| 注释 | `# ...` | `#` 前需空格才生效 |
| 双引号 | `"a\nb"` | 支持转义 |
| 单引号 | `'it''s'` | 原样，`''` 转义 `'` |
| 保留换行 | `\|` / `\|-` / `\|+` | 末尾 1 个 / 0 个 / 全部换行 |
| 折叠换行 | `>` / `>-` / `>+` | 换行变空格，空行分段 |
| 空值 | `null` / `~` / 留空 | `None` |
| 空字符串 | `""` | `''` |
| 布尔 | `true` / `false` | 避免 `yes/no/on/off` |
| 整/浮点 | `42` / `3.14` / `1.0e+3` | 版本号别裸写 |
| 强制字符串 | `!!str 123` 或 `"123"` | 推荐后者 |
| 锚点 / 别名 | `&a` / `*a` | 同文档内有效 |
| 合并 | `<<: *a` | 本节点字段优先；1.2 规范外 |
| 文档开始 / 结束 | `---` / `...` | 多文档用 `safe_load_all` |
| 流式 | `[a, b]` / `{k: v}` | 短结构适用 |
| 校验 | `yamllint -d relaxed file.yml` | 风格 + 重复键 |

---

## 14. 参考资源

| 资源 | 链接 |
| --- | --- |
| YAML 1.2.2 规范（权威） | <https://yaml.org/spec/1.2.2/> |
| YAML 1.1 规范（对照旧行为） | <https://yaml.org/spec/1.1/> |
| YAML 官网 / 类型标签 | <https://yaml.org/> |
| 在线语法校验 | <https://www.yamllint.com> |
| yamllint 文档与规则 | <https://yamllint.readthedocs.io> |
| PyYAML 文档 | <https://pyyaml.org/wiki/PyYAMLDocumentation> |
| ruamel.yaml（YAML 1.2 + 保留注释） | <https://yaml.dev/doc/ruamel.yaml/> |
| mikefarah/yq | <https://github.com/mikefarah/yq> |
| actionlint（GitHub Actions） | <https://github.com/rhysd/actionlint> |
| Docker Compose 文件参考 | <https://docs.docker.com/reference/compose-file/> |
| GitHub Actions 工作流语法 | <https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax> |
| Ansible YAML 语法指南 | <https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html> |
| Kubernetes 对象清单 | <https://kubernetes.io/docs/concepts/overview/working-with-objects/> |

---

> 整理时间：2026-11-10 ｜ 核验环境：Windows 11 / Python 3.13.14 / PyYAML 6.0.3 / ruamel.yaml 0.19.1 / yamllint 1.38.0  
> 平台字段（Compose、Actions、K8s、Ansible）以各官方文档为准；类型推断行为以实际使用的解析器实测为准。  
> 同系列：《Git 命令手册.md》《Streamlit 参考手册.md》《Windows11-PowerShell-进程与端口命令清单.md》《WorkBuddy 新手入门指南与手册.md》
