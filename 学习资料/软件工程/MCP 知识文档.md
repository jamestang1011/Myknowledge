# MCP 知识文档

> **MCP（Model Context Protocol，模型上下文协议）** 是由 Anthropic 开源的一个开放协议，用于在大语言模型（LLM）应用与外部数据源、工具之间建立标准化的连接。
>
> 一句话理解：**MCP 之于 AI 应用，就像 USB-C 之于电子设备——用一个统一的接口，把各种外部能力"插"到模型上。**

- 整理日期：2026-12-01
- 资料来源：MCP 官方网站 `modelcontextprotocol.io` 的规范（Specification）与文档（Docs）
- 协议基准版本：**2026-07-28**（当前版本 Current）
- 官方仓库：<https://github.com/modelcontextprotocol>

---

## 目录

1. [MCP 是什么](#一mcp-是什么)
2. [发展历史与版本演进](#二发展历史与版本演进)
3. [整体架构](#三整体架构)
4. [核心概念：原语（Primitives）](#四核心概念原语primitives)
5. [数据层协议](#五数据层协议)
6. [传输层](#六传输层)
7. [扩展能力](#七扩展能力)
8. [安全与信任](#八安全与信任)
9. [SDK 与生态](#九sdk-与生态)
10. [典型应用与上手路径](#十典型应用与上手路径)
11. [常见误区与 FAQ](#十一常见误区与-faq)
12. [参考资源](#十二参考资源)

---

## 一、MCP 是什么

### 1.1 定义

MCP 是一个**开放协议**，它标准化了 LLM 应用与外部世界之间的通信方式，使应用能够：

- **共享上下文信息**给语言模型（如文件内容、数据库记录、API 响应）；
- **向 AI 系统暴露工具与能力**（如调用函数、写文件、发消息）；
- **构建可组合的集成与工作流**（一个应用可同时接入多个数据源与工具）。

协议本身使用 **JSON-RPC 2.0** 作为消息格式，定义了客户端与服务端之间如何发现能力、交换数据、执行操作。

### 1.2 它解决什么问题

在没有 MCP 之前，每个 AI 应用（如聊天客户端、IDE、Agent）要接入每个外部系统（如 GitHub、数据库、文件系统），都需要**各自写一套定制集成**，形成 "M × N" 的重复开发问题：

```text
   M 个 AI 应用  ×  N 个外部系统  =  M×N 套集成代码
```

MCP 通过定义一个**通用协议**，把这个复杂度降为 "M + N"：

- 外部系统只需实现一次 **MCP Server**；
- AI 应用只需实现一个 **MCP Client**；
- 双方通过统一协议对话，任意组合即可互通。

### 1.3 设计灵感：LSP

MCP 借鉴了 **LSP（Language Server Protocol，语言服务器协议）** 的思想。LSP 标准化了"编程语言支持"在各类开发工具中的接入方式；MCP 则以同样思路，标准化了"上下文与工具"在各类 AI 应用中的接入方式。

### 1.4 关键特性速览

| 特性 | 说明 |
| --- | --- |
| 开放标准 | 公开规范、开放治理，任何人可实现 Client / Server |
| 基于 JSON-RPC 2.0 | 消息格式标准化，类型安全，跨语言 |
| 能力协商 | 客户端与服务端声明各自支持的能力与版本 |
| 无状态（2026-07-28 起） | 每个请求自包含版本与能力元数据，服务端可独立处理 |
| 可组合 | 一个 Host 可同时连接多个 Server，能力自由组合 |
| 安全优先 | 强调用户同意、数据隐私、工具调用审计 |

---

## 二、发展历史与版本演进

### 2.1 发展脉络

- **2024 年 11 月**：Anthropic 开源发布 MCP 首个版本（对应规范版本 `2024-11-05`），最初用于让 Claude Desktop 连接本地数据源。
- 随后生态快速扩张：官方 SDK 覆盖多语言，主流 IDE 与 AI 客户端陆续支持，社区涌现大量 MCP Server。
- 协议持续迭代，当前版本为 **2026-07-28**，并引入了一系列重要架构演进（详见下文）。

### 2.2 规范版本演进

MCP 使用 `YYYY-MM-DD` 格式的**字符串版本号**，表示最后一次发生**不向后兼容变更**的日期。只要变更保持向后兼容，版本号就不会递增。

| 版本 | 状态 | 说明 |
| --- | --- | --- |
| `2024-11-05` | Final | 首个正式版本 |
| `2025-03-26` | Final | 引入基于 OAuth 的授权框架等 |
| `2025-06-18` | Final | 工具注解、JSON Schema 能力增强等 |
| `2025-11-25` | Final | 采用"握手式初始化"（initialize）协议的最后一个版本 |
| `2026-07-28` | **Current** | 重构为**无状态 per-request 模型**，引入 `server/discover`；弃用 Roots / Sampling / Logging |

### 2.3 版本状态说明

- **Draft（草案）**：进行中的规范，尚不适合用于生产。
- **Current（当前）**：当前协议版本，可安全使用，仍可能接收向后兼容的改进。
- **Final（最终）**：过往已完成的规范，不再变更。

### 2.4 2026-07-28 的重大变化

这是理解当前 MCP 的关键分水岭：

1. **从有状态到无状态**：早期版本依赖 `initialize` 握手在连接上建立会话状态；新版本改为**每个请求携带版本与能力元数据**，服务端不再依赖连接状态。
2. **发现机制变更**：引入强制方法 `server/discover`，客户端可通过一次请求获取服务端支持的版本、能力与身份；调用它是可选的。
3. **弃用三项能力**：Roots、Sampling、Logging 自该版本起弃用（详见第四章）。
4. **扩展体系**：引入 Tasks、Skills over MCP、MCP Apps 等可选扩展（详见第七章）。

> 与实现握手式协议的版本（`2025-11-25` 及更早）互操作时，需参考官方规范中的"向后兼容"章节。

---

## 三、整体架构

### 3.1 三类参与者

MCP 采用 **客户端—服务端架构**，包含三类角色：

| 角色 | 定义 | 示例 |
| --- | --- | --- |
| **Host（宿主）** | AI 应用程序，协调并管理一个或多个 MCP Client | Claude Code、Claude Desktop、VS Code |
| **Client（客户端）** | 维护与某个 Server 的连接，为 Host 获取上下文 | Host 内部为每个 Server 创建一个 Client |
| **Server（服务端）** | 通过标准化协议向 Client 提供上下文与能力的程序 | 文件系统、数据库、GitHub、Slack、日历 Server |

**连接关系**：一个 Host 可连接一个或多个 Server；Host 通过为每个 Server 创建一个 Client 来建立连接；每个 Client 与其 Server 保持**专用连接**。

```text
                    ┌─────────────────────────────────────┐
                    │              MCP Host               │
                    │        (AI 应用，如 Claude)         │
                    └──────────────┬──────────────────────┘
                                   │  创建并管理多个 Client
              ┌────────────────────┼────────────────────┐
              │                    │                    │
        ┌─────▼─────┐        ┌─────▼─────┐        ┌─────▼─────┐
        │ MCP Client│        │ MCP Client│        │ MCP Client│
        └─────┬─────┘        └─────┬─────┘        └─────┬─────┘
              │ 专用连接            │ 专用连接            │ 专用连接
        ┌─────▼─────┐        ┌─────▼─────┐        ┌─────▼─────┐
        │ MCP Server│        │ MCP Server│        │ MCP Server│
        │ (本地/远程)│        │ (本地/远程)│        │ (本地/远程)│
        └───────────┘        └───────────┘        └───────────┘
              │                    │                    │
        文件系统/工具          数据库/API           第三方服务
```

### 3.2 两层架构

协议分为两层，职责清晰分离：

| 层级 | 职责 | 核心内容 |
| --- | --- | --- |
| **数据层（Data Layer）** | 定义 Client 与 Server 之间的 JSON-RPC 协议、消息结构与语义 | 发现、版本/能力声明、Server/Client 原语、通知、进度跟踪、取消、错误处理 |
| **传输层（Transport Layer）** | 定义通信通道、连接建立、消息分帧与授权 | stdio、Streamable HTTP（含可选 SSE） |

数据层是**内层**，传输层是**外层**。传输层对上层屏蔽具体的通信细节，因此**相同的 JSON-RPC 2.0 消息可以在不同传输方式上运行**。

```text
  ┌───────────────────────────────────────────────────────────┐
  │                      传输层 Transport                     │
  │         stdio  /  Streamable HTTP  (含可选 SSE)          │
  │  ┌─────────────────────────────────────────────────────┐  │
  │  │                  数据层 Data                        │  │
  │  │   JSON-RPC 2.0 · 发现 · 能力协商 · 原语 · 通知      │  │
  │  └─────────────────────────────────────────────────────┘  │
  └───────────────────────────────────────────────────────────┘
```

### 3.3 无状态性与发现

**MCP 是无状态协议**：每个请求都在 `_meta` 字段中携带协议版本与相关能力，服务端可独立处理每个请求，无需从先前请求推断上下文。

- 客户端应在 `_meta` 中声明：
  - `io.modelcontextprotocol/protocolVersion`
  - `io.modelcontextprotocol/clientInfo`
  - `io.modelcontextprotocol/clientCapabilities`
- 服务端通过**强制方法** `server/discover` 声明其支持的版本、能力与身份；客户端可在发送其他请求前调用它，但调用是可选的，且响应通常可缓存。
- 若服务端不支持请求的版本，返回 `UnsupportedProtocolVersionError`，其中列出支持的版本，客户端据此重试或向用户报错。

> 注意：一个开放的 stdio 进程不等于一个"会话"；客户端可能在同一连接上交错发送不相关的请求，服务端不得把连接/进程身份当作会话连续性的依据。需要跨请求保持的状态必须通过客户端每次显式传递的标识符来引用。

---

## 四、核心概念：原语（Primitives）

原语是 MCP 中最重要的概念，定义了客户端与服务端之间可以互相提供什么。

### 4.1 服务端原语（Server Features）

| 原语 | 说明 | 示例 | 控制方 |
| --- | --- | --- | --- |
| **Tools（工具）** | 模型可调用的可执行函数，用于执行动作 | 搜索航班、发送消息、写文件、API 请求 | 模型（Model-controlled） |
| **Resources（资源）** | 提供上下文信息的只读数据源 | 文件内容、数据库记录、API 响应、Git 历史 | 应用（Application-controlled） |
| **Prompts（提示词）** | 可复用的交互模板，用于引导模型 | 系统提示词、few-shot 示例、斜杠命令 | 用户（User-controlled） |

这是一种"控制层级"的划分：

- **Prompts — 用户控制**：用户主动选择调用的交互式模板（如斜杠命令、菜单项）。
- **Resources — 应用控制**：由客户端附加和管理的上下文数据（如文件内容、Git 历史）。
- **Tools — 模型控制**：暴露给 LLM、由模型决定是否调用的函数（如 API POST 请求、文件写入）。

#### Tools（工具）

工具是带有类型化输入/输出的接口，MCP 使用 **JSON Schema** 进行校验。每个工具执行单一操作，输入输出定义清晰；执行前可能需要用户同意。

```json
{
  "name": "searchFlights",
  "description": "Search for available flights",
  "inputSchema": {
    "type": "object",
    "properties": {
      "origin": { "type": "string", "description": "Departure city" },
      "destination": { "type": "string", "description": "Arrival city" },
      "date": { "type": "string", "format": "date", "description": "Travel date" }
    },
    "required": ["origin", "destination", "date"]
  }
}
```

相关方法：`tools/list`（发现工具）、`tools/call`（执行工具）。

#### Resources（资源）

资源以唯一 **URI** 标识（如 `file:///path/to/document.md`），并声明 MIME 类型。支持两种发现模式：

- **直接资源（Direct Resources）**：固定 URI，指向特定数据。例如 `calendar://events/2024`。
- **资源模板（Resource Templates）**：带参数的动态 URI，支持灵活查询。例如 `travel://activities/{city}/{category}`。

相关方法：`resources/list`（列出资源）、`resources/templates/list`（发现模板）、`resources/read`（读取内容）、`resources/subscribe`（订阅变更）。

#### Prompts（提示词）

预先定义的模板或指令，用于引导语言模型交互。相关方法：`prompts/list`、`prompts/get`。

### 4.2 客户端原语（Client Features）

| 原语 | 说明 | 方法 |
| --- | --- | --- |
| **Elicitation（征询）** | 允许服务端向用户请求额外信息或确认操作，通过"多轮往返请求"模式传递 | `elicitation/create` |

Elicitation 让 Server 作者能构建更丰富的交互：当 Server 需要更多信息或需要用户确认某个动作时，可以主动发起请求。

### 4.3 已弃用的能力（自 2026-07-28 起）

以下能力在协议版本 `2026-07-28` 中被标记为 **Deprecated（弃用）**，新实现应使用替代方案：

| 已弃用能力 | 原属方 | 替代方案 |
| --- | --- | --- |
| **Roots** | Client | 通过工具参数、资源 URI 或服务端配置传递目录/文件 |
| **Sampling** | Client | 直接集成 LLM provider API（协议不再定义通过客户端请求补全的替代方案） |
| **Logging** | Server | stdio 服务端写入 `stderr`，或使用 OpenTelemetry |

> 弃用能力仍保留在规范中至少十二个月（特殊加速移除例外至少九十天），并提供迁移路径，之后才可能在未来版本中被移除。

---

## 五、数据层协议

### 5.1 消息格式

数据层基于 **JSON-RPC 2.0**，支持：

- 请求（Request）、响应（Response）、通知（Notification，无 `id`、不期望响应）；
- 错误报告、进度跟踪、取消操作；
- 每个请求通过 `_meta` 携带版本与能力元数据。

Schema 使用 **JSON Schema** 校验：

- 默认方言为 **JSON Schema 2020-12**（未指定 `$schema` 时）；
- 实现必须至少支持 2020-12，并应按声明的方言校验；
- 不得自动解引用指向网络 URI 的 `$ref`（默认禁用，可选择开启并配合主机白名单、超时、大小限制等安全措施）。

### 5.2 发现流程示例

**发现请求（Discover Request）**：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "server/discover",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": { "name": "example-client", "version": "1.0.0" },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

**发现响应（Discover Response）** 返回：`supportedVersions`、`capabilities`、`serverInfo`。

### 5.3 能力协商

能力协商不再依赖会话状态握手，而是通过**每个请求的 `_meta`** 与 **`server/discover` 响应**完成：

- 客户端在 `_meta` 中声明协议版本、身份与能力（如 `"elicitation": {}` 表示支持征询）。
- 服务端在发现响应中声明能力（如 `"tools": {"listChanged": true}` 表示支持工具及 `toolsListChanged` 订阅过滤）。
- 目的：确定双方支持的版本与原语、判断是否支持实时通知、避免调用不支持的操作。

### 5.4 通知与订阅

协议支持**实时通知**，用于在工具列表变化等场景动态更新：

- 通知以 JSON-RPC 2.0 通知消息发送（无 `id`，不期望响应）。
- 变更通知是 **opt-in（选择加入）**：客户端打开一个长连接的 `subscriptions/listen` 流，声明关心的通知类型；服务端在该流上投递匹配的通知。
- 服务端以 `notifications/subscriptions/acknowledged` 确认，并返回 `subscriptionId`。
- 例如工具列表变化时，服务端发送 `notifications/tools/list_changed`，客户端收到后通常重新调用 `tools/list` 刷新工具注册表。
- 通知是 **best effort（尽力而为）**：跨传输重连时不保证每条都送达，因此客户端仍应通过轮询保持数据新鲜。

### 5.5 一次完整交互的数据层流程

1. Host 建立连接，为每个 Server 创建 Client；
2. 选择并建立传输（本地多为 stdio，远程多为 Streamable HTTP）；
3. 每个请求携带 `_meta`（版本、身份、能力）；
4. （可选）Client 发送 `server/discover`，缓存服务端能力；
5. Client 通过 `tools/list` 发现工具，提供给模型；
6. 模型决定调用工具后，Client 通过 `tools/call` 执行，Server 返回结果（可含 text、image、audio、resource_link、embedded resource 等类型）；
7. （可选）Client 订阅通知，接收变更并刷新。

---

## 六、传输层

MCP 支持**两种传输机制**：

### 6.1 Stdio（标准输入输出）

- 使用标准输入/输出流，在同一台机器上的本地进程间直接通信。
- 适合**本地 MCP Server**：无网络开销，性能最佳。
- 通常服务**单个** MCP Client。
- 注意：STDIO 服务端**绝不能**用 `println()` 等方式向 stdout 写日志，否则会破坏 JSON-RPC 消息；日志应写 `stderr`。

### 6.2 Streamable HTTP

- 使用 HTTP POST 传递 client-to-server 消息，可结合 **Server-Sent Events（SSE）** 实现流式能力。
- 适合**远程 Server**：通常服务**多个** Client。
- 支持 bearer tokens、API keys、自定义请求头等认证方式；推荐使用 **OAuth** 获取认证 token。
- 协议版本同时通过 `MCP-Protocol-Version` 请求头传递。

### 6.3 关于 SSE

**SSE 不是单独的第三种传输机制**，而是 Streamable HTTP 中可选的流式能力，用于服务端向客户端持续传递流式消息（如长连接的通知流）。

| 传输方式 | 适用环境 | 服务 Client 数 | 认证 |
| --- | --- | --- | --- |
| stdio | 本地进程 | 通常 1 个 | 从环境变量获取凭证（不遵循 HTTP 授权规范） |
| Streamable HTTP | 本地/远程 | 通常多个 | 遵循授权框架，推荐 OAuth |

---

## 七、扩展能力

除核心协议外，MCP 定义了可选的**扩展（Extensions）**，提供模块化、专业化或实验性的功能。扩展总是**选择加入（opt-in）**，需要客户端与服务端双方显式支持，并通过能力协商启用。

| 扩展 | 说明 |
| --- | --- |
| **Tasks** | 异步执行长时运行的操作，支持轮询、中途输入与持久化句柄（durable handle） |
| **Skills over MCP** | 通过 MCP 发现并消费结构化、丰富的 Agent 工作流指令 |
| **MCP Apps** | 在对话中内联渲染交互式 UI 元素（图表、表单、视频播放器等） |

---

## 八、安全与信任

MCP 通过任意数据访问和代码执行路径提供强大能力，随之而来的是重要的安全与信任考量，所有实现者都必须认真对待。

### 8.1 核心原则

**用户同意与控制（User Consent and Control）**

- 用户必须明确同意并理解所有数据访问与操作；
- 用户必须保留对"共享哪些数据、执行哪些动作"的控制权；
- 实现者应提供清晰的 UI 供用户审查和授权活动。

**数据隐私（Data Privacy）**

- Host 在向 Server 暴露用户数据前必须获得明确同意；
- 未经用户同意，Host 不得将资源数据传送到其他地方；
- 用户数据应受适当访问控制保护。

**工具安全（Tool Safety）**

- 工具代表任意代码执行，必须谨慎对待；
- 工具行为的描述（如注解）应视为**不可信**，除非来自可信 Server；
- Host 在调用任何工具前必须获得用户明确同意；
- 用户应在授权前理解每个工具的作用。

### 8.2 实现建议

虽然 MCP 本身无法在协议层面强制这些安全原则，但实现者应当：

- 在应用中构建健壮的同意与授权流程；
- 提供清晰的安全影响文档；
- 实施适当的访问控制与数据保护；
- 遵循集成中的安全最佳实践；
- 在设计功能时考虑隐私影响。

---

## 九、SDK 与生态

### 9.1 官方 SDK

官方提供多语言 SDK，按**功能完备度、协议支持度与维护承诺**分为三个层级（Tier）：

| SDK | 仓库 | 层级 |
| --- | --- | --- |
| TypeScript | `modelcontextprotocol/typescript-sdk` | Tier 1 |
| Python | `modelcontextprotocol/python-sdk` | Tier 1 |
| C# | `modelcontextprotocol/csharp-sdk` | Tier 1 |
| Go | `modelcontextprotocol/go-sdk` | Tier 1 |
| Rust | `modelcontextprotocol/rust-sdk` | Tier 1 |
| Ruby | `modelcontextprotocol/ruby-sdk` | Tier 1 |
| Java | `modelcontextprotocol/java-sdk` | Tier 2 |
| Swift | `modelcontextprotocol/swift-sdk` | Tier 3 |
| PHP | `modelcontextprotocol/php-sdk` | Tier 3 |
| Kotlin | `modelcontextprotocol/kotlin-sdk` | Tier 3 |

> Tier 1 通常为功能最完整、维护最积极的 SDK；各 SDK 按自己的节奏采纳新协议版本，使用前请查阅对应 SDK 文档确认其支持的版本。

### 9.2 所有 SDK 的通用能力

- 创建暴露 tools、resources、prompts 的 MCP Server；
- 构建可连接任意 MCP Server 的 MCP Client；
- 支持本地与远程传输协议；
- 协议合规且类型安全。

### 9.3 生态现状

- **客户端/Host**：Claude Desktop、Claude Code、VS Code 等主流 AI 应用与 IDE 已支持。
- **Server**：覆盖文件系统、数据库、GitHub、Slack、日历、浏览器自动化等大量场景。
- **框架集成**：如 Spring AI 提供 MCP Boot Starter（`spring-ai-starter-mcp-client` 等），可快速构建 Java/Kotlin 的 MCP 应用。

---

## 十、典型应用与上手路径

### 10.1 典型场景

假设一个"旅行规划"AI 应用接入 MCP：

- **Tools**：`searchFlights`（搜索航班）、`createCalendarEvent`（在日历占位）、`sendEmail`（发送通知邮件）；
- **Resources**：`calendar://events/2024`（用户日程）、`file:///Documents/Travel/passport.pdf`（旅行证件）；
- **Prompts**："Plan a vacation"（规划假期）、"Summarize my meetings"（总结会议）的模板。

模型通过 `tools/list` 发现工具，读取资源获取上下文，再按提示词模板组织交互，完成端到端任务。

### 10.2 上手路径

**构建 Server**：

1. 选择一门语言的官方 SDK（如 Python / TypeScript）；
2. 定义要暴露的 tools / resources / prompts；
3. 选择传输方式：本地用 stdio，远程用 Streamable HTTP；
4. 运行并用 Host（如 Claude Desktop）测试。

**构建 Client**：

1. 使用 SDK 创建 Client 并连接到目标 Server；
2. 调用 `server/discover`（可选）获取能力；
3. 列出并调用工具、读取资源；
4. 处理用户同意、错误与通知。

### 10.3 Host 配置示例

在 Claude Desktop 中，MCP Server 通常配置在配置文件的 `mcpServers` 键下（ macOS 路径示例：`~/Library/Application Support/Claude/claude_desktop_config.json`）：

```json
{
  "mcpServers": {
    "weather": {
      "command": "python",
      "args": ["/path/to/weather_server.py"]
    }
  }
}
```

> 提示：至少配置一个可正常工作的 Server，MCP 相关 UI 元素才会出现在客户端中。

### 10.4 开发注意事项

- **STDIO Server 禁止向 stdout 写日志**：这会破坏 JSON-RPC 消息，日志应写 `stderr`；HTTP Server 的标准输出日志则无此问题。
- **协议版本兼容**：注意所用 SDK 支持的协议版本；与握手式旧版本（`2025-11-25` 及更早）互操作需参考向后兼容说明。
- **安全**：为工具调用设计明确的用户确认流程，谨慎处理来自不可信 Server 的工具描述。

---

## 十一、常见误区与 FAQ

**Q1：MCP 是一个模型或 API 吗？**
不是。MCP 是一个**通信协议**，规定了 AI 应用与外部能力之间"如何对话"，它本身不提供模型，也不规定应用如何使用 LLM 或管理上下文。

**Q2：SSE 是一种独立的传输方式吗？**
不是。当前规范中传输方式只有 **stdio** 和 **Streamable HTTP** 两种；SSE 是 Streamable HTTP 中可选的流式能力。

**Q3：MCP 还需要 `initialize` 握手吗？**
在 `2026-07-28` 及以后版本中，协议改为**无状态 per-request 模型**，能力协商通过 `_meta` 与 `server/discover` 完成，不再依赖握手建立会话状态。`2025-11-25` 及更早版本仍使用握手式初始化。

**Q4：Sampling / Roots / Logging 还能用吗？**
它们在 `2026-07-28` 中已被**弃用**，仍保留在规范中一段时间并提供迁移路径。新实现应使用文中第四章列出的替代方案。

**Q5：一个 Host 能连接多个 Server 吗？**
可以。Host 会为每个 Server 创建一个专用 Client；各 Server 的能力可自由组合。

**Q6：工具调用安全吗？**
工具代表任意代码执行。协议要求 Host 在调用前获得用户明确同意，并应提供审查与授权 UI；来自不可信 Server 的工具描述应视为不可信。

---

## 十二、参考资源

- MCP 官网：<https://modelcontextprotocol.io>
- 当前规范（2026-07-28）：<https://modelcontextprotocol.io/specification/2026-07-28>
- 架构概览：<https://modelcontextprotocol.io/docs/learn/architecture>
- Server 概念：<https://modelcontextprotocol.io/docs/learn/server-concepts>
- 版本管理：<https://modelcontextprotocol.io/specification/versioning>
- 官方 SDK：<https://modelcontextprotocol.io/docs/sdk>
- 快速开始（构建 Server）：<https://modelcontextprotocol.io/quickstart>
- GitHub 组织：<https://github.com/modelcontextprotocol>
- 凭证/接口（如接入 IMA 等平台）：<https://ima.qq.com/agent-interface>

---

> **免责说明**：本文档基于整理日期（2026-12-01）时的官方文档编写，协议细节以官方最新规范为准。文中"当前版本"等时效性表述会随协议演进而变化，使用前请核对官方文档。
