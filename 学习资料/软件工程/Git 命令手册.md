# Git 命令手册

> 面向日常开发速查。示例基于 Windows + PyCharm 环境，命令在 Git Bash / PowerShell 通用。
> 标注 ⚠️ 的命令具有破坏性，执行前务必先读「第 0 节」。

---

## 0. 三条保命原则

1. **任何强制/重置类操作前，先建备份分支**（成本为零，收益无限）：
   ```bash
   git branch backup-$(date +%Y%m%d)
   ```
2. **提交前必看 `git status`**，确认你加进去的就是你想要的。
3. **已推送到远端的历史不要改写**。本地随便回退，远端只加不减 —— 要撤销用 `git revert`，不要用 `reset` + 强推。

---

## 1. 首次配置

```bash
git config --global user.name "你的名字"
git config --global user.email "you@example.com"
git config --global init.defaultBranch master     # 默认分支名
git config --global core.autocrlf true            # Windows 建议 true，避免换行符污染
git config --global i18n.commitencoding utf-8     # 中文提交信息不乱码

git config --global --list                        # 查看全部配置
git config --global --unset user.email            # 删除某项
```

常用别名（强烈建议配置）：

```bash
git config --global alias.st "status -s"
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.last "log -1 --stat"
```

---

## 2. 建仓库 / 克隆

```bash
git init                          # 当前目录初始化
git init <目录名>                  # 新建目录并初始化
git clone <url>                   # 克隆
git clone -b <分支名> <url>        # 克隆指定分支
git clone <url> <本地目录名>       # 克隆到指定目录
```

---

## 3. 日常三板斧：status / add / commit

```bash
git status                        # 完整状态
git status -s                     # 精简状态（推荐）
```

状态标记含义：`??` 未跟踪 / `A` 已暂存新增 / `M` 已修改 / `D` 已删除 / `R` 重命名
（`-s` 输出中，第一列是暂存区状态，第二列是工作区状态）

```bash
git add <文件>                    # 暂存指定文件
git add .                         # 暂存当前目录所有改动（含新增）
git add -A                        # 暂存全部（含删除）
git add -p                        # 交互式逐块暂存（挑着提交时用）
git restore --staged <文件>        # 取消暂存（= 旧版 git reset HEAD <文件>）

git commit -m "说明"
git commit -am "说明"             # 已跟踪文件：跳过 add 直接提交（新增文件不生效）
git commit --amend -m "新说明"     # 改写上一次提交（未推送时才用）
```

提交信息建议格式：`类型: 简述`，如 `feat: 新增订单导出`、`fix: 修复分页越界`、`docs: 更新 README`。

### 查看历史

```bash
git log                            # 完整日志
git log --oneline                  # 一行一条（推荐）
git log --oneline --graph --all    # 带分支图
git log --stat                     # 显示改动文件统计
git log -p <文件>                  # 显示某文件的逐行改动历史
git log -3                         # 最近 3 条
git log --author="名字"             # 按作者筛
git log --since="2026-10-01"       # 按时间筛
git log -- <文件路径>               # 只看某文件相关提交
git show <SHA>                     # 看某次提交的详细内容
git blame <文件>                   # 逐行看是谁改的
```

---

## 4. 对比差异

```bash
git diff                           # 工作区 vs 暂存区（未 add 的改动）
git diff --cached                  # 暂存区 vs HEAD（已 add 未 commit 的改动）
git diff HEAD                      # 工作区 vs 最新提交
git diff <SHA1> <SHA2>             # 两个提交之间
git diff <分支A>..<分支B>           # 两个分支之间
```

---

## 5. .gitignore

规则语法：

| 写法 | 含义 |
|---|---|
| `*.log` | 忽略所有 .log 文件 |
| `build/` | 忽略所有 build 目录 |
| `/dist` | 只忽略根目录的 dist |
| `!keep.py` | 取反，不忽略（例外） |
| `# 注释` | 注释行 |

Python 项目常用模板：

```gitignore
# IDE
.idea/
.vscode/

# Python
__pycache__/
*.py[cod]
*.egg-info/

# 虚拟环境
.venv/
venv/

# 其他
.env
*.log
```

⚠️ **关键坑**：`.gitignore` 只对**未跟踪**的文件生效。已被跟踪的文件必须先摘出索引：

```bash
git rm -r --cached .idea          # 从索引移除，磁盘文件保留
git rm -r --cached __pycache__
git add .gitignore && git commit -m "chore: 添加 .gitignore"
```

排查某文件为什么没被忽略：

```bash
git check-ignore -v --no-index <文件路径>
```
> 不加 `--no-index` 时，已跟踪的文件一律返回"未忽略"，容易误判。

---

## 6. 分支

