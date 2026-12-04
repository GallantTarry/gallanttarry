# 💯Git和GitHub核心概念大串讲

Git 是运行在本地的分布式版本控制系统（底层本质是一个基于内容寻址的快照文件系统），而 GitHub 是基于 Git 构建的云端代码托管与协作平台——简单来说，Git 负责在本地记录“代码怎么变”，GitHub 负责在云端解决“多人怎么一起改”。

## 一、空间模型：四大区域与数据流转

Git 的日常操作本质上是让代码在四个存储区域之间流转，理解下图中的箭头就能串联起最核心的日常命令：

![Git核心数据流转架构图](../../media/Git核心数据流转架构图.jpg)

- **工作区（Workspace）**：本地磁盘上直接看到和编辑源码的普通目录；搭配 `.gitignore` 文件可声明忽略规则，防止将密钥、编译产物或依赖包误纳入版本追踪。
- **暂存区（Stage / Index）**：位于隐藏目录 `.git` 下的临时缓冲索引，使用 `git add` 可将工作区的零散改动筛选放入此处，攒够一组完整逻辑后再统一打包。
- **版本库（Repository）**：本地的正式历史数据库，执行 `git commit` 会把暂存区的内容生成一张不可篡改的永久快照，并计算出唯一的 SHA-1 哈希值作为身份证。
- **远程仓库（Remote）**：托管在 GitHub 上的云端版本库，通过 `git push` 将本地历史快照推送到云端；通过 `git fetch` 拉取云端更新到本地远程跟踪分支（不改动当前工作区），或通过 `git pull`（先 `fetch` 再自动执行合并或变基）同步最新进展并更新当前分支与工作区。

## 二、时间模型：提交、分支与 HEAD 指针

Git 高效的秘诀在于抛弃了“按文件对比差异”和“复制文件夹建分支”的传统做法，把一切都抽象为**快照节点与轻量级指针**：

- **提交节点（Commit）**：每次提交都会记录当前项目的文件树快照，并包含指向父节点（上一次提交；合并提交则会指向多个父节点）的指针，无数个节点由此串联成一张可完整回溯的**有向无环图（DAG）**，在单一分支视角下呈现为清晰的线性时间链。
- **分支（Branch）**：本质上只是一个指向某个提交节点的轻量级文本指针（如默认主干 `main`），创建新分支仅仅是新建一个 41 字节的指针文件（40 位哈希值 + 换行符），耗时近乎为零。
- **当前指针（HEAD）**：指向当前所在分支的“指针的指针”（若直接指向某次历史提交，则进入“分离头指针 / Detached HEAD”状态）。产生新提交时，`HEAD` 会带着当前分支指针一起向前移动一格；使用 `git switch`（推荐）或 `git checkout` 切换分支时，`HEAD` 会改指目标分支，并将工作区同步更新为该分支对应的快照状态（若当前工作区存在未提交改动且无冲突，Git 默认会保留并带过去；发生冲突时则会阻止切换）。

## 三、多线收束：合并、变基与冲突处理

当多条分支各自演进后，将代码整合回主干有两种核心路径：

- **合并（Merge）**：执行 `git merge` 将目标分支的改动整合进来。若当前分支未产生新分叉，Git 默认执行**快进合并（Fast-Forward）**，仅将指针直接前移；若两条分支各自演进发生分叉，则会寻找共同祖先执行三方合并，生成一个新的“合并提交节点”。这种方式完整保留了真实的并行开发轨迹，但分支繁多时历史图谱会呈网状交织。
- **变基（Rebase）**：执行 `git rebase` 会把当前分支的新增提交逐个“摘下”，重新嫁接到目标分支的最新节点之后，从而整理出一条干净笔直的线性历史（**黄金法则**：只对尚未推送到远程的本地私有分支做变基，切勿改写公共分支历史；若私有特性分支曾推送过，变基后推送务必使用 `git push --force-with-lease` 而非裸 `--force`）。
- **冲突（Conflict）**：当两条分支修改了同一文件的同一区域，Git 无法自动裁决并会暂停整合，在源码中插入 `<<<<<<<`、`=======`、`>>>>>>>` 冲突标记。手动清理标记、保留最终代码后，执行 `git add` 标记已解决——随后按场景收束：合并流程执行 `git commit` 完成收尾，变基流程则执行 `git rebase --continue` 继续推进（任一流程均可随时用 `--abort` 放弃整合、恢复原状）。

## 四、本地后悔药：撤销、回退、反做与急救

