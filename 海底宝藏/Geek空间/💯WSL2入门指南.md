# 💯WSL2入门指南

**WSL 2（Windows Subsystem for Linux 2）让你无需双系统重启或重型虚拟机，就能在 Windows 里直接运行完整的 Linux 内核与开发工具。**

本指南专为新手减负：**只需 5 分钟就能跑通环境，日常只需记住 4 条核心命令**；至于内存回收、代理配置和底层原理，遇到时再按需查阅即可。

---

## 一、5 分钟快速安装与初始化

### 1. 前置条件

- **操作系统**：Windows 11，或 Windows 10 版本 2004 及以上（内部版本 `19041` 及以上）。
- **硬件虚拟化**：打开任务管理器「性能 → CPU」，确认右下角显示「虚拟化：已启用」（若未启用，需在开机进主板 BIOS/UEFI 中开启 Intel VT-x / AMD-V）。

### 2. 一键安装

1. 以**管理员身份**打开 **Windows Terminal**（PowerShell 或命令提示符），运行：

```powershell
wsl --install
```

该命令会自动启用底层虚拟化组件、拉取最新 Linux 内核，并默认安装 **Ubuntu**。

> **下载卡在 `0.0%` 怎么办？** 如果设备无法正常连接 Microsoft Store，可改用下方的直接网页下载模式兜底：

```powershell
wsl --install --web-download -d Ubuntu
```

2. 安装完成后**重启电脑**，让底层虚拟化组件正式生效。

### 3. 创建默认 Linux 账户

重启后系统会自动弹出 Ubuntu 终端完成解包，并依次提示设置用户名和密码（`Enter new UNIX username:` / `New password:`）：

- **输入密码时屏幕无回显**：Linux 终端输入密码不会显示字符或星号，光标也不会移动。直接盲打密码后回车，再输入一次确认即可。
- **账户独立**：该账户与 Windows 密码无关，默认拥有 `sudo` 管理员权限，可自行设定。

### 4. 两步验收

1. 终端出现类似 `dev@host:~$` 的提示符，说明初始化成功（`~` 代表你的 Linux 家目录 `/home/<用户名>`，`$` 代表普通用户）。
2. 在 Windows PowerShell 中输入以下命令，确认 `VERSION` 一栏显示为 `2`：

```powershell
wsl -l -v
```

---

## 二、日常启动与装好后的第一步

### 1. 日常怎么打开 Ubuntu？

| 启动方式 | 操作步骤 | 适用场景 |
| --- | --- | --- |
| **Windows Terminal 下拉菜单**（推荐） | 打开终端，点击标签栏右侧下拉箭头 `v`，选择 `Ubuntu` | 与 PowerShell 多标签并行工作，体验最流畅 |
| **命令行直接进入** | 在 PowerShell / CMD 中输入 `wsl ~` 回车；退出输入 `exit` | 键盘流快速切入，直接落到 Linux 家目录 |
| **开始菜单启动** | 按 `Win` 键搜索并打开 `Ubuntu` | 需要独立终端窗口时使用 |

> **养成好习惯**：命令行输入 `wsl ~`（带波浪号）会直接进入 Linux 家目录 `~`；如果只输入 `wsl`，会停留在当前 Windows 目录对应的 `/mnt/c/...` 下，容易误把代码建在 Windows 盘里。主力使用 Linux 的同学，也可以在 Windows Terminal 的「设置 → 启动 → 默认配置文件」中直接把 `Ubuntu` 设为默认。

### 2. 装好后的第一步（获取正反馈）

进入 Ubuntu 终端后，建议立刻做两件小事验证环境是否畅通：

1. **更新软件包索引**：

```bash
sudo apt update
```

2. **配合 VS Code 开发（推荐）**：在 Windows 端的 VS Code 中安装官方 **WSL** 扩展。之后在 Ubuntu 终端的任意项目目录下输入 `code .`，即可直接用 Windows 的 VS Code 无缝编辑和调试 Linux 里的代码。

---

## 三、高频避坑指南（按需查阅）

> **减负提示**：第 1 条“文件存放红线”建议**立刻记住**；第 2、3 条的内存与网络配置，刚装完可以完全不管，等电脑内存吃紧或挂代理报错时再回来抄作业。

### 1. 文件互通与性能红线（必看）

- **在 Linux 里看 Windows 文件**：Windows 盘符自动挂载在 `/mnt/c/`、`/mnt/d/` 下。
- **在 Windows 里看 Linux 文件**：在资源管理器地址栏输入 `\\wsl.localhost\Ubuntu`，或者直接在 Ubuntu 终端里输入以下命令弹窗打开当前目录：

```bash
explorer.exe .
```

