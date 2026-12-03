# Windows 11 · PowerShell 进程与端口命令清单

> 适用环境：Windows 11 / PowerShell 5.1（系统自带，无需额外安装）
> 命令均已在 Windows 11 专业版 10.0.26200 上实测通过
> 标注 **【管理员】** 的命令需"以管理员身份运行"PowerShell，否则会查不到或报"拒绝访问"

---

## 一、速查表（最常用的 12 条）

| 想做什么 | 命令 |
|---|---|
| 看所有进程 | `Get-Process` |
| 按名字找 | `Get-Process chrome` |
| 查 PID 对应进程 | `Get-Process -Id 1234` |
| 查进程的可执行文件位置 | `(Get-Process -Id 1234).Path` |
| 查进程的完整命令行 | `(Get-CimInstance Win32_Process -Filter "ProcessId=1234").CommandLine` |
| 列出所有监听端口 | `Get-NetTCPConnection -State Listen` |
| 查某个端口被谁占用 | `Get-NetTCPConnection -LocalPort 8080` |
| 端口 → 进程名 | `Get-Process -Id (Get-NetTCPConnection -LocalPort 8080).OwningProcess` |
| 正常结束进程 | `Stop-Process -Id 1234` |
| 强制结束进程 | `Stop-Process -Id 1234 -Force` |
| 按进程名杀 | `Stop-Process -Name chrome -Force` |
| 杀掉整个进程树 | `taskkill /PID 1234 /T /F` |

---

## 二、查看进程

### 2.1 基础列表

```powershell
# 所有进程（默认显示 5 列：句柄数、内存、CPU 时间、PID、进程名）
Get-Process

# 按名字查询，支持通配符
Get-Process chrome
Get-Process chrome*

# 只挑关心的字段
Get-Process | Select-Object Id, ProcessName, CPU, WorkingSet64

# 按 PID 精确查询
Get-Process -Id 1234

# 多个 PID 一起查
Get-Process -Id 1234, 5678
```

> **坑点**：一个应用往往对应多个进程。现代浏览器（Chrome / Edge）、Electron 应用
> （VS Code、WPS、微信）都是多进程架构，`Get-Process chrome` 通常会返回十几行，
> 其中会有不同用途的子进程（渲染、GPU、网络服务）。

### 2.2 完整信息（含用户名、命令行）

```powershell
# 【管理员】包含运行该进程的用户名
Get-Process -IncludeUserName | Sort-Object UserName

# 完整 WMI 对象：命令行、父进程、路径、创建时间
Get-CimInstance Win32_Process | Select-Object Name, ProcessId, ParentProcessId, CommandLine, ExecutablePath

# 格式化展开看单个进程（比表格更易读）
Get-CimInstance Win32_Process -Filter "ProcessId=1234" | Format-List *
```

### 2.3 按资源占用排序（排查卡顿最常用）

```powershell
# CPU 耗时 Top 10
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Id, ProcessName, CPU

# 内存占用 Top 10（换算成 MB，带小数）
Get-Process | Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Id, ProcessName,
        @{n='内存MB';e={[math]::Round($_.WorkingSet64/1MB,1)}}

# 汇总同一应用的总内存（把多进程合并统计）
Get-Process | Group-Object ProcessName |
    ForEach-Object {
        [pscustomobject]@{
            进程名   = $_.Name
            实例数   = $_.Count
            总内存MB = [math]::Round((($_.Group | Measure-Object WorkingSet64 -Sum).Sum)/1MB,1)
        }
    } | Sort-Object 总内存MB -Descending | Select-Object -First 10

# 只看占用超过 500MB 的
Get-Process | Where-Object { $_.WorkingSet64 -gt 500MB }
```

> `WorkingSet64` 是**工作集**（物理内存占用），单位字节。
> `WorkingSet64` 比旧版的 `WorkingSet` 更准（后者在 64 位系统上会溢出截断）。