- **单文件撤销（Restore）**：尚未提交时，用 `git restore <file>` 丢弃工作区未暂存的修改，或用 `git restore --staged <file>` 将误放入暂存区的文件撤回工作区，精准止损而不影响其他文件。
- **指针回退（Reset）**：使用 `git reset` 直接将当前分支指针倒退回指定的历史节点，可通过 `--soft`（保留暂存区与工作区改动）、`--mixed`（默认，清空暂存区但保留工作区改动）或 `--hard`（彻底清空改动）控制影响范围，适合修正尚未推送到远程的本地失误。
- **反向抵消（Revert）**：使用 `git revert` 会生成一次全新的“反向提交”来抵消某次历史提交的改动，不抹除既有历史记录，适合修复已经推送到 GitHub 公共分支上的错误。
- **现场储藏（Stash）**：代码写了一半需紧急切换分支修 Bug 时，用 `git stash` 将未完成的改动压入临时栈中使工作区恢复干净，处理完紧急任务后再用 `git stash pop` 恢复现场（注意：默认只储藏已被追踪文件的改动，若包含尚未 `add` 过的新建文件，需加上 `-u` 参数，即 `git stash push -u -m "备注"`）。
- **终极急救（Reflog）**：哪怕手滑执行了 `git reset --hard` 或误删分支，只要提交曾经存在过，都可以用 `git reflog` 查看本地 `HEAD` 的历史移动日志，找回对应哈希值并一键恢复（误回退推荐直接执行 `git reset --hard <hash>`，比会随操作动态偏移的 `HEAD@{n}` 更不易手滑；误删分支则用 `git switch -c <分支名> <hash>` 原地重建。注意：从未 `commit` 过的本地改动一旦被清空，`reflog` 也无法找回；且 Reflog 仅保存在本地、不会推送到远程，有默认过期清理机制——可达记录默认保留 90 天，不可达记录默认仅保留 30 天，到期后会随 `git gc` 垃圾回收被彻底清除）。

## 五、云端协同：GitHub 的核心生态机制

当本地仓库通过远程别名（通常命名为 `origin`）与 GitHub 关联后，工作流便从单机记录延伸至多人工程协作：

- **复刻（Fork）与克隆（Clone）**：面对没有直接写入权限的开源仓库，先在 GitHub 网页端点击 Fork 复制一份独立仓库到自己名下，再通过 `git clone` 下载到本地开发；日常需要同步原仓库最新进展时，通常会额外绑定一个名为 `upstream` 的上游远程别名。
- **拉取请求（Pull Request，简称 PR）**：GitHub 协作的核心枢纽——将改动推送到自己的分支或 Fork 仓库后，向原仓库发起 PR，请求维护者进行代码审查（Code Review）、讨论并合入主分支。合入时可按团队规范选择 **Merge commit**（保留完整分支轨迹）、**Squash and merge**（将多个零散提交压缩为单条干净提交）或 **Rebase and merge**（线性重放至主干末端）。
- **议题（Issues）与版本发布（Releases）**：Issues 用于汇报 Bug、讨论需求，并可通过 `Closes #编号` 等关键词与 PR 自动联动关闭；Releases 则基于 Git 标签（Tag）打包特定节点的源码与编译产物，对外发布正式版本。
- **自动化流水线（GitHub Actions）**：内置的云端 CI/CD 引擎，可监听代码推送、PR 或标签发布事件，自动拉起云端容器执行单元测试、代码规范检查、编译打包或静态站点部署（如自动发布至 GitHub Pages）。

## 六、实操命令闭环：从零初始化到云端协作

把前五章的概念串成可直接落地的终端动作，覆盖个人开发、团队分支协作、开源 PR 贡献与紧急排错四条高频主线。

### 1. 环境初始化与首次上云

首次配置本机 Git 身份与 SSH 免密通道，并将本地项目推送到 GitHub 新建空仓库（建仓时切勿勾选自动生成 `README` 或 `.gitignore`，以免远程已有初始提交导致首次推送报 `non-fast-forward` 拒收）：