```bash
git branch                         # 列出本地分支（* 为当前）
git branch -a                      # 含远端分支
git branch -vv                     # 含跟踪关系和领先/落后
git branch <新分支>                 # 建分支（不切换）
git branch <新分支> <SHA>           # 基于某个提交建分支（抢救常用）
git branch -m <新名字>              # 重命名当前分支
git branch -d <分支>                # 删除（已合并才允许）
git branch -D <分支>                # ⚠️ 强制删除
```

```bash
git switch <分支>                  # 切换分支（现代写法）
git switch -c <新分支>             # 新建并切换
git checkout <分支>                # 切换（老写法）
git checkout -b <新分支>           # 新建并切换（老写法）
```

⚠️ `git checkout -B <分支> <起点>` 是**强制重置**分支指针，会丢弃该分支上未推送的提交 —— 今天的血泪教训。

### 合并

```bash
git merge <分支名>                 # 把目标分支合进当前分支
git merge --no-ff <分支名>          # 禁用快进，保留合并节点
git merge --abort                  # 冲突后放弃合并，回到合并前
git merge --allow-unrelated-histories <分支>   # 合并两份无共同祖先的历史
```

冲突标记长这样，手动改完再 `git add` + `git commit`：

```
<<<<<<< HEAD
你的改动
=======
别人的改动
>>>>>>> feature
```

### 变基（谨慎）

```bash
git rebase <目标分支>              # 把自己的提交"接"到目标分支顶端
git rebase --continue / --abort / --skip
```
> 只对**未推送**的本地提交做 rebase。已推送的分支 rebase = 改写公共历史，会坑队友。

---

## 7. 远程仓库

```bash
git remote -v                      # 查看远端地址
git remote add origin <url>        # 添加远端
git remote set-url origin <新url>  # 修改远端地址
git remote remove origin           # 删除远端配置

git fetch                          # 只拉取，不改动本地（安全）
git fetch --prune                  # 拉取并清理已删除的远端分支
git pull                           # = fetch + merge
git pull --rebase                  # = fetch + rebase（历史更线性，推荐）

git push                           # 推送当前分支（需已设置上游）
git push -u origin master          # 首次推送并建立跟踪关系
git push --force-with-lease        # ⚠️ 强推（比 -f 安全，会检查远端是否被别人改过）
git push origin --delete <分支>     # 删除远端分支
```

---

## 8. 撤销与回退

| 场景 | 命令 |
|---|---|
| 丢弃工作区某文件的改动 | `git restore <文件>`（旧：`git checkout -- <文件>`） |
| 取消暂存（保留改动） | `git restore --staged <文件>` |
| 撤销提交但保留改动在暂存区 | `git reset --soft HEAD~1` |
| 撤销提交，改动回到工作区 | `git reset --mixed HEAD~1`（默认） |
| ⚠️ 撤销提交并**丢弃**所有改动 | `git reset --hard HEAD~1` |
| 撤销某次提交但**保留历史** | `git revert <SHA>`（推荐，会生成新提交） |
| 把分支指到任意提交 | `git reset --hard <SHA>` ⚠️ |
| 清理未跟踪文件 | `git clean -fd` ⚠️（先 `git clean -fdn` 预览） |

`HEAD~1` = 上一个提交，`HEAD~2` = 上两个，`HEAD@{1}` = reflog 里的上一个位置。

---

## 9. 抢救与恢复 ★

**这是最该记住的一节。** Git 几乎不会真的删除提交，只会摘掉指针 —— 只要对象还在，就能捞回来。

### reflog（第一救命稻草）

reflog 记录 HEAD 和每个分支的每一次移动，默认保留 90 天。

```bash
git reflog                         # 查看 HEAD 移动历史
git reflog show <分支名>            # 查看某分支的移动历史
git reflog show master             # 例：找回 master 被重置前的位置
```

输出示例：

```
819d5dd master@{0}: branch: Reset to origin/master
c7c8e29 master@{1}: commit (initial): 初始化版本     ← 被丢弃的提交在这里
```

找回步骤：

```bash
git branch rescue c7c8e29          # 1. 先给旧提交挂个分支，防止被 gc 回收
git log --oneline rescue           # 2. 确认内容无误
git checkout rescue -- <文件>       # 3a. 只捞指定文件（最稳）
# 或
git reset --hard c7c8e29           # 3b. 整个分支回到旧位置 ⚠️
```

`@{n}` 语法可直接使用：`git diff master@{1}`、`git reset --hard master@{2}`。

### fsck（reflog 也找不到时）

```bash
git fsck --lost-found              # 找出悬空（dangling）对象
git show <SHA>                     # 逐个查看内容
```

### stash（临时搁置）

```bash
git stash                          # 把未提交改动存起来
git stash push -m "说明"
git stash list                     # 查看列表
git stash pop                      # 恢复并删除该 stash
git stash apply stash@{0}          # 恢复但保留（可多次应用）
git stash drop stash@{0}           # 删除指定 stash
git stash clear                    # ⚠️ 清空全部
```