- **性能红线（工具在哪边，源码放哪边）**：
  WSL 2 的 Linux 目录位于高速 ext4 虚拟磁盘；但通过 `/mnt/c/` 读写 Windows 盘符需要经过跨系统协议转换，执行 `git status`、`npm install`、Maven/Cargo 编译等大量小文件操作时，**速度会慢数倍甚至一个数量级**。
  - **在 WSL 2 中运行的项目**：源码一律放在 Linux 家目录下（如 `~/projects`）。VS Code（搭配 WSL 扩展）和现代 JetBrains IDE（如 IntelliJ IDEA）均可直接打开 Linux 侧目录，无需把代码迁就放回 C 盘。
  - **在 Windows 原生环境开发的项目**：源码继续留在 NTFS 磁盘（如 `D:\projects`）。

### 2. 内存占用过高与自动回收（按需配置）

WSL 2 默认会将空闲内存留作文件缓存，长时间使用后，任务管理器里的 `VmmemWSL` 进程可能会常驻占用数 GB 内存。

如果觉得电脑内存吃紧，在 Windows 用户根目录 `%UserProfile%\.wslconfig`（即 `C:\Users\<你的Windows用户名>\.wslconfig`，没有就新建一个，**用记事本保存时注意去掉 `.txt` 后缀**）中写入：

```ini
[wsl2]
memory=8GB
swap=2GB

[experimental]
autoMemoryReclaim=gradual
```

- `memory`：限制 WSL 2 最大可用内存（建议设为本机总内存的 1/3～1/2）。
- `autoMemoryReclaim=gradual`：空闲时逐步将缓存内存归还给 Windows。
- **生效方式**：保存文件后，在 PowerShell 运行 `wsl --shutdown` 彻底关闭虚拟机，等待约 8 秒重新打开 Ubuntu 即可。平时想一键释放全部 WSL 内存，也执行这条命令。

### 3. 代理报错与镜像网络模式（按需配置）

Windows 开启代理软件时，启动 WSL 2 可能会提示：`检测到 localhost 代理配置，但未镜像到 WSL。`

- **不需要在 Linux 里走代理**：直接忽略该提示，不影响本地使用。
- **需要 WSL 自动复用 Windows 代理或改善 VPN 兼容性**（要求 **Windows 11 22H2 及以上**）：在 `%UserProfile%\.wslconfig` 的 `[wsl2]` 下追加以下两项，然后执行 `wsl --shutdown` 重启：

```ini
[wsl2]
networkingMode=mirrored
autoProxy=true
```

开启镜像网络后，不仅代理与 VPN 兼容性大幅提升，还能在 Linux 中直接用 `localhost` 访问宿主机监听的服务。

---

## 四、进阶理解：架构原理与选型参考

等你已经用 WSL 2 跑顺手了，可以花 1 分钟理清它背后的三层结构：

- **WSL（子系统框架）**：Windows 提供的集成层，负责管理发行版、打通终端会话、文件系统与网络端口。
- **WSL 2（轻量级虚拟化后端）**：基于 Hyper-V 轻量级虚拟机运行微软维护的**真实 Linux 内核**，具备完整系统调用兼容性，支持 Docker、systemd 等原生特性。
- **Ubuntu（Linux 发行版）**：运行在内核之上的用户态系统，提供 Bash、`apt` 包管理与标准目录。