```bash
# 1. 全局身份与默认主分支配置（每台设备仅需执行一次）
git config --global user.name "YourName"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main

# 2. 生成 SSH 密钥（将 ~/.ssh/id_ed25519.pub 内容填入 GitHub -> Settings -> SSH keys）
ssh-keygen -t ed25519 -C "you@example.com"
ssh -T git@github.com   # 看到 "successfully authenticated" 即打通

# 3. 本地建库 -> 配置 .gitignore 并确认状态 -> 暂存 -> 首次提交 -> 关联远程并推送
git init
# 先配置好 .gitignore（排除密钥、依赖包与编译产物），再用 git status 确认待提交文件
git status
git add .
git commit -m "feat: initialize project"
git remote add origin git@github.com:<user>/<repo>.git
git push -u origin main # -u 绑定上游跟踪，后续直接 git push 即可
```

### 2. 日常特性开发与分支收束

遵循「主干保持干净、新需求拉分支、收束前先同步、合入后即清理」的工程节奏：

```bash
# 1. 基于最新主干切出特性分支
git switch main
git pull --ff-only
git switch -c feat/user-auth

# 2. 编码、审查改动并按逻辑分批提交
git diff
git add src/auth.js
git commit -m "feat(auth): add token validation"

# 3. 同步远程主干进展并整理提交历史（未推送前可安全变基）
git fetch origin
git rebase origin/main
# 若触发冲突：手动解决标记 -> git add <冲突文件> -> git rebase --continue

# 4. 推送特性分支（用于发起 PR）或本地合并后清理
git push -u origin feat/user-auth
# PR 合入后，切回主干同步并删除已废弃的本地分支
git switch main
git pull --ff-only
git branch -d feat/user-auth   # 若 PR 采用 Squash/Rebase 合入导致哈希变化，改用 -D 删除
```

### 3. 开源协同闭环（Fork / PR / Tag 发版）

参与外部开源项目，以及为自有项目打标签并配合 GitHub Releases / Actions 发版的标准流程：

```bash
# 1. 克隆自己 Fork 后的仓库，并绑定原作者仓库为 upstream
git clone git@github.com:<your-name>/<repo>.git
cd <repo>
git remote add upstream git@github.com:<owner>/<repo>.git
git remote -v

# 2. 每次开新坑前，先将上游最新代码快进同步到自己的 main
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main

# 3. 拉出独立修复分支 -> 提交 -> 推送到自己的 origin -> 网页端发起 PR（描述中可写 Closes #12）
git switch -c fix/readme-typo
git add README.md
git commit -m "docs: fix broken link in README"
git push -u origin fix/readme-typo

# 4. 维护者发版：打附注标签并推送至远端（若已配置监听 Tag 的 GitHub Actions，即可自动触发打包并发布至 GitHub Releases）
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

### 4. 高频排错与急救速查表

| 实际场景 | 执行命令 | 安全边界与说明 |
| :--- | :--- | :--- |
| 查看清晰分支拓扑图 | `git log --oneline --graph --all` | 只读查询，随时用来核对分支与 `HEAD` 位置 |
| 丢弃工作区误改 | `git restore <file>` | **不可逆**，未暂存的修改会直接丢失 |
| 撤回误 `add` 的文件 | `git restore --staged <file>` | 安全，仅移出暂存区，保留工作区代码 |
| 补改最近一次提交信息/漏文件 | `git commit --amend` | 仅限**未推送**的本地提交，会改写当前哈希 |
| 临时切分支先存现场（含新建文件） | `git stash push -u -m "wip"` / `git stash pop` | `-u` 会一并暂存未追踪的新建文件；`git stash list` 可查栈内记录 |
| 撤销最近一次本地提交（保留代码） | `git reset --soft HEAD~1` | 仅限**未推送**分支；改动退回暂存区待重提 |
| 私有分支变基后安全更新远程分支 | `git push --force-with-lease` | 仅限**个人私有分支**；比裸 `--force` 安全，可防意外覆盖他人提交 |
| 抵消已推送到公共分支的错误提交 | `git revert <commit-hash>` | **协作安全**，新增反向提交，不改写公共历史 |
| 误执行 `reset --hard` 回错版本 | `git reflog` → `git reset --hard <hash>` | 优先用具体哈希（`HEAD@{n}` 会随操作偏移）；仅限已 `commit` 记录，未提交改动清空后无法找回，且需在过期（默认 30 天）前操作 |
| 误删未合并的本地分支 | `git reflog` → `git switch -c <分支名> <hash>` | 按被删分支末次提交哈希原地重建，避免用 `reset` 误覆盖当前分支 |

---

<tukuai-player url="media/videos/Git概念大串讲.mp4" title="Git概念大串讲"></tukuai-player>

[Git概念大串讲](https://www.bilibili.com/video/BV1ySLc6QEcB/)