### 恢复误删的文件

```bash
git checkout HEAD -- <文件>                    # 从最新提交恢复
git checkout <SHA> -- <文件>                   # 从历史某提交恢复
git checkout <SHA>^ -- <文件>                  # 从某提交的父版本恢复
git log --diff-filter=D -- <文件>              # 找出该文件被删除的那次提交
```

### 真实案例：PyCharm 执行 `checkout -B` 导致本地提交丢失

起因：PyCharm 执行 `git checkout -B master origin/master`，本地 master 被强制指向远端，本地未推送的提交被摘除，工作区文件被删除。

完整恢复流程（2026-10-29 实战）：

```bash
# 1. 用 reflog 找到被丢失的提交
git reflog show master
# → c7c8e29 master@{1}: commit (initial): 初始化版本

# 2. 立刻建保险分支，防止 git gc 回收
git branch rescue-local-20261024 c7c8e29

# 3. 把需要的文件单独捞回来（比整分支 reset 安全，不会覆盖现有文件）
git checkout c7c8e29 -- script.py my_function/ identifier.sqlite

# 4. 提交
git commit -m "恢复 2026-10-24 本地初始化版本"
```

教训：
- **远端仓库如果只是带 README 的空模板**，和本地代码没有共同祖先，不要直接 `checkout -B` 或 `pull`，否则本地代码会被"清空"。
- 无共同祖先时，优先用「`git checkout <SHA> -- 指定文件`」而不是 `merge --allow-unrelated-histories`，后者容易因未跟踪文件冲突报错。

---

## 10. 查看与排查

```bash
git ls-files                       # 列出所有已跟踪文件
git ls-files | grep <关键字>         # 配合 grep 查找
git show <SHA>:<文件路径>            # 不看切换分支，直接打印历史版本内容
git remote show origin             # 查看远端详细信息
git count-objects -v               # 查看仓库体积构成
git status --ignored               # 查看被忽略的文件
```

---

## 11. 速查表

| 目的 | 命令 |
|---|---|
| 看状态 | `git status -s` |
| 看日志 | `git log --oneline --graph --all` |
| 暂存全部 | `git add -A` |
| 提交 | `git commit -m "msg"` |
| 改上次提交 | `git commit --amend` |
| 建并切分支 | `git switch -c <name>` |
| 合并分支 | `git merge <name>` |
| 放弃合并 | `git merge --abort` |
| 拉 | `git pull --rebase` |
| 推 | `git push` / 首次 `git push -u origin <分支>` |
| 撤销工作区改动 | `git restore <file>` |
| 撤销暂存 | `git restore --staged <file>` |
| 撤销提交（保留历史） | `git revert <SHA>` |
| 撤销提交（丢弃改动） | `git reset --hard HEAD~1` ⚠️ |
| 找回丢失提交 | `git reflog` → `git branch rescue <SHA>` |
| 临时搁置 | `git stash` / `git stash pop` |
| 摘出已跟踪文件 | `git rm -r --cached <路径>` |

---

## 12. 危险命令红名单

执行前停三秒：

| 命令 | 风险 |
|---|---|
| `git reset --hard` | 工作区改动瞬间蒸发，不可通过 reflog 找回未提交的改动 |
| `git push -f` / `--force` | 覆盖远端历史，坑全队；用 `--force-with-lease` 替代 |
| `git checkout -B <分支> <起点>` | 强制移动分支指针，丢弃该分支未推送的提交 |
| `git clean -fd` | 删除所有未跟踪文件（永远先 `-n` 预览） |
| `git branch -D` | 强制删分支，未合并的提交会失去引用 |
| `git stash clear` | 清空全部暂存的工作进度 |
| `rm -rf .git` | 整个仓库历史归零 |

**通用防护习惯：**

```bash
git branch backup-$(date +%Y%m%d)   # 危险操作前的一条命
git stash                           # 有未提交改动时先存起来
git push --force-with-lease         # 强推的唯一正确姿势
```

---

## 13. PyCharm 图形界面对照

| 操作 | PyCharm 位置 |
|---|---|
| 提交 | 左侧 Commit 面板（Alt+0）或 Ctrl+K |
| 推送 | Ctrl+Shift+K |
| 拉取 | Git → Pull |
| 查看历史 | 左下 Git 工具窗（Alt+9） |
| 分支 | 右下角分支选择器 |
| 回滚提交 | Git 日志 → 右键提交 → Revert Commit |
| 找丢失的提交 | Git 工具窗 → 右键仓库 → **Show Git Reflog**（或命令行 `git reflog`） |

> PyCharm 在分支与远端不一致时可能自动执行 `checkout -B` 类操作。
> 遇到弹窗提示"分支将被重置/覆盖"时，先在终端跑一条 `git branch backup-日期` 再点确认。