<style>
.wsl-arch-card { box-sizing: border-box; margin: 1.1rem 0; padding: 1rem; border-radius: 0.65rem; background: #141e2b; border: 1px solid #2a3c52; color: #e8f0f8; }
.wsl-arch-card svg { display: block; width: 100%; height: auto; }
.wsl-arch-caption { margin: 0.65rem 0 0; font-size: 0.88rem; color: #b5c7da; }
</style>

<figure class="wsl-arch-card">
  <svg viewBox="0 0 760 280" role="img" aria-label="WSL 2 与 Windows 宿主机架构及文件系统边界示意图" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <marker id="wsl-arrow-teal" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 1 1 L 9 5 L 1 9 z" fill="#4fd1c5"/>
      </marker>
      <marker id="wsl-arrow-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 1 1 L 9 5 L 1 9 z" fill="#f6ad55"/>
      </marker>
    </defs>
    <rect x="20" y="20" width="244" height="240" rx="10" fill="#1c2a3a" stroke="#3b536e" stroke-width="1.5"/>
    <text x="38" y="48" fill="#f4f8fc" font-size="15" font-weight="700" font-family="system-ui,-apple-system,sans-serif">Windows 宿主机</text>
    <rect x="38" y="64" width="208" height="72" rx="7" fill="#24364a" stroke="#476382" stroke-width="1"/>
    <text x="52" y="88" fill="#e8f0f8" font-size="13" font-weight="600" font-family="system-ui,-apple-system,sans-serif">前端入口与工具</text>
    <text x="52" y="108" fill="#b7cade" font-size="11.5" font-family="system-ui,-apple-system,sans-serif">Windows Terminal · IDE</text>
    <text x="52" y="125" fill="#b7cade" font-size="11.5" font-family="system-ui,-apple-system,sans-serif">资源管理器 · WSLg 窗口</text>
    <rect x="38" y="152" width="208" height="90" rx="7" fill="#24364a" stroke="#476382" stroke-width="1"/>
    <text x="52" y="176" fill="#e8f0f8" font-size="13" font-weight="600" font-family="system-ui,-apple-system,sans-serif">NTFS 磁盘（C:\ / D:\）</text>
    <text x="52" y="198" fill="#b7cade" font-size="11.5" font-family="system-ui,-apple-system,sans-serif">Windows 原生文件与文档</text>
    <text x="52" y="218" fill="#b7cade" font-size="11.5" font-family="system-ui,-apple-system,sans-serif">适合：Windows 原生开发</text>
    <rect x="464" y="20" width="276" height="240" rx="10" fill="#1c2a3a" stroke="#4fd1c5" stroke-width="1.5"/>
    <text x="482" y="48" fill="#f4f8fc" font-size="15" font-weight="700" font-family="system-ui,-apple-system,sans-serif">WSL 2 轻量级虚拟机（Hyper-V）</text>
    <rect x="482" y="64" width="240" height="72" rx="7" fill="#24364a" stroke="#476382" stroke-width="1"/>
    <text x="496" y="88" fill="#e8f0f8" font-size="13" font-weight="600" font-family="system-ui,-apple-system,sans-serif">Ubuntu 用户态 + Linux 内核</text>
    <text x="496" y="108" fill="#b7cade" font-size="11.5" font-family="system-ui,-apple-system,sans-serif">Bash · apt · Docker · 后端服务</text>
    <text x="496" y="125" fill="#b7cade" font-size="11.5" font-family="system-ui,-apple-system,sans-serif">systemd · 完整 Linux 系统调用</text>
    <rect x="482" y="152" width="240" height="90" rx="7" fill="#1d353a" stroke="#4fd1c5" stroke-width="1"/>
    <text x="496" y="176" fill="#e8f8f5" font-size="13" font-weight="600" font-family="system-ui,-apple-system,sans-serif">ext4 虚拟磁盘（~ /home）</text>
    <text x="496" y="198" fill="#a8e6df" font-size="11.5" font-family="system-ui,-apple-system,sans-serif">原生 Linux 文件 I/O（高速）</text>
    <text x="496" y="218" fill="#a8e6df" font-size="11.5" font-family="system-ui,-apple-system,sans-serif">推荐：存放 WSL 侧项目源码</text>
    <line x1="272" y1="100" x2="456" y2="100" stroke="#4fd1c5" stroke-width="1.8" marker-start="url(#wsl-arrow-teal)" marker-end="url(#wsl-arrow-teal)"/>
    <text x="364" y="88" text-anchor="middle" fill="#e8f0f8" font-size="11.5" font-weight="600" font-family="system-ui,-apple-system,sans-serif">终端会话与端口互通</text>
    <text x="364" y="117" text-anchor="middle" fill="#9fc5d6" font-size="11" font-family="ui-monospace,Consolas,monospace">wsl · localhost / mirrored</text>
    <line x1="272" y1="170" x2="456" y2="170" stroke="#4fd1c5" stroke-width="1.8" marker-end="url(#wsl-arrow-teal)"/>
    <text x="364" y="159" text-anchor="middle" fill="#a8e6df" font-size="11" font-family="ui-monospace,Consolas,monospace">\\wsl.localhost\Ubuntu</text>
    <text x="364" y="186" text-anchor="middle" fill="#9fc5d6" font-size="11" font-family="ui-monospace,Consolas,monospace">explorer.exe .</text>
    <line x1="456" y1="224" x2="272" y2="224" stroke="#f6ad55" stroke-width="1.8" stroke-dasharray="5 3" marker-end="url(#wsl-arrow-amber)"/>
    <text x="364" y="213" text-anchor="middle" fill="#fbd38d" font-size="11" font-family="ui-monospace,Consolas,monospace">/mnt/c/（9P 跨系统协议）</text>
    <text x="364" y="240" text-anchor="middle" fill="#f6ad55" font-size="11" font-family="system-ui,-apple-system,sans-serif">高频小文件读写较慢，勿放源码</text>
  </svg>
  <figcaption class="wsl-arch-caption">WSL 2 架构与跨系统通道示意：日常在 Linux 中编译或运行的项目应留在右侧 ext4 虚拟磁盘（<code>~</code>），减少跨 <code>/mnt/c/</code> 的高并发 I/O。</figcaption>
</figure>

### 与传统虚拟机、双系统的取舍

| 维度 | WSL 2 | 传统虚拟机（VMware / VirtualBox） | 双系统 |
| --- | --- | --- | --- |
| **启动与切换** | 秒级启动，与 Windows 同屏并行 | 需完整引导系统，耗时数十秒 | 需重启电脑切换，无法同时使用 |
| **资源占用** | 内存动态分配（可配置自动回收） | 需预先切分固定内存与大块磁盘 | 独占整机硬件，无虚拟化损耗 |
| **跨系统互通** | 终端、剪贴板、文件系统与端口原生互通 | 需配置共享文件夹与端口映射 | 互通不便，通常需中转分区 |
| **典型定位** | 日常后端开发、命令行工具链、Docker 与 Linux 构建 | 需要完整桌面隔离、快照回滚或非 WSL 内核测试 | 重度原生 Linux 桌面、底层驱动或硬件直通场景 |

### 适用场景与工程边界

- **强烈推荐用 WSL 2**：后端服务与容器（Docker、Redis、MySQL、Nginx）、命令行开发（Python / Node.js / Go / Rust / Shell）、跨平台编译验证、轻量 Linux 图形应用（Windows 11 内置 WSLg）。
- **继续留在 Windows 原生环境**：Windows 原生桌面端软件、游戏渲染、重度依赖本机外设与驱动的调试。

---

## 五、命令速查（分层版）

不用背！日常只需掌握前 4 条，其余遇到问题再查。

### 1. 核心必会（4 条）

| 命令 | 执行位置 | 作用说明 |
| --- | --- | --- |
| `wsl --install` | PowerShell（管理员） | 一键启用组件并安装默认发行版（Ubuntu） |
| `wsl ~` | PowerShell / CMD | 启动默认发行版并直接进入 Linux 家目录 `~` |
| `explorer.exe .` | **Linux 终端内** | 用 Windows 资源管理器打开当前所在的 Linux 目录 |
| `exit` | **Linux 终端内** | 退出当前 Linux 会话返回 Windows 终端 |

### 2. 救急排错（3 条）

| 命令 | 执行位置 | 作用说明 |
| --- | --- | --- |
| `wsl -l -v` | PowerShell / CMD | 查看已安装发行版、运行状态及版本（确认是否为 2） |
| `wsl --shutdown` | PowerShell / CMD | 彻底关闭 WSL 2 虚拟机，一键释放内存并使 `.wslconfig` 生效 |
| `wsl --install --web-download -d Ubuntu` | PowerShell（管理员） | 绕过 Microsoft Store 直接下载安装，解决卡在 `0.0%` |

### 3. 进阶与运维备查（按需展开）

<details>
<summary>点击展开：多发行版管理、备份迁移、重置密码与卸载命令</summary>

以下命令均在 **Windows PowerShell 或命令提示符**中运行：

| 类别 | 命令 | 作用说明 |
| --- | --- | --- |
| 安装与更新 | `wsl --list --online`（简写 `wsl -l -o`） | 列出官方支持在线安装的全部 Linux 发行版 |
| 安装与更新 | `wsl --update` | 更新 WSL 核心与内置 Linux 内核至最新版本 |
| 状态查看 | `wsl --status` | 查看默认发行版、默认 WSL 版本与内核状态 |
| 状态查看 | `wsl --version` | 查看 WSL、内核、WSLg 等各组件的具体版本号 |
| 启动与切换 | `wsl -d <发行版>` | 启动指定名称的发行版 |
| 启动与切换 | `wsl -u root` | 以 `root` 身份进入（忘记普通用户密码时，进去后用 `passwd <用户名>` 重置） |
| 停止与默认 | `wsl --terminate <发行版>`（简写 `wsl -t`） | 强制停止某一个指定发行版 |
| 停止与默认 | `wsl --set-default <发行版>`（简写 `wsl -s`） | 设置直接运行 `wsl` 时默认启动的发行版 |
| 停止与默认 | `wsl --set-version <发行版> 2` | 将旧的 WSL 1 发行版转换为 WSL 2 |
| 备份与卸载 | `wsl --export <发行版> <路径.tar>` | 将整个发行版打包导出为 `.tar` 归档用于备份或迁移 |
| 备份与卸载 | `wsl --import <新名称> <安装目录> <路径.tar>` | 从 `.tar` 归档导入发行版到指定目录（可用于迁移出 C 盘） |
| 备份与卸载 | `wsl --unregister <发行版>` | 注销并**不可逆删除**该发行版及其虚拟磁盘内的全部文件 |

</details>

---

参考依据：微软《Install Linux on Windows with WSL》《Comparing WSL versions》《Basic commands for WSL》《Advanced settings configuration in WSL》《Run Linux GUI apps on WSL》《Accessing network applications with WSL》。