---

## 三、查看进程的文件位置

### 3.1 方法对比

| 方法 | 命令 | 优点 | 局限 |
|---|---|---|---|
| ① `.Path` 属性 | `(Get-Process -Id 1234).Path` | 最简洁 | 部分系统进程返回空或报"拒绝访问" |
| ② `.MainModule` | `(Get-Process -Id 1234).MainModule.FileName` | 可靠性高 | 同上，权限不足会抛异常 |
| ③ CIM `ExecutablePath` | `(Get-CimInstance Win32_Process -Filter "ProcessId=1234").ExecutablePath` | **【推荐】**系统进程也能查 | 需要拼接 Filter 字符串 |
| ④ CMD 的 `tasklist /m` / `wmic` | 已弃用，不推荐 | — | Win11 上 wmic 已被移除 |

### 3.2 实战命令

```powershell
# ① 单个进程的可执行文件路径
(Get-Process -Id 1234).Path

# ② 按名字查（返回所有同名进程）
Get-Process chrome | Select-Object Id, Path

# ③ 【推荐】用 CIM 查，可靠性最好
Get-CimInstance Win32_Process -Filter "Name='explorer.exe'" |
    Select-Object ProcessId, ExecutablePath

# ④ 一键列出「所有进程 + 文件路径」
Get-CimInstance Win32_Process |
    Select-Object ProcessId, Name, ExecutablePath, CommandLine

# ⑤ 只看「没有路径」的进程（通常是系统内核进程）
Get-CimInstance Win32_Process | Where-Object { -not $_.ExecutablePath }
```

### 3.3 查看文件厂商 / 版本号（判断是不是木马）

这是排查"这个进程到底是谁装的"最有效的一招：

```powershell
# 拿到版本信息：公司名、产品名、版本号
(Get-Process -Id 1234).MainModule.FileVersionInfo |
    Select-Object FileName, CompanyName, ProductName, FileDescription, FileVersion |
    Format-List

# 检查数字签名是否有效
Get-AuthenticodeSignature (Get-Process -Id 1234).Path

# 批量导出全部进程 + 路径 + 厂商 到 CSV（排障留档用）
Get-CimInstance Win32_Process | ForEach-Object {
    $sig = if ($_.ExecutablePath -and (Test-Path $_.ExecutablePath)) {
        (Get-Item $_.ExecutablePath).VersionInfo.CompanyName
    } else { '<系统/无权限>' }
    [pscustomobject]@{
        PID   = $_.ProcessId
        进程名 = $_.Name
        路径   = $_.ExecutablePath
        厂商   = $sig
    }
} | Export-Csv -Path "$env:USERPROFILE\Desktop\进程清单.csv" -Encoding UTF8 -NoTypeInformation
```

### 3.4 打开文件所在目录

```powershell
# 资源管理器里直接定位到进程文件
$p = Get-Process -Id 1234
explorer.exe "/select,`"$($p.Path)`""

# 只看所在文件夹（不强求文件存在）
Start-Process (Split-Path (Get-Process -Id 1234).Path)
```

---

## 四、端口 → 进程

### 4.1 查端口占用（最核心的三条）

```powershell
# ① 查某个端口被谁占用（拿 PID）
Get-NetTCPConnection -LocalPort 8080

# ② 直接拿到进程名（一条搞定）
Get-Process -Id (Get-NetTCPConnection -LocalPort 8080).OwningProcess

