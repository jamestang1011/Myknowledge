# Ollama 本地部署 DeepSeek-R1 配置指南

> 适用机器：联想 ThinkPad（机型 21HH0041US）／ Windows 11 Pro 26200
> 整理日期：2026-11-08

---

## 一、本机硬件实测

| 项目 | 实际值 | 对本地推理的影响 |
|---|---|---|
| CPU | 13th Gen Intel i7-1355U（10 物理核 / 12 逻辑核，低压 U 系列） | 无独显，推理全靠 CPU，速度是主要瓶颈 |
| 内存 | 16 GB（实测空闲仅 0.4 GB，页面文件当前 5.3 GB / 峰值 8.3 GB） | 硬门槛，直接决定能跑多大的模型 |
| 显卡 | Intel UHD Graphics（共享系统内存，无独立显存） | 基本不提供显存加速，等效纯 CPU 推理 |
| 磁盘 | C: 总 175 GB / 可用 72 GB；D: 总 150 GB / 可用 122 GB；E: 总 151 GB / 可用 78 GB | D 盘空间充足，适合存放模型 |

---

## 二、DeepSeek-R1 版本选择

各版本体积取自 Ollama 官方模型页（均为默认 Q4_K_M 量化）；内存占用为经验估算，实际随上下文长度浮动。

| 版本                 | 下载体积   | 运行内存占用（估算） | 本机可行性                            |
| ------------------ | ------ | ---------- | -------------------------------- |
| `deepseek-r1:1.5b` | 1.1 GB | 约 2 GB     | ✅ 轻松，速度快，适合轻量问答、摘要               |
| `deepseek-r1:7b`   | 4.7 GB | 约 6–7 GB   | ✅ **推荐主力**，需关闭大部分后台程序            |
| `deepseek-r1:8b`   | 5.2 GB | 约 7–8 GB   | ⚠️ 可跑，已接近 16 GB 上限，易触发页面文件导致明显变慢 |
| `deepseek-r1:14b`  | 9.0 GB | 约 11 GB+   | ❌ 内存装不下，靠页面文件换出后速度不可用            |
| `deepseek-r1:32b`  | 20 GB  | 约 24 GB+   | ❌ 不可行                            |
| `deepseek-r1:70b`  | 43 GB  | 约 50 GB+   | ❌ 不可行                            |
| `deepseek-r1:671b` | 404 GB | 约 450 GB+  | ❌ 不可行                            |

**结论：日常主力用 `deepseek-r1:7b`，追求响应速度用 `1.5b`。**

### 补充建议

- R1 是推理模型，回答前会输出大量思考过程。在 i7-1355U 上 7B/8B 预估 3–6 token/s，单个复杂问题完整跑完可能需要 1–3 分钟。
- 若目标只是部门内部知识问答，可考虑 `qwen2.5:7b-instruct` 这类非推理模型替代：同样 16 GB 能跑，响应快一个数量级，R1 的思维链对多数办公问答场景是负担而非收益。
- 想把 14B 跑顺需要升级到 32 GB 内存；32B 以上不建议用笔记本本地部署，直接走官方 API 更划算。

---

## 三、把 Ollama 装到 D 盘

本机此前未安装过 Ollama（PATH 中无 `ollama` 命令，用户目录下无 `.ollama`），可按以下步骤从零配到位。

### 先区分两件事

| 内容 | 默认位置 | 体积 | 是否需要挪 |
|---|---|---|---|
| 程序本体 | `%LOCALAPPDATA%\Programs\Ollama` | 官方要求至少 4 GB | 可选 |
| 模型文件 | `C:\Users\Thinkpad\.ollama\models` | 7B 模型 4.7 GB，且越攒越多 | 强烈建议挪走 |

真正吃空间的是模型文件，程序本体现只占一次。推荐两步一起做。

### 第 1 步：下载安装包

官方下载页：<https://ollama.com/download/windows>，下载 `OllamaSetup.exe`（1 GB 出头）。国内直接访问官网通常比 GitHub Releases 稳定。下载后把安装包放到 D 盘根目录或某个无空格的目录。

### 第 2 步：命令行安装到 D 盘

安装向导界面不提供选择路径，必须用命令行参数：

```powershell
.\OllamaSetup.exe /DIR="D:\Ollama"
```

- 路径用不带空格的 `D:\Ollama`，不要放进 `D:\Program Files`，可减少权限与引号问题。
- 执行时可能弹出 UAC 授权，确认即可。

### 第 3 步：创建模型目录

```powershell
New-Item -ItemType Directory -Path "D:\ollama\models" -Force
```

### 第 4 步：设置 OLLAMA_MODELS 环境变量

图形界面方式（官方文档推荐）：按 `Win` 搜索「编辑账户的环境变量」→ 在**用户变量**区域点新建 → 变量名 `OLLAMA_MODELS`，变量值 `D:\ollama\models` → 确定保存。

命令行方式（效果相同，写入注册表）：

```powershell
setx OLLAMA_MODELS "D:\ollama\models"
```

### 第 5 步：重启 Ollama 应用

不能跳过。环境变量只在进程启动时读取一次：点右下角托盘 Ollama 图标 → Quit 完全退出 → 再从开始菜单重新启动。

若重启后模型仍落到 C 盘，注销 Windows 再重新登录一次即可（`setx` 有时不会刷新资源管理器已持有的环境块）。

### 第 6 步：验证

```powershell
ollama pull deepseek-r1:7b
```

确认两点：

1. `D:\ollama\models\blobs` 目录内有文件持续增长；
2. `C:\Users\Thinkpad\.ollama` 下没有 `models` 目录。

也可查看 `ollama ps` 确认模型加载情况，或用 `ollama serve` 观察启动日志中的模型路径。

---

## 四、运行模型的常用命令

以下命令默认已在 PATH 中可直接使用 `ollama`。若提示找不到命令，进入安装目录执行：`D:\Ollama\ollama.exe`，或把 `D:\Ollama` 加入 PATH。

### 1. 拉取与查看模型

```powershell
ollama pull deepseek-r1:7b      # 下载模型（自动断点续传）
ollama list                     # 查看本地已安装的模型
ollama show deepseek-r1:7b      # 查看模型详情（量化、参数、模板）
```

### 2. 运行模型

```powershell
ollama run deepseek-r1:7b                 # 进入交互式对话（推荐）
ollama run deepseek-r1:7b "解释一下RAG的优缺点"   # 单轮提问，答完即退出
ollama run deepseek-r1:8b --think=false   # 关闭思考链输出，回答更快（需较新版本 Ollama）
```

首次 `run` 会把模型加载进内存（本机约 6–7 GB），第一次响应会慢，之后 5 分钟内保持热加载。

### 3. 交互式会话内常用斜杠命令

| 命令 | 作用 |
|---|---|
| `/set parameter num_ctx 4096` | 设置上下文长度，16 GB 内存建议不超过 4096 |
| `/set parameter temperature 0.7` | 设置采样温度 |
| `/show system` / `/show template` | 查看系统提示词与对话模板 |
| `/clear` | 清空当前对话历史 |
| `/bye` | 退出交互并释放模型 |

### 4. 模型与服务的日常管理

```powershell
ollama ps                        # 查看当前加载在内存中的模型
ollama stop deepseek-r1:7b       # 立即卸载模型、释放内存
ollama rm deepseek-r1:7b         # 删除本地模型文件
```

内存紧张的实用习惯：用完一个模型就 `ollama stop`，不要同时挂着多个模型（对应文档第五节的 `OLLAMA_MAX_LOADED_MODELS=1`）。

### 5. 通过 API 调用（部门内部系统集成）

原生 API：

```powershell
curl http://localhost:11434/api/chat -d '{
  "model": "deepseek-r1:7b",
  "messages": [{"role": "user", "content": "你好"}],
  "options": {"num_ctx": 4096},
  "stream": false
}'
```

OpenAI 兼容接口（可直接对接 Chatbox、LobeChat、各类 SDK）：

```powershell
curl http://localhost:11434/v1/chat/completions -d '{
  "model": "deepseek-r1:7b",
  "messages": [{"role": "user", "content": "你好"}]
}'
```

服务默认监听 `127.0.0.1:11434`，仅本机可访问；如需局域网内其他电脑调用，设置环境变量 `OLLAMA_HOST=0.0.0.0` 并重启 Ollama（注意内网安全边界）。

---

## 五、避坑要点

1. **环境变量的作用域**
   必须设在启动 Ollama 的那个账户下（用户变量或系统变量均可）。只在某个临时 PowerShell 窗口里执行 `$env:OLLAMA_MODELS=...` 是无效的——那种设置仅对当前窗口有效，托盘启动的服务读不到。

2. **不要盲目开大上下文窗口**
   R1 在 Ollama 上标注支持 128K context，但默认实际使用 4096 tokens 已足够。上下文越大 KV cache 越吃内存，这是 16 GB 机器上最常见的 OOM 原因。需要调整时用：

   ```
   /set parameter num_ctx 4096
   ```

3. **省内存的可选项**
   同为环境变量方式设置，可缓解 16 GB 内存压力：

   | 变量 | 建议值 | 作用 |
   |---|---|---|
   | `OLLAMA_FLASH_ATTENTION` | `1` | 开启 Flash Attention，随上下文增大节省内存更明显 |
   | `OLLAMA_KV_CACHE_TYPE` | `q8_0` | KV cache 8-bit 量化，约占 f16 一半内存，精度损失很小 |
   | `OLLAMA_MAX_LOADED_MODELS` | `1` | 限制同时加载的模型数，避免多个模型挤爆内存 |

4. **后续换目录不会自动迁移**
   以后若再修改 `OLLAMA_MODELS`，旧目录里的模型不会被带走，需要手动把 `manifests` 和 `blobs` 两个子目录整体拷贝到新路径，再重启 Ollama。

5. **开机自启**
   Ollama 安装时会注册为登录项。若不希望开机自启，在任务管理器 → 启动应用 中找到 `ollama` 并禁用。

---

## 六、来源

- Ollama 官方常见问题（环境变量、模型存储位置、默认上下文、KV cache 量化）：<https://docs.ollama.com/faq>
- Ollama 官方 Windows 安装说明：<https://docs.ollama.com/windows>
- Ollama deepseek-r1 各版本体积与上下文：<https://ollama.com/library/deepseek-r1/tags>

> 说明：表中「运行内存占用」为经验估算值，非官方数据，实际取决于上下文长度与并发数；推理速度预估同理，建议以本机实测为准。