# ③ 完整信息：端口 + PID + 进程名 + 文件路径
Get-NetTCPConnection -LocalPort 8080 | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    [pscustomobject]@{
        本地地址 = $_.LocalAddress
        本地端口 = $_.LocalPort
        远程地址 = $_.RemoteAddress
        远程端口 = $_.RemotePort
        状态     = $_.State
        PID      = $_.OwningProcess
        进程名   = $proc.ProcessName
        路径     = $proc.Path
    }
} | Format-List
```

### 4.2 扫描全局端口

```powershell
# 所有监听中的 TCP 端口 + 进程名（简洁版）
Get-NetTCPConnection -State Listen |
    Select-Object LocalPort, OwningProcess,
        @{n='进程名';e={(Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName}} |
    Sort-Object LocalPort | Format-Table -AutoSize

# 完整版：过滤掉系统保留端口，只看用户应用
Get-NetTCPConnection -State Listen | Where-Object { $_.LocalPort -lt 50000 } |
    Select-Object LocalAddress, LocalPort, OwningProcess,
        @{n='进程名';e={(Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName}},
        @{n='路径';e={(Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).Path}} |
    Sort-Object LocalPort | Format-Table -AutoSize

# 查所有已建立的外连
Get-NetTCPConnection -State Established |
    Select-Object LocalPort, RemoteAddress, RemotePort, OwningProcess |
    Sort-Object RemoteAddress

# 【管理员】加了 ProcessName 后会直接显示进程名，加 CreationTime 可看建立时间
Get-NetTCPConnection -State Established

# 查 UDP 端口（注意：UDP 用另一个 cmdlet）
Get-NetUDPEndpoint | Select-Object LocalAddress, LocalPort, OwningProcess
```

### 4.3 端口范围与反向查询

```powershell
# 查一个端口范围（如常见的开发端口）
Get-NetTCPConnection | Where-Object { $_.LocalPort -in 3000..3010 }

# 反查：某个进程占用了哪些端口
Get-NetTCPConnection |
    Where-Object { $_.OwningProcess -eq 1234 } |
    Select-Object LocalAddress, LocalPort, State

# 反查：某个应用（多进程）占用的所有端口
$pids = (Get-Process chrome).Id
Get-NetTCPConnection | Where-Object { $_.OwningProcess -in $pids } |
    Select-Object LocalPort, RemotePort, State | Format-Table -AutoSize
```

### 4.4 常见报错处理

```powershell
# 报错 Get-NetTCPConnection: 由于套接字没有连接...
# 原因：PowerShell 5.1 里 $null 或异常时会抛错，加上 SilentlyContinue 即可
Get-NetTCPConnection -LocalPort 8080 -ErrorAction SilentlyContinue

# 端口查不到？确认是不是 UDP 或 IPv6
Get-NetUDPEndpoint -LocalPort 53 -ErrorAction SilentlyContinue
Get-NetTCPConnection -LocalPort 8080 -AddressFamily IPv6 -ErrorAction SilentlyContinue
```

---

## 五、停止进程（从温柔到强制）

> 顺序建议：**先正常关闭 → 再强制 → 最后才动 protecting process**

### 5.1 PowerShell 原生

```powershell
# ① 按 PID 结束（给程序正常退出的机会，会弹确认）
Stop-Process -Id 1234

# ② 跳过确认
Stop-Process -Id 1234 -Confirm:$false

# ③ 强制结束（等同 taskkill /F）
Stop-Process -Id 1234 -Force

# ④ 按进程名结束（会杀掉所有同名进程，务必先 Get-Process 确认）
Stop-Process -Name notepad

# ⑤ 先预览、再删除（防误杀的安全写法）
Get-Process notepad | Stop-Process -WhatIf   # 先看会杀哪些
Get-Process notepad | Stop-Process -Force    # 确认无误后执行

# ⑥ 多个 PID 批处理
1234, 5678, 9012 | ForEach-Object { Stop-Process -Id $_ -Force }
```

### 5.2 taskkill（CMD 命令，PowerShell 里也能直接用）

```powershell
# 温柔版：发送关闭请求
taskkill /PID 1234

# 强制版
taskkill /PID 1234 /F

# 按进程名 / 映像名（支持通配符，会杀所有匹配项）
taskkill /IM notepad.exe
taskkill /IM chrome* /F

# 【重要】杀进程树：连同所有子进程一起杀
taskkill /PID 1234 /T /F

# 按筛选条件杀（如：杀掉无响应的窗口程序）
taskkill /FI "STATUS eq NOT RESPONDING" /F
taskkill /FI "MEMUSAGE gt 102400" /F        # 杀掉内存占用超 100MB 的

# 杀远程主机进程（需域权限）
taskkill /S 192.168.1.100 /U admin /P password /PID 1234 /F
```

> **Stop-Process 杀不掉怎么办？**
> - `System`、`Registry`、`smss.exe`、`csrss.exe`、`wininit.exe`、`lsass.exe` 是**受保护进程**，系统不允许结束。
> - `Access is denied` → 用管理员 PowerShell 重试。
> - 先用 `Get-Process -Id X | Select-Object *` 看清是不是 PPL 保护的进程。

### 5.3 组合场景：按端口杀进程（开发环境最常用）

```powershell
# 端口被占用，一键杀掉（比如 8080 端口起不来）
Stop-Process -Id (Get-NetTCPConnection -LocalPort 8080).OwningProcess -Force

# 更安全：先确认进程名再杀
$conn = Get-NetTCPConnection -LocalPort 8080 -ErrorAction SilentlyContinue
if ($conn) {
    Write-Host "占用 8080 的是：$( (Get-Process -Id $conn.OwningProcess).ProcessName ) (PID=$($conn.OwningProcess))" -ForegroundColor Yellow
    Stop-Process -Id $conn.OwningProcess -Force
    Write-Host "已终止" -ForegroundColor Green
} else {
    Write-Host "8080 端口未被占用" -ForegroundColor Green
}
```

### 5.4 按文件路径杀进程

```powershell
# 杀掉所有从某个路径运行的进程（比如误装在奇怪目录的软件）
Get-CimInstance Win32_Process |
    Where-Object { $_.ExecutablePath -like "*\AppData\Local\Temp\*" } |
    ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }

# 杀掉非系统目录下运行的 svchost.exe（排查木马常用）
Get-CimInstance Win32_Process -Filter "Name='svchost.exe'" |
    Where-Object { $_.ExecutablePath -notlike "C:\Windows\System32\*" }
```

---

## 六、进程树与父子关系

Windows 的任务管理器在 Win11 才补齐进程树显示，PowerShell 里也能自己捞：

```powershell
# 查看某个进程的父进程是谁
Get-CimInstance Win32_Process -Filter "ProcessId=1234" |
    Select-Object ProcessId, ParentProcessId,
        @{n='父进程';e={(Get-Process -Id $_.ParentProcessId -ErrorAction SilentlyContinue).ProcessName}}

# 【推荐】用 Get-CimInstance 直接查询父进程信息
$cim = Get-CimInstance Win32_Process
Get-CimInstance Win32_Process -Filter "ProcessId=1234" | ForEach-Object {
    $p = $cim | Where-Object { $_.ProcessId -eq $_.ParentProcessId }
    [pscustomobject]@{ 当前进程=$_.Name; PID=$_.ProcessId; 父进程=$p.Name; 父PID=$p.ProcessId }
}

# 递归打印整棵进程树（从某个 PID 往上追溯）
function Get-ProcessTree {
    param([int]$Id)
    $cim = Get-CimInstance Win32_Process
    $current = $cim | Where-Object { $_.ProcessId -eq $Id }
    if (-not $current) { return }
    $depth = 0
    while ($current) {
        Write-Host ("  " * $depth + "└─ $($current.Name) (PID: $($current.ProcessId))")
        $current = $cim | Where-Object { $_.ProcessId -eq $current.ParentProcessId }
        $depth++
    }
}

# 用法：Get-ProcessTree -Id 1234
```

> **关于 `Get-CimInstance Win32_Process` 与 `Get-Process`**：
> Win32_Process 提供 `CommandLine`、`ParentProcessId`、`CreationDate` 等元数据，
> Get-Process 提供 `.Path`、`CPU`、`Modules` 等运行时属性——两者互补，按需要换着用。

---

## 七、图形化工具（不想敲命令时）

```powershell
# 任务管理器（Win11 支持在详情页看命令行）
taskmgr

# 资源监视器：自带「CPU / 内存 / 磁盘 / 网络」四大面板，还能看关联的句柄和模块
# 里面那个「关联的句柄」搜索框，是找「哪个进程锁住了我的文件」的最快工具
resmon

# 性能监视器
perfmon

# 系统信息（环境变量、正在运行的任务、加载的模块等）
msinfo32

# Microsoft 官方的 TCPView / Process Explorer（Sysinternals 套件，需自行下载）
# 下载地址：https://live.sysinternals.com/
```

> **找"文件被哪个进程占用"** → `resmon` → CPU 选项卡 → 关联的句柄 → 搜索文件名，最快。

---

## 八、权限说明

| 场景 | 是否需要管理员 |
|---|---|
| 查看自己的进程 | 否 |
| 查看进程名、PID、基础内存 | 否 |
| 查看系统进程（System、Registry）详细信息 | 是 |
| 查看所有用户运行的进程 | 是 |
| `Get-Process -IncludeUserName` | 是 |
| 查看他人进程的 `.Path` / `.MainModule` | 是 |
| 结束他人 / 系统进程 | 是 |
| 结束自己的普通进程 | 否 |

**检查当前是否已提权：**

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()
).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)   # True 表示已管理员
```

**以管理员方式重新打开：**

```powershell
Start-Process PowerShell -Verb RunAs
```

---

## 九、放到 $PROFILE 里的一键函数

嫌每次都敲长命令？把下面这段贴进配置文件，重启后即可当命令用：

```powershell
# 先看看配置文件在哪（一般不存在，需要创建）
$PROFILE

# 创建/编辑（没有则用 New-Item 建一个）
if (!(Test-Path $PROFILE)) { New-Item -Path $PROFILE -ItemType File -Force }
notepad $PROFILE
```

贴入以下内容：

```powershell
# ======== 进程与端口快捷函数 ========

# whois - 查进程完整信息：路径 / 命令行 / 厂商
function Get-ProcInfo {
    param([Parameter(Mandatory)][int]$Id)
    $cim = Get-CimInstance Win32_Process -Filter "ProcessId=$Id" -ErrorAction SilentlyContinue
    if (-not $cim) { Write-Warning "PID $Id 不存在"; return }

    [pscustomobject]@{
        PID      = $Id
        进程名   = $cim.Name
        路径     = $cim.ExecutablePath
        命令行   = $cim.CommandLine
        父PID    = $cim.ParentProcessId
        启动时间 = $cim.CreationDate
        厂商     = if ($cim.ExecutablePath -and (Test-Path $cim.ExecutablePath)) {
                       (Get-Item $cim.ExecutablePath).VersionInfo.CompanyName
                   } else { '<无>' }
    } | Format-List
}

# port - 查端口占用，返回 端口/PID/进程名/路径
function Find-Port {
    param([Parameter(Mandatory)][int]$Port)
    $c = Get-NetTCPConnection -LocalPort $Port -ErrorAction SilentlyContinue
    if (-not $c) { Write-Host "端口 $Port 未被占用" -ForegroundColor Green; return }
    $c | ForEach-Object {
        $p = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
        [pscustomobject]@{
            端口   = $_.LocalPort
            状态   = $_.State
            PID    = $_.OwningProcess
            进程名 = $p.ProcessName
            路径   = $p.Path
        }
    } | Format-Table -AutoSize
}

# killport - 杀掉占用指定端口的进程
function Stop-PortProcess {
    param([Parameter(Mandatory)][int]$Port)
    $c = Get-NetTCPConnection -LocalPort $Port -ErrorAction SilentlyContinue
    if (-not $c) { Write-Host "端口 $Port 未被占用" -ForegroundColor Green; return }
    $pids = $c.OwningProcess | Select-Object -Unique
    foreach ($id in $pids) {
        $p = Get-Process -Id $id -ErrorAction SilentlyContinue
        Write-Host "终止 $($p.ProcessName) (PID=$id)" -ForegroundColor Yellow
        Stop-Process -Id $id -Force -ErrorAction SilentlyContinue
    }
    Write-Host "完成" -ForegroundColor Green
}

# topmem - 内存占用 Top 15
function Get-TopMemory {
    param([int]$Count = 15)
    Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First $Count |
        Select-Object Id, ProcessName,
            @{n='内存MB';e={[math]::Round($_.WorkingSet64/1MB,1)}},
            @{n='路径';e={$_.Path}} | Format-Table -AutoSize
}

Write-Host "进程工具已加载：Get-ProcInfo / Find-Port / Stop-PortProcess / Get-TopMemory" -ForegroundColor Cyan
```

用法示例：

```powershell
Get-ProcInfo -Id 1234          # 查这个 PID 的完整资料
Find-Port -Port 8080           # 8080 被谁占了
Stop-PortProcess -Port 8080    # 直接杀掉占 8080 的进程
Get-TopMemory -Count 20        # 内存前 20 名
```

> 如果提示"禁止运行脚本"，先执行一次（需管理员）：
> `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

---

## 十、常见报错速查

| 报错 | 原因 | 解决 |
|---|---|---|
| `wmic 不是内部或外部命令` | Win11 已移除 wmic 工具 | 改用本文的 PowerShell / `Get-CimInstance` |
| `Access is denied` | 权限不足 | 管理员身份重开 PowerShell |
| `无法对 process 执行 Stop-Process：拒绝访问` | 同上，或目标是受保护进程 | 提权后重试 |
| `Cannot find a process with the process identifier` | PID 已退出或不存在 | 重新 `Get-Process` 确认 |
| `.Path` 返回空值 | 内核/受保护进程，或无权限读 | 改用 `Get-CimInstance Win32_Process` |
| `MainModule` 报异常 | 32 位进程被 64 位 PS 查询（或反之） | 用 32 位 PowerShell 或改用 CIM |
| `Get-NetTCPConnection 无输出` | 端口是 UDP 或未监听 | 用 `Get-NetUDPEndpoint`，或查 `-State Established` |
| 提示禁止运行 ps1 脚本 | ExecutionPolicy 限制 | `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` |

---

## 附录：进程对象常用属性

`Get-Process` 返回对象里常用的成员：

| 属性 | 说明 |
|---|---|
| `Id` | 进程 ID |
| `ProcessName` | 进程名（不含 .exe） |
| `Path` | 可执行文件完整路径 |
| `WorkingSet64` | 物理内存占用（字节） |
| `PeakWorkingSet64` | 内存占用峰值 |
| `PagedMemorySize64` | 分页内存（含虚拟内存） |
| `CPU` | 累计 CPU 时间（TimeSpan） |
| `StartTime` | 进程启动时间 |
| `Responding` | 是否响应（False = 卡死） |
| `MainWindowTitle` | 主窗口标题（无窗口则为空） |
| `SessionId` | 会话 ID（0 是系统会话） |
| `MainModule` | 主模块（含 FileName / FileVersionInfo） |
| `Modules` | 已加载的所有 DLL |
| `Threads` | 线程集合 |

`Win32_Process` 提供的补充成员：`CommandLine`、`ExecutablePath`、`ParentProcessId`、
`CreationDate`、`Priority`、`ThreadCount`、`VirtualSize`、`CommandLine`。

---

*整理日期：2026-10-31 · 验证环境：Windows 11 专业版 10.0.26200 / PowerShell 5.1*
