# 💯WiX构建Java安装包

> **成熟桌面软件的交付终局，从来不是一个“单文件自解压壳”，而是一套“正规安装向导 + 固态磁盘落盘 + 双重数字签名 + 标准生命周期管理”的工业级工程体系。**  
> 本文将摒弃一切奇技淫巧，以 Java 21 桌面效率套件 **ToolKit 1.9.9** 的真实发版全流程为蓝本，手把手带你用 JDK 官方打包器 **`jpackage`** 配合微软工业标准 **WiX Toolset v3.14**，完成运行时按需裁剪、外置原生工具链注入、自定义安装向导视觉（`dialog.bmp` / `banner.bmp`）、零乱码中文许可协议（RTF Unicode 转义）以及 `.exe` + `.msi` 双重代码签名的完整科班闭环。

---

## 一、为什么成熟软件的终局不是“单一可执行文件”？

很多独立开发者在刚做出第一款桌面软件时，都有过强烈的“单文件执念”——无论是 Python 里的 `PyInstaller -F`，还是 Java 里用套壳工具或 WinRAR 自解压（SFX）把整个运行环境和 `.jar` 塞进一个单独的 `.exe` 里，觉得发给别人只有一个文件才叫“清爽”。

但只要你真正把单文件软件发给公网用户，很快就会撞上三堵残酷的南墙：

1. **安全软件的高压查杀重灾区**：不管是 Python 单文件还是 RAR 自解压启动器，底层本质都是一个**自解压外壳（Dropper / Wrapper）**。比如我早年开发的 `BlackHole` 就经常被火绒等杀毒软件拦截查杀，最经典的报毒特征就是 `Trojan/PythonShell`。这真不能全怪安全软件“误杀”——一个没有任何发行商信息、不走标准安装注册流程、双击瞬间就悄悄往系统 `%TEMP%` 临时目录释放一堆 `.dll` / `.exe` 并隐蔽拉起子进程的文件，在行为启发式引擎眼里，与木马释放器几乎一模一样。
2. **每一次启动都在承受无意义的解压损耗**：单文件壳每次双击打开，都要先把几十甚至上百兆的运行时重新解压到临时目录才能拉起主界面；而采用**正规安装**的软件，所有运行时库、字节码包与原生引擎在安装那一刻就已经平铺安放在固态硬盘的固定目录中，此后每一次双击快捷方式都是**零解压、毫秒级直接装载进内存**。
3. **完整的生命周期与可追溯体验**：绿色单文件放在桌面上，有文件整理习惯的用户看着难受，不得不自己去 D 盘建文件夹搬家、再手动发送桌面快捷方式；万一不小心手滑删了桌面上的单文件，整个软件就直接灰飞烟灭。而标准 `.msi` 安装包支持**自定义安装盘符、自动创建高清桌面与开始菜单快捷方式、控制面板标准卸载以及跨版本自动覆盖升级**——误删了快捷方式，主程序依然稳稳躺在安装目录里；不想用了，点一下系统“已安装的应用”就能干干净净卸载。

随着现代 Windows 安全基线（SmartScreen、内核驱动保护、ASR 攻击面减少规则）持续收紧，短期绕过式的“黑科技”维护成本越来越高。单就 x64 Windows 桌面端而言，**`jpackage` + WiX Toolset + Authenticode 双重数字签名**，就是当今最正规、最稳定、最经得起时间检验的科班方案。

---

## 二、全链路架构与数据流转图

在敲下第一行命令之前，先从全局视角看清 **ToolKit 1.9.9** 从源码 Fat-JAR 到最终签名 `.msi` 安装包的四阶段闭环。注意观察其中的**两次数字签名节点**与**外置引擎注入时机**——顺序一旦颠倒，要么签名失效，要么触发杀软拦截：

```mermaid
flowchart TD
    subgraph S1["阶段一：构建输入与模块化运行时镜像 (jpackage app-image)"]
        A1["Maven Shade 产物 ToolKit-1.9.9.jar"] -->|"重命名放入纯净 input 目录"| A2["jpackage --type app-image"]
        M1["JPMS 模块清单 java.se + jdk.compiler 等"] -->|"jlink 按需裁剪 OpenJDK 21"| A2
        I1["外部高清图标 logo_app.ico"] -->|"置于 input 之外防重复冗余"| A2
        A2 -->|"生成免安装独立镜像"| B1["image_out/ToolKit/"]
    end

    subgraph S2["阶段二：启动器首签与外置原生引擎注入 (关键工序)"]
        B1 -->|"清除 ToolKit.exe 默认只读属性"| B2["SignTool + tukuai.pfx 首次签名"]
        B2 -->|"加盖 SHA-256 与 DigiCert 时间戳"| B3["已签名的原生启动器 ToolKit.exe"]
        E1["外置引擎 engines/openssh 与 tools/UnRAR.exe"] -->|"原样拷入 ToolKit/app/ 保留原厂签名"| B4["完整就绪镜像 image_out/ToolKit/"]
        B3 --> B4
    end

    subgraph S3["阶段三：WiX 视觉定制与中文协议编译 (candle + light)"]
        W1["定制模板 main.wxs + banner.bmp + dialog.bmp"] -->|"--resource-dir 覆盖默认向导 UI"| C1["jpackage --type msi"]
        L1["纯 ASCII Unicode 转义协议 license_zh.rtf"] -->|"--license-file 零乱码挂载"| C1
        B4 -->|"--app-image 封装并打入 Data.cab"| C1
        C1 -->|"WiX 3.14 编译链接 (-cultures:zh-cn)"| D1["未签名安装包 ToolKit-1.9.9.msi"]
    end

    subgraph S4["阶段四：安装包终签与系统级交付"]
        D1 -->|"SignTool + tukuai.pfx 二次签名"| D2["正式发布包 ToolKit-1.9.9.msi"]
        D2 -->|"Windows Installer 事务安装"| U1["自选盘符落盘 + 快捷方式 + 控制面板注册"]
        D2 -.->|"识别固定 UpgradeCode"| U2["自动卸载旧版 1.9.8 并保留用户数据"]
    end
```

### 分阶段流程与核心技术栈

| 阶段 | 数据流向（从哪到哪） | 采用的核心专业技术 | 具体完成的工作 |
| :--- | :--- | :--- | :--- |
| **1. 独立镜像构建** | `ToolKit.jar` + JDK 21 → `image_out/ToolKit/` | `jpackage` (`app-image`)、`jlink` JPMS 模块裁剪、`ToolKit.cfg` 启动配置 | 生成原生 C++ 启动器 `ToolKit.exe`，将裁剪后的 OpenJDK `21.0.12.1` 写入 `runtime/`，并将主 JAR 与 ZGC/编码参数写入 `app/` |
| **2. 启动器首签与引擎注入** | `ToolKit.exe` + `tukuai.pfx` + 外置工具 → `ToolKit/app/` | Windows 文件属性解锁、Authenticode `SHA-256`、RFC 3161 时间戳 | 解除 `ToolKit.exe` 只读锁并完成首次数字签名；随后将微软签名的 `ssh.exe` 与官方签名的 `UnRAR.exe` 注入 `app/` 目录 |
| **3. WiX 界面定制与中文协议封装** | `image_out/ToolKit/` + `wix_resources/` + `license_zh.rtf` → `ToolKit-1.9.9.msi` | WiX Toolset v3.14（`candle.exe` / `light.exe`）、`WixUIExtension`、RTF `\uNNNN?` 转义 | 注入 `493×312` 欢迎页底图、`493×58` 内页横幅与纯中文 MIT 许可协议，压缩生成内嵌 `Data.cab` 的标准 x64 MSI 数据库 |
| **4. 安装包终签与覆盖升级** | 未签名 `.msi` → 已签名 `ToolKit-1.9.9.msi` → 用户系统盘与注册表 | MSI 数字签名、`UpgradeCode` 确定性映射、`ARP*` 卸载表注册 | 为 `.msi` 加盖发行商印章；安装时自动识别旧版 `UpgradeCode` 完成无缝升级，并在控制面板写入“发布者：土块”与卸载入口 |

### 构建工作区与产物目录演进全景

为了避免所有文件混在桌面一团乱麻，强烈建议建立如下结构清晰的构建目录（切记**不要把 `.ico` 图标、`.pfx` 证书或外置 `.exe` 塞进源码 `resources` 或 `--input` 目录**）：

```text
pkg_workspace/                          # 独立打包工作区（与 Java 源码工程解耦）
├── input/                              # [--input 输入源] 保持绝对纯净，仅放主 JAR！
│   └── ToolKit.jar                     # 由 target/ToolKit-1.9.9.jar 重命名而来
├── assets/                             # [外部构建物料] 放在 input 之外，杜绝被重复拷入 app/
│   ├── logo_app.ico                    # 包含 16/24/32/48/64/128/256px 图层的标准图标
│   ├── tukuai.pfx                      # PKCS#12 个人代码签名私钥证书
│   └── license_zh.rtf                  # 经 Unicode 转义处理的简体中文许可协议
├── native_payload/                     # [阶段二待注入引擎] 严禁塞入 JAR 内部自解压释放
│   ├── engines/openssh/ssh.exe         # OpenSSH 客户端套件（保留 Microsoft 官方原厂签名）
│   └── tools/UnRAR.exe                 # 归档命令行工具（保留 win.rar GmbH 官方原厂签名）
├── wix_resources/                      # [--resource-dir 定制源] 覆盖 jpackage 默认 WiX 模板
│   ├── main.wxs                        # 自定义 WiX 主工程文件（挂载下方两张 BMP）
│   ├── dialog.bmp                      # 493×312 px (24-bit BMP) 欢迎页与完成页底图
│   └── banner.bmp                      # 493×58 px  (24-bit BMP) 许可页与路径选择页顶栏横幅
└── image_out/ToolKit/                  # [阶段一生成产物] 免安装独立运行镜像 (App-Image)
    ├── ToolKit.exe                     # 原生启动器（在此处完成首次签名）
    ├── app/                            # 业务主目录（ToolKit.jar、ToolKit.cfg 及注入的 engines/、tools/）
    └── runtime/                        # 裁剪后的专属 OpenJDK 21 运行时（无多余开发命令）
```

![ToolKit 1.9.9 从构建输入区到 MSI 落地目录的三态演进全景](../../media/wix-jpackage-directory-anatomy.png)

---

## 三、工具链准备与官方权威资源清单

正所谓“工欲善其事，必先利其器”。整套流水线全部采用微软与 OpenJDK 官方正统工具，不依赖任何来路不明的第三方修改版打包器。以下是所有必需工具的官方获取渠道与版本说明：

### 1. 核心构建工具官方链接表

| 工具名称 | 推荐版本 | 核心职责 | 官方下载与文档直达 |
| :--- | :--- | :--- | :--- |
| **WiX Toolset** | **v3.14.1 RTM**（最稳黄金版） | 将 XML 安装描述文件（`.wxs`）编译链接为 Windows 原生 `.msi` 安装包 | [WiX v3.14.1 GitHub 官方发布页](https://github.com/wixtoolset/wix3/releases/tag/wix3141rtm) · [WiX 官网](https://wixtoolset.org/) |
| **OpenJDK (`jpackage`)** | **JDK 21 LTS**（本文实测 `21.0.12`） | 提供 `jpackage` 镜像封装器与 `jlink` 模块化运行时裁剪器 | [Microsoft Build of OpenJDK](https://learn.microsoft.com/zh-cn/java/openjdk/download) · [Eclipse Temurin 21](https://adoptium.net/zh-CN/temurin/releases/?version=21) |
| **`jpackage` 官方手册** | Java SE 21 规范 | 查阅全部 CLI 参数、平台特性与 `--resource-dir` 覆盖机制 | [Oracle JDK 21 jpackage 官方文档](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jpackage.html) |
| **Windows 10/11 SDK** | `10.0.22621.0` / `10.0.26100.0` | 提供微软官方数字签名工具 `signtool.exe` 与 MSI 表检查器 `Orca.exe` | [微软 Windows SDK 官方下载页](https://developer.microsoft.com/zh-cn/windows/downloads/windows-sdk/) |
| **个人代码签名证书** | PKCS#12 (`.pfx`) | 为 `ToolKit.exe` 与 `.msi` 加盖发布者印章与防篡改哈希 | 制作步骤详见站内姊妹篇：[《Windows软件自签名实战》](./Windows%E8%BD%AF%E4%BB%B6%E8%87%AA%E7%AD%BE%E5%90%8D%E5%AE%9E%E6%88%98.md) |
| **截图与图像处理** | ShareX / ImageMagick | 精准裁切固定像素图并无损转换为标准 `24-bit BMP` 与多尺寸 `.ico` | [ShareX 官网](https://getsharex.com/) · [ImageMagick 官网](https://imagemagick.org/) |

> **为什么推荐 WiX 3.14 而不是更新的 WiX v4 / v5？**  
> 在 **JDK 14 ~ JDK 21 LTS** 中，`jpackage` 底层内置生成的默认模板语法（`http://schemas.microsoft.com/wix/2006/wi` 命名空间，调用 `candle.exe` 与 `light.exe`）是专门针对 **WiX v3** 设计的（直到 JDK 24+ 才逐步引入对 WiX v4/v5 单一 `wix.exe` CLI 的兼容）。在 JDK 21 环境下，**WiX 3.14.1** 是官方最后且最成熟的 v3 长期维护版，兼容性最好、零语法踩坑。  
> *小贴士*：安装 `wix314.exe` 若提示缺少 `.NET Framework 3.5`，只需在 Windows「启用或关闭 Windows 功能」中勾选第一项 `.NET Framework 3.5 (包括 .NET 2.0 和 3.0)` 即可自动联网补齐；或者直接下载同页面的免安装压缩包 `wix314-binaries.zip` 解压即用。

### 2. 配置环境变量与终端自检

安装完成 WiX 3.14 后，将其可执行目录加入系统 `Path`：
1. 在 Windows 搜索栏输入 **“编辑系统环境变量”** → 点击右下角 **“环境变量”**；
2. 双击“系统变量”列表中的 `Path` → 点击 **“新建”**，填入默认路径：
   ```text
   C:\Program Files (x86)\WiX Toolset v3.14\bin
   ```
3. 一路点击确定保存，**重新打开一个新的 PowerShell 终端**，执行以下命令验证三大核心工具是否全部就绪：

```powershell
# 1. 验证 JDK 21 与 jpackage 版本
jpackage --version

# 2. 验证 WiX 编译与链接器（输出版本号 3.14.1.8722 即成功）
candle.exe -? | Select-Object -First 2
light.exe -?  | Select-Object -First 2

# 3. 自动检索本机已安装的最新版 x64 signtool.exe 路径
Get-ChildItem "C:\Program Files (x86)\Windows Kits\10\bin\*\x64\signtool.exe" |
  Sort-Object FullName -Descending | Select-Object -First 1 -ExpandProperty FullName
```

### 3. 常用免费公开 RFC 3161 时间戳服务器备选库

数字签名时附加 `/tr` 时间戳至关重要——它由权威第三方机构证明“该文件确实是在证书有效期内签署的”，即便多年后证书本身到期，历史安装包上的数字签名在 Windows 系统中依然长期有效。国内网络偶发波动时可轮换使用以下公开服务：

- **DigiCert（主力推荐，全球响应最稳）**：`http://timestamp.digicert.com`
- **Sectigo（原 Comodo，高可用备选）**：`http://timestamp.sectigo.com`
- **GlobalSign**：`http://timestamp.globalsign.com/tsa/r6advanced1`
- **Certum（欧洲老牌 CA）**：`http://time.certum.pl`

---

## 四、四步科班实战：构建并双签 ToolKit 1.9.9 安装包

下面以 **ToolKit 1.9.9**（包含 Swing 图形界面、Apache POI/PDFBox 文档处理、HTTPS 大模型接口调用、局域网文件服务、实时动态编译器以及 `ssh.exe` / `UnRAR.exe` 外置引擎）为例，完整拆解每一步命令与核心细节。

### 第一步：生成免安装独立运行镜像（App-Image）与模块裁剪

先把 Maven Shade 打包出来的 `ToolKit-1.9.9.jar` 复制到纯净的 `input` 目录并重命名为 `ToolKit.jar`（**注意：`logo_app.ico` 放在 `assets` 目录，不要放进 `input` 目录**，否则 `jpackage` 会把整个 `input` 原样塞进 `app/`，导致安装目录里平白无故多出一份冗余图标）。

在 PowerShell 中执行阶段一构建命令：

```powershell
jpackage `
  --type app-image `
  --name ToolKit `
  --app-version 1.9.9 `
  --vendor "土块" `
  --input "D:\pkg_workspace\input" `
  --main-jar ToolKit.jar `
  --main-class shaoxia.MainLauncher `
  --dest "D:\pkg_workspace\image_out" `
  --icon "D:\pkg_workspace\assets\logo_app.ico" `
  --add-modules "java.se,jdk.compiler,jdk.httpserver,jdk.crypto.ec,jdk.crypto.cryptoki,jdk.charsets,jdk.localedata,jdk.unsupported,jdk.zipfs,jdk.accessibility" `
  --java-options "--add-modules=jdk.compiler" `
  --java-options "-XX:+UseZGC" `
  --java-options "-XX:+ZGenerational" `
  --java-options "-Xms256m" `
  --java-options "-Xmx2048m" `
  --java-options "-Dsun.awt.disablegrab=true" `
  --java-options "-Djava.awt.im.style=on-the-spot" `
  --java-options "-Dfile.encoding=UTF-8"
```

#### 核心参数与隐式 JPMS 模块全解

| 参数 / 模块 | 作用与底层机制解析 | 漏配或配错的真实后果 |
| :--- | :--- | :--- |
| **`--type app-image`** | 先生成包含 `.exe` 启动器、`app/` 与 `runtime/` 的免安装文件夹，**暂不直接打 MSI** | 若一步直接生成 MSI，你将无法对内部包裹的 `ToolKit.exe` 签名，也无法优雅注入外置引擎 |
| **`--name ToolKit`** | 决定最终生成的 `ToolKit.exe` 文件名、默认安装目录名（`Program Files\ToolKit`）与快捷方式名称 | 一旦确定尽量保持各版本一致，它与 `--vendor` 共同参与计算默认 `UpgradeCode` |
| **`--vendor "土块"`** | 写入可执行文件元数据与系统卸载注册表的“发布者（Manufacturer）”字段 | 漏写时，Windows 控制面板「发布者」一栏会显示难看的 `Unknown`（未知发布者） |
| **`java.se`** | 聚合引入全部 Java SE 标准模块（`java.desktop`、`java.prefs`、`java.xml`、`java.sql`、`java.net.http` 等） | 省去手写十几个基础模块，杜绝 Apache POI / XMLBeans 反射调用时报 `NoClassDefFoundError` |
| **`jdk.compiler`** | 额外打入 JDK 21 原生内存编译器（`javax.tools.ToolProvider`），并配合 `--java-options "--add-modules=jdk.compiler"` 暴露 | 漏加会导致精简 JRE 中 `ToolProvider.getSystemJavaCompiler()` 返回 `null`，软件内的动态编程插件无法编译 |
| **`jdk.httpserver`** | 打入 JDK 内置轻量 HTTP 服务器模块（`com.sun.net.httpserver.HttpServer`） | 局域网文件快传功能在点击开启瞬间直接崩溃 |
| **`jdk.crypto.ec` / `cryptoki`** | 椭圆曲线密码学（ECC）与底层加密服务提供者（SPI 动态加载，静态扫描极易漏掉） | 调用 DeepSeek / OpenAI / Gemini 等现代 HTTPS 接口时全部报 `SSLHandshakeException` |
| **`jdk.charsets` / `localedata`** | 扩展中文字符集（`GBK`、`GB18030`）与多语言区域格式数据 | 解压传统中文压缩包或读取 GBK 编码文本时报 `UnsupportedCharsetException` |
| **`-XX:+UseZGC -XX:+ZGenerational`** | 启用 Java 21 分代 ZGC 垃圾回收器，将 GC 停顿压至亚毫秒级 | 大文档解析或高频 UI 动画时避免传统 GC 卡顿掉帧 |

---

### 第二步：破解 `Access is denied` 签名暗坑与注入 `app/` 外置引擎

阶段一跑完后，`image_out\ToolKit\` 目录已经生成。**在打成 `.msi` 之前，必须先完成两件大事：给 `ToolKit.exe` 签名，以及把外置工具塞进 `app/` 目录。**

#### 1. 为什么直接对 `ToolKit.exe` 签名会报 `SignTool Error: Access is denied`？

实操过 `jpackage` 的朋友几乎都遇到过这个诡异报错：明明软件根本没在运行，直接拿 `signtool.exe` 去签 `image_out\ToolKit\ToolKit.exe`，却死活报错 `Access is denied`（拒绝访问）！

背后其实叠加了**两个底层原因**：
1. **最隐蔽的主因（只读属性位）**：`jpackage` 从 JDK 内部模板提取生成原生启动器 `ToolKit.exe` 时，默认会给该文件打上 **`ReadOnly`（只读，`+R`）** 文件属性（且 PowerShell 的 `Copy-Item` 还会原样继承这个只读属性！），导致 `signtool` 以读写模式打开 PE 文件头写入证书表时直接被文件系统拒绝。
2. **次要诱因（安全扫描句柄锁）**：新生成的无签名 `.exe` 落地瞬间，Windows Defender 或系统文件索引服务会短暂持有一把读取锁。

**最优雅的根治脚本**：先用一行 PowerShell 剥离 `IsReadOnly` 属性（若担心杀软句柄占用，可先复制到临时文件去只读签名后再覆盖拷回），百发百中：

```powershell
$exePath  = "D:\pkg_workspace\image_out\ToolKit\ToolKit.exe"
$signtool = "C:\Program Files (x86)\Windows Kits\10\bin\10.0.26100.0\x64\signtool.exe"

# 1. 核心揭秘：解除 jpackage 默认附加的 ReadOnly 只读文件属性！
(Get-Item $exePath).IsReadOnly = $false

# （可选兜底：若遇到杀软实时扫描短暂锁句柄，可通过 cmd copy 生成无锁副本签名后再覆盖）
# cmd /c copy /y "$exePath" "$exePath.tmp" >nul

# 2. 加盖 SHA-256 数字签名与 DigiCert 权威时间戳
& $signtool sign `
  /f "D:\pkg_workspace\assets\tukuai.pfx" `
  /p "<你的PFX证书密码>" `
  /tr "http://timestamp.digicert.com" `
  /td sha256 `
  /fd sha256 `
  $exePath
```

#### 2. 注入外置二进制引擎与路径偏移适配

**安全铁律**：对于 Java 桌面程序，如果业务依赖 `ssh.exe`、`UnRAR.exe`、`ffmpeg.exe` 等第三方原生程序，**千万不要把 `.exe` 塞进源码 `src/main/resources` 里在运行时释放到临时目录执行**——那正是典型的木马行为特征！正确做法是在阶段二直接将它们平铺拷入 `ToolKit\app\` 目录：

```powershell
# 将外置原生组件原封不动拷入 app-image 的 app 子目录
Copy-Item "D:\pkg_workspace\native_payload\engines" "D:\pkg_workspace\image_out\ToolKit\app\engines" -Recurse -Force
Copy-Item "D:\pkg_workspace\native_payload\tools"   "D:\pkg_workspace\image_out\ToolKit\app\tools"   -Recurse -Force
```

> **切勿重签第三方官方组件！**  
> 像微软官方分发的 `ssh.exe`（自带 `Microsoft Corporation` 商业签名）和 `UnRAR.exe`（自带 `win.rar GmbH` 商业签名），本身已经拥有受全球 Windows 信任的顶级商业证书。**千万不要用自己的个人自签名证书去覆盖它们**，保留原厂签名反而能让防火墙与杀毒软件直接放行！

同时要注意**运行期路径偏移**：在 IDE 开发调试时，外置工具往往放在工程根目录下的 `engines/openssh/ssh.exe`；而经 `jpackage` 封装后，主工作目录（`ToolKit.exe` 所在目录）与资源目录之间多了一层 **`app/`**（即变成了 `ToolKit\app\engines\openssh\ssh.exe`）。

在 Java 代码中，最稳健的做法是利用 `jpackage` 启动器自动注入的系统属性 **`jpackage.app-path`** 配合多路径回退探测，一套代码同时兼容 IDE 调试、独立镜像与 MSI 安装态：

```java
public static File resolveBundledTool(String relativeUnderApp) {
    // 1. 优先读取 jpackage 原生启动器自动注入的可执行文件绝对路径（最可靠，不受工作目录切换影响）
    String appExe = System.getProperty("jpackage.app-path");
    if (appExe != null && !appExe.isBlank()) {
        File installDir = new File(appExe).getParentFile();
        if (installDir != null) {
            File packaged = new File(new File(installDir, "app"), relativeUnderApp);
            if (packaged.isFile()) return packaged;
        }
    }

    // 2. 兼容当前工作目录（app/ 子目录优先，其次开发态根目录）
    String userDir = System.getProperty("user.dir");
    File[] candidates = {
        new File(userDir, "app" + File.separator + relativeUnderApp),
        new File(userDir, relativeUnderApp)
    };
    for (File f : candidates) {
        if (f.isFile()) return f;
    }
    return null;
}
// 调用示例：File sshExe = resolveBundledTool("engines/openssh/ssh.exe");
```

---

### 第三步：深度定制 WiX 安装向导视觉、全变量解析与中文许可协议

如果直接执行默认打包，生成的 MSI 安装界面是二十年前经典的灰白复古风，且缺少中文许可协议。借助 `jpackage` 的 `--resource-dir` 机制，我们可以把自己的 `main.wxs`、品牌插画和中文协议无缝注入进去。

#### 1. `dialog.bmp` 与 `banner.bmp` 像素级安全区规范

WiX 内置的 `WixUI_InstallDir` 向导界面严格约定了两张 **`24-bit BMP`** 位图的尺寸与文字叠加区域。画图时如果不留白，WiX 自动渲染的纯黑引导文字就会糊在深色背景上完全看不清：

![WiX Toolset 安装向导自定义视觉规范解剖图](../../media/wix-ui-dialog-banner-spec.png)

- **`dialog.bmp`（欢迎页与安装完成页底图）**：标准尺寸 **`493 × 312 px`**。其中**左侧 `164 × 312 px`** 是你的自由创作插画区（可放深色蓝白渐变、软件 Logo 或吉祥物）；**右侧 `329 × 312 px` 必须保持纯白（`#FFFFFF`）或极浅底色**，留给向导绘制“欢迎使用 ToolKit 安装向导”等黑色文字。
- **`banner.bmp`（许可协议与目录选择等内页顶栏）**：标准尺寸 **`493 × 58 px`**。**左侧约 `415 × 58 px` 保持纯白浅底**供系统写黑色页面标题，**右上角约 `78 × 58 px`** 可放置精致的品牌角标。

> **实用制图小技巧**：很多新版设计软件（如部分 Photoshop 导出面板）默认隐藏了古老的 `.bmp` 格式。你只需用 ShareX 或设计工具按精确像素尺寸导出 `.png`，再用系统自带的 **画图（`mspaint`）** 打开并“另存为 → 24 位位图 (`*.bmp`)”，或者直接用一行 PowerShell 无损批量转换：
> ```powershell
> Add-Type -AssemblyName System.Drawing
> $img = [System.Drawing.Image]::FromFile("D:\design\dialog.png")
> $bmp = New-Object System.Drawing.Bitmap($img.Width, $img.Height, [System.Drawing.Imaging.PixelFormat]::Format24bppRgb)
> $g = [System.Drawing.Graphics]::FromImage($bmp); $g.DrawImage($img, 0, 0, $img.Width, $img.Height); $g.Dispose()
> $bmp.Save("D:\pkg_workspace\wix_resources\dialog.bmp", [System.Drawing.Imaging.ImageFormat]::Bmp)
> $img.Dispose(); $bmp.Dispose()
> ```

#### 2. 定制 `wix_resources/main.wxs` 完整模板与全变量深度字典

在 `wix_resources` 目录下新建 `main.wxs`（注意 UTF-8 无 BOM 保存），完整代码如下：

```xml
<?xml version="1.0" encoding="utf-8"?>
<Wix xmlns="http://schemas.microsoft.com/wix/2006/wi"
     xmlns:util="http://schemas.microsoft.com/wix/UtilExtension">

  <?ifdef JpIsSystemWide ?>
    <?define JpInstallScope="perMachine"?>
  <?else?>
    <?define JpInstallScope="perUser"?>
  <?endif?>

  <?define JpProductLanguage=1033 ?>
  <?define JpInstallerVersion=200 ?>
  <?define JpCompressedMsi=yes ?>

  <!-- 引入 jpackage 自动生成的本地化覆盖配置 -->
  <?include $(var.JpConfigDir)/overrides.wxi ?>

  <?ifdef JpAllowUpgrades ?>
    <?define JpUpgradeVersionOnlyDetectUpgrade="no"?>
  <?else?>
    <?define JpUpgradeVersionOnlyDetectUpgrade="yes"?>
  <?endif?>
  <?ifdef JpAllowDowngrades ?>
    <?define JpUpgradeVersionOnlyDetectDowngrade="no"?>
  <?else?>
    <?define JpUpgradeVersionOnlyDetectDowngrade="yes"?>
  <?endif?>

  <Product
    Id="$(var.JpProductCode)"
    Name="$(var.JpAppName)"
    Language="$(var.JpProductLanguage)"
    Version="$(var.JpAppVersion)"
    Manufacturer="$(var.JpAppVendor)"
    UpgradeCode="$(var.JpProductUpgradeCode)">

    <Package
      Description="$(var.JpAppDescription)"
      Manufacturer="$(var.JpAppVendor)"
      InstallerVersion="$(var.JpInstallerVersion)"
      Compressed="$(var.JpCompressedMsi)"
      InstallScope="$(var.JpInstallScope)"
      Platform="x64" />

    <Media Id="1" Cabinet="Data.cab" EmbedCab="yes" />

    <!-- 核心视觉注入：覆盖 WiX 默认顶栏横幅 (493x58) 与欢迎页底图 (493x312) -->
    <WixVariable Id="WixUIBannerBmp" Value="D:\pkg_workspace\wix_resources\banner.bmp" />
    <WixVariable Id="WixUIDialogBmp" Value="D:\pkg_workspace\wix_resources\dialog.bmp" />

    <Upgrade Id="$(var.JpProductUpgradeCode)">
      <UpgradeVersion
        OnlyDetect="$(var.JpUpgradeVersionOnlyDetectUpgrade)"
        Property="JP_UPGRADABLE_FOUND"
        Maximum="$(var.JpAppVersion)"
        MigrateFeatures="yes"
        IncludeMaximum="$(var.JpUpgradeVersionOnlyDetectUpgrade)" />
      <UpgradeVersion
        OnlyDetect="$(var.JpUpgradeVersionOnlyDetectDowngrade)"
        Property="JP_DOWNGRADABLE_FOUND"
        Minimum="$(var.JpAppVersion)"
        MigrateFeatures="yes"
        IncludeMinimum="$(var.JpUpgradeVersionOnlyDetectDowngrade)" />
    </Upgrade>

    <?ifndef JpAllowUpgrades ?>
    <CustomAction Id="JpDisallowUpgrade" Error="!(loc.DisallowUpgradeErrorMessage)" />
    <?endif?>
    <?ifndef JpAllowDowngrades ?>
    <CustomAction Id="JpDisallowDowngrade" Error="!(loc.DowngradeErrorMessage)" />
    <?endif?>

    <Binary Id="JpCaDll" SourceFile="wixhelper.dll"/>
    <CustomAction Id="JpFindRelatedProducts" BinaryKey="JpCaDll" DllEntry="FindRelatedProductsEx" />

    <Directory Id="TARGETDIR" Name="SourceDir"/>

    <Feature Id="DefaultFeature" Title="!(loc.MainFeatureTitle)" Level="1">
      <ComponentGroupRef Id="Shortcuts"/>
      <ComponentGroupRef Id="Files"/>
      <ComponentGroupRef Id="FileAssociations"/>
    </Feature>

    <!-- Windows 控制面板 [程序和功能 / 已安装的应用] 元数据注册 -->
    <CustomAction Id="JpSetARPINSTALLLOCATION" Property="ARPINSTALLLOCATION" Value="[INSTALLDIR]" />
    <CustomAction Id="JpSetARPCOMMENTS" Property="ARPCOMMENTS" Value="$(var.JpAppDescription)" />
    <CustomAction Id="JpSetARPCONTACT" Property="ARPCONTACT" Value="$(var.JpAppVendor)" />
    <CustomAction Id="JpSetARPSIZE" Property="ARPSIZE" Value="$(var.JpAppSizeKb)" />

    <?ifdef JpHelpURL ?>
      <CustomAction Id="JpSetARPHELPLINK" Property="ARPHELPLINK" Value="$(var.JpHelpURL)" />
    <?endif?>
    <?ifdef JpAboutURL ?>
      <CustomAction Id="JpSetARPURLINFOABOUT" Property="ARPURLINFOABOUT" Value="$(var.JpAboutURL)" />
    <?endif?>
    <?ifdef JpUpdateURL ?>
      <CustomAction Id="JpSetARPURLUPDATEINFO" Property="ARPURLUPDATEINFO" Value="$(var.JpUpdateURL)" />
    <?endif?>

    <?ifdef JpIcon ?>
      <Property Id="ARPPRODUCTICON" Value="JpARPPRODUCTICON"/>
      <Icon Id="JpARPPRODUCTICON" SourceFile="$(var.JpIcon)"/>
    <?endif?>

    <UIRef Id="JpUI"/>

    <InstallExecuteSequence>
      <Custom Action="JpSetARPINSTALLLOCATION" After="CostFinalize">Not Installed</Custom>
      <Custom Action="JpSetARPCOMMENTS" After="CostFinalize">Not Installed</Custom>
      <Custom Action="JpSetARPCONTACT" After="CostFinalize">Not Installed</Custom>
      <Custom Action="JpSetARPSIZE" After="CostFinalize">Not Installed</Custom>
      <?ifdef JpHelpURL ?>
        <Custom Action="JpSetARPHELPLINK" After="CostFinalize">Not Installed</Custom>
      <?endif?>
      <?ifdef JpAboutURL ?>
        <Custom Action="JpSetARPURLINFOABOUT" After="CostFinalize">Not Installed</Custom>
      <?endif?>
      <?ifdef JpUpdateURL ?>
        <Custom Action="JpSetARPURLUPDATEINFO" After="CostFinalize">Not Installed</Custom>
      <?endif?>

      <?ifndef JpAllowUpgrades ?>
        <Custom Action="JpDisallowUpgrade" After="JpFindRelatedProducts">JP_UPGRADABLE_FOUND</Custom>
      <?endif?>
      <?ifndef JpAllowDowngrades ?>
        <Custom Action="JpDisallowDowngrade" After="JpFindRelatedProducts">JP_DOWNGRADABLE_FOUND</Custom>
      <?endif?>
      <RemoveExistingProducts Before="CostInitialize"/>
      <Custom Action="JpFindRelatedProducts" After="FindRelatedProducts"/>
    </InstallExecuteSequence>

    <InstallUISequence>
      <Custom Action="JpFindRelatedProducts" After="FindRelatedProducts"/>
    </InstallUISequence>

  </Product>
</Wix>
```

第一次看这份 XML，往往会被满屏的 `$(var.Jp...)` 和 `ARP...` 绕晕。其实它们全都是 **`jpackage` 在调用 `candle.exe` 编译时通过 `-d变量名=值` 自动注入的预处理器变量**。把下面这张字典表看懂，整份 `main.wxs` 就彻底透明了：

| 变量 / 属性名 | 来源（对应的 `jpackage` 参数） | 在 `ToolKit 1.9.9` 中的实测值与核心作用 |
| :--- | :--- | :--- |
| **`$(var.JpAppName)`** | `--name ToolKit` | 软件显示名称 `ToolKit` |
| **`$(var.JpAppVersion)`** | `--app-version 1.9.9` | 安装包版本号 `1.9.9`（注意 Windows MSI 要求主格式为 `主.次.修订` 数字，范围 `0~255.0~255.0~65535`） |
| **`$(var.JpAppVendor)`** | `--vendor "土块"` | 发布者名称 `土块`，写入 MSI `Manufacturer` 表与控制面板发布者栏 |
| **`$(var.JpAppDescription)`** | `--description "..."` | 软件描述信息，写入文件摘要与注册表备注 |
| **`$(var.JpProductCode)`** | `jpackage` 按本次构建自动计算的 UUID | **单次版本唯一身份 ID**（如 `32a2b70a-...`），每次发新版都会改变，供 Windows 区分不同版本包 |
| **`$(var.JpProductUpgradeCode)`** | 由厂商 + 软件名哈希派生（或 `--win-upgrade-uuid` 指定） | **跨版本恒定血统 ID**（如 `729c7928-...`）！只要它不变，安装 `1.9.9` 时就会触发 `<RemoveExistingProducts>` 自动卸载旧版 `1.9.8` 并原位升级 |
| **`JpIsSystemWide` / `JpInstallScope`** | 默认开启（传 `--win-per-user-install` 则关闭） | 控制 `perMachine`（机器级安装到 `Program Files`，需管理员授权）还是 `perUser`（当前用户级安装到 `AppData\Local`，免 UAC） |
| **`$(var.JpAppSizeKb)`** | `jpackage` 自动统计 `app-image` 总字节数 | 写入 `ARPSIZE`（如 `379808` KB ≈ 371 MB），让 Windows「已安装的应用」准确显示占用空间 |
| **`ARPPRODUCTICON` / `ARP*`** | Windows Installer 标准注册表属性（Add/Remove Programs） | 控制卸载面板里的应用图标（`$(var.JpIcon)`）、安装位置（`[INSTALLDIR]`）与联系人信息 |
| **`EmbedCab="yes"`** | `<Media Cabinet="Data.cab" .../>` | 将压缩后的 `Data.cab` 直接内嵌进单个 `.msi` 文件内部，避免散落外部 `.cab` 文件 |

```mermaid
flowchart LR
    V1["电脑已安装旧版 ToolKit 1.9.8 (UpgradeCode = 729c7928)"] -->|"用户双击 ToolKit-1.9.9.msi"| FIND["FindRelatedProducts 扫描相同 UpgradeCode"]
    FIND -->|"命中 JP_UPGRADABLE_FOUND"| REM["RemoveExistingProducts 自动静默卸载 1.9.8 程序目录"]
    REM -->|"写入新 ProductCode (1.9.9)"| NEW["原路径平滑升级至 ToolKit 1.9.9"]
    KEEP["用户目录 ~/.toolkit/ 配置与自定义插件"] -.->|"与安装目录解耦，毫发无损"| NEW
```

#### 3. 彻底解决中文许可协议乱码（一键生成 RTF `\uNNNN?` 脚本）

在给安装包加中文许可协议（`--license-file`）时，90% 的开发者都会踩中一个巨坑：**直接把 UTF-8 编码的 `LICENSE.txt` 传给 `jpackage`，结果安装界面弹出来一看，满屏全是天书乱码！**

**根本原因**：WiX `LicenseAgreementDlg` 底层使用的是传统 Win32 `RichEdit` 富文本控件，它只认 **RTF（Rich Text Format）** 格式；如果你传 `.txt`，工具会按单字节编码简单包裹，UTF-8 多字节汉字瞬间全部损坏。

最稳妥的工业级解法，是将中文协议保存为 **RTF 1.5 标准 Unicode 转义格式**——文件头声明简体中文代码页 `\ansicpg936` 与 `Microsoft YaHei` 字体，并将每一个汉字转为纯 7-bit ASCII 的 **`\u<有符号16位整数>?`** 转义序列（例如“软”字 Unicode 为 `36719`，有符号 16 位表示为 `36719 - 65536 = -28817`，写作 `\u-28817?`）。这样无论用户电脑是什么系统语言或区域编码，都 **100% 清晰渲染简体中文，绝不可能乱码**！

下面附上可直接运行的一键转换 PowerShell 脚本（注意变量花括号 `\u${signed}?` 不能省，防止 PowerShell 把 `?` 误认为变量名一部分）：

```powershell
$licenseText = @"
ToolKit v1.9.9 软件最终用户许可协议（中文版）

版权所有 (c) 2026 土块 (TuKuai)

本软件基于 MIT 开源许可协议发布。在安装或使用 ToolKit 之前，请仔细阅读以下条款：

一、授权范围
特此免费授予任何获得本软件副本及相关文档文件的人员不受限制地处置本软件的权限，包括但不限于使用、复制、修改、合并、发布、分发本软件副本的权利，惟须在所有副本中保留上述版权声明及本许可声明。

二、隐私与本地运行说明
本软件核心文档工具均在您的本地计算机上离线运行，个人配置默认保存在本机用户目录 .toolkit 文件夹下，不会未经授权上传您的私密文档。

三、免责声明
本软件按“原样”提供，不附带任何明示或暗示的担保。点击“我接受许可协议中的条款”继续安装，即代表您同意上述全部内容。
"@

$sb = New-Object System.Text.StringBuilder
[void]$sb.Append("{\rtf1\ansi\ansicpg936\deff0{\fonttbl{\f0\fnil\fcharset134 Microsoft YaHei;}}\viewkind4\uc1\pard\lang2052\f0\fs20 ")
$lines = $licenseText -split "`r?`n"
for ($i = 0; $i -lt $lines.Length; $i++) {
    if ($i -eq 0) { [void]$sb.Append("\b\fs24 ") }
    foreach ($ch in $lines[$i].ToCharArray()) {
        $code = [int]$ch
        if ($ch -eq '\' -or $ch -eq '{' -or $ch -eq '}') {
            [void]$sb.Append('\' + $ch)
        } elseif ($code -ge 32 -and $code -le 126) {
            [void]$sb.Append($ch)
        } else {
            $signed = if ($code -gt 32767) { $code - 65536 } else { $code }
            [void]$sb.Append("\u${signed}?")
        }
    }
    if ($i -eq 0) { [void]$sb.Append("\b0\fs20") }
    [void]$sb.Append("\par`r`n")
}
[void]$sb.Append("}")

# 以纯 ASCII 写出，跨任何 Windows 语言环境均 100% 零乱码渲染中文
[IO.File]::WriteAllText("D:\pkg_workspace\assets\license_zh.rtf", $sb.ToString(), [System.Text.Encoding]::ASCII)
```

---

### 第四步：封装标准 `.msi` 安装包并执行二次数字签名

万事俱备！现在将阶段二签好名并塞好外置引擎的 `image_out\ToolKit` 镜像、阶段三定制的 `wix_resources` 与 `license_zh.rtf` 组合起来，交由 `jpackage` 驱动 WiX 3.14 生成中文安装向导：

```powershell
jpackage `
  --type msi `
  --app-image "D:\pkg_workspace\image_out\ToolKit" `
  --name ToolKit `
  --app-version 1.9.9 `
  --vendor "土块" `
  --description "ToolKit 1.9.9 全能桌面效率工作台" `
  --dest "C:\Users\w1961\Desktop" `
  --icon "D:\pkg_workspace\assets\logo_app.ico" `
  --license-file "D:\pkg_workspace\assets\license_zh.rtf" `
  --resource-dir "D:\pkg_workspace\wix_resources" `
  --win-dir-chooser `
  --win-shortcut `
  --win-menu `
  --verbose
```

#### `msi` 阶段专有参数速查

- **`--app-image`**：直接复用前一步已经签好 `ToolKit.exe`、注入好 `engines/tools` 的现成镜像目录（注意：此时无需也**不能**再传 `--input` 或 `--main-jar`）。
- **`--license-file`**：自动在安装向导中启用“最终用户许可协议”步骤，用户必须勾选“我接受许可协议中的条款”才能点击下一步。
- **`--resource-dir`**：指示 `jpackage` 优先读取该目录下的 `main.wxs` 替代内置默认模板，并在中文 Windows 环境下自动启用 `MsiInstallerStrings_zh_CN.wxl`（`-cultures:zh-cn`）全中文按钮向导。
- **`--win-dir-chooser`**：在安装向导中弹出目录选择框，允许用户自由把软件安装到 D 盘或其他非系统盘。
- **`--win-shortcut` & `--win-menu`**：安装完成后自动创建高清桌面快捷方式与 Windows 开始菜单程序组。
- **`--verbose`**：打印底层调用 `candle.exe` 与 `light.exe` 的完整命令行参数与耗时日志，排查路径或 XML 语法问题一目了然。

#### 收官一步：为 `.msi` 安装包本身加盖第二道数字签名！

很多人签完里面的 `ToolKit.exe` 就以为结束了，千万别漏掉最后一步——**生成的 `ToolKit-1.9.9.msi` 外壳同样必须签名**！否则用户双击打开 `.msi` 时，Windows UAC 提权弹窗依然会显示刺眼的黄色“未知发布者”警告，而不是你的署名：

```powershell
$msiOut   = "C:\Users\w1961\Desktop\ToolKit-1.9.9.msi"
$signtool = "C:\Program Files (x86)\Windows Kits\10\bin\10.0.26100.0\x64\signtool.exe"

(Get-Item $msiOut).IsReadOnly = $false
& $signtool sign `
  /f "D:\pkg_workspace\assets\tukuai.pfx" `
  /p "<你的PFX证书密码>" `
  /tr "http://timestamp.digicert.com" `
  /td sha256 `
  /fd sha256 `
  $msiOut

# 验证数字签名与时间戳状态
Get-AuthenticodeSignature $msiOut | Format-List Status, SignerCertificate, TimeStamperCertificate
```

至此，双击 `ToolKit-1.9.9.msi` 即可体验丝滑的正规安装流程；日后如需卸载，既可以再次双击原 `.msi` 选择卸载，也可以直接打开 Windows「设置 → 应用 → 已安装的应用」（即便原 `.msi` 安装包早已删掉也完全不影响卸载）。

---

## 五、交互式工坊：WiX + `jpackage` 全流程命令与 `main.wxs` 生成器

每次发新版本手敲十几行参数最怕漏模块或写错路径。你可以在下方交互面板中直接填入你的项目参数、按需勾选业务用到的隐式 JPMS 模块与安装特性——下方会实时生成属于你项目的**四阶段完整脚本与 `main.wxs` 配置文件**，一键复制即可直接投产：

<style>
.tk-wix-lab {
  --wl-bg: rgba(24, 24, 27, 0.78);
  --wl-panel: rgba(39, 39, 42, 0.56);
  --wl-code: #0d0d11;
  --wl-border: rgba(255, 255, 255, 0.1);
  --wl-accent: #10b981;
  --wl-blue: #38bdf8;
  --wl-purple: #a78bfa;
  --wl-text: #f4f4f5;
  --wl-muted: #a1a1aa;
  box-sizing: border-box;
  margin: 22px 0 28px;
  padding: 20px;
  border: 1px solid var(--wl-border);
  border-radius: 16px;
  background: var(--wl-bg);
  color: var(--wl-text);
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif;
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.38);
}
body.theme-light .tk-wix-lab {
  --wl-bg: rgba(255, 250, 253, 0.88);
  --wl-panel: rgba(243, 232, 255, 0.55);
  --wl-code: rgba(255, 255, 255, 0.94);
  --wl-border: rgba(236, 72, 153, 0.24);
  --wl-accent: #ec4899;
  --wl-blue: #0284c7;
  --wl-purple: #7c3aed;
  --wl-text: #2e1065;
  --wl-muted: #6d597a;
  box-shadow: 0 12px 32px rgba(167, 139, 250, 0.16);
}
.tk-wix-lab, .tk-wix-lab *, .tk-wix-lab *::before, .tk-wix-lab *::after { box-sizing: border-box; }
.tk-wl-head {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  padding-bottom: 12px;
  margin-bottom: 14px;
  border-bottom: 1px solid var(--wl-border);
}
.tk-wl-title {
  font-size: 15.5px;
  font-weight: 700;
  color: var(--wl-text);
  display: flex;
  align-items: center;
  gap: 8px;
}
.tk-wl-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: var(--wl-accent);
  box-shadow: 0 0 10px var(--wl-accent);
}
.tk-wl-sub { font-size: 12px; color: var(--wl-muted); }
.tk-wl-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(195px, 1fr));
  gap: 10px;
  margin-bottom: 12px;
}
.tk-wl-field {
  background: var(--wl-panel);
  border: 1px solid var(--wl-border);
  border-radius: 10px;
  padding: 8px 11px;
}
.tk-wl-field label {
  display: block;
  font-size: 11.5px;
  font-weight: 600;
  color: var(--wl-muted);
  margin-bottom: 4px;
}
.tk-wl-field input, .tk-wl-field select {
  width: 100%;
  background: transparent;
  border: none;
  outline: none;
  color: var(--wl-text);
  font-size: 13.5px;
  font-family: 'Inter', Consolas, monospace;
  font-weight: 600;
}
.tk-wl-field select option { background: #18181b; color: #f4f4f5; }
body.theme-light .tk-wl-field select option { background: #ffffff; color: #2e1065; }
.tk-wl-sec-label {
  font-size: 12px;
  font-weight: 700;
  color: var(--wl-blue);
  margin: 10px 0 7px;
}
.tk-wl-checks {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 14px;
}
.tk-wl-chk {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 11px;
  border-radius: 999px;
  border: 1px solid var(--wl-border);
  background: var(--wl-panel);
  font-size: 12.5px;
  cursor: pointer;
  user-select: none;
  transition: all 0.2s ease;
}
.tk-wl-chk:hover { border-color: var(--wl-accent); }
.tk-wl-chk input { accent-color: var(--wl-accent); cursor: pointer; margin: 0; }
.tk-wl-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 10px;
}
.tk-wl-tab {
  padding: 7px 13px;
  border-radius: 9px;
  border: 1px solid var(--wl-border);
  background: var(--wl-panel);
  color: var(--wl-muted);
  font-size: 12.5px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}
.tk-wl-tab:hover { color: var(--wl-text); }
.tk-wl-tab.is-active {
  border-color: var(--wl-accent);
  color: var(--wl-accent);
  background: rgba(16, 185, 129, 0.12);
}
body.theme-light .tk-wl-tab.is-active {
  background: rgba(236, 72, 153, 0.12);
}
.tk-wl-outbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  padding: 8px 12px;
  background: var(--wl-panel);
  border: 1px solid var(--wl-border);
  border-bottom: none;
  border-radius: 10px 10px 0 0;
  font-size: 12px;
  color: var(--wl-muted);
}
.tk-wl-copy {
  padding: 4px 12px;
  border-radius: 7px;
  border: 1px solid var(--wl-accent);
  background: transparent;
  color: var(--wl-accent);
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}
.tk-wl-copy:hover {
  background: var(--wl-accent);
  color: #ffffff;
}
.tk-wl-pre {
  margin: 0 !important;
  padding: 14px 16px !important;
  border-radius: 0 0 10px 10px !important;
  border: 1px solid var(--wl-border) !important;
  background: var(--wl-code) !important;
  color: var(--wl-text) !important;
  font-family: Consolas, 'JetBrains Mono', monospace !important;
  font-size: 12.5px !important;
  line-height: 1.58 !important;
  overflow-x: auto;
  white-space: pre;
}
</style>

<div class="tk-wix-lab" id="tk-wix-lab">
  <div class="tk-wl-head">
    <div class="tk-wl-title"><span class="tk-wl-dot"></span><span>jpackage + WiX 3.14 生产级打包配置生成器</span></div>
    <div class="tk-wl-sub">默认预填 ToolKit 1.9.9 真实发版参数 · 修改任意字段实时刷新</div>
  </div>

  <div class="tk-wl-grid">
    <div class="tk-wl-field">
      <label>软件名称 (--name)</label>
      <input type="text" id="tk-wl-name" value="ToolKit">
    </div>
    <div class="tk-wl-field">
      <label>版本号 (--app-version)</label>
      <input type="text" id="tk-wl-ver" value="1.9.9">
    </div>
    <div class="tk-wl-field">
      <label>发布者署名 (--vendor)</label>
      <input type="text" id="tk-wl-vendor" value="土块">
    </div>
    <div class="tk-wl-field">
      <label>主 JAR 文件名 (--main-jar)</label>
      <input type="text" id="tk-wl-jar" value="ToolKit.jar">
    </div>
    <div class="tk-wl-field">
      <label>启动主类 (--main-class)</label>
      <input type="text" id="tk-wl-main" value="shaoxia.MainLauncher">
    </div>
    <div class="tk-wl-field">
      <label>工作区根目录</label>
      <input type="text" id="tk-wl-root" value="D:\pkg_workspace">
    </div>
    <div class="tk-wl-field">
      <label>PFX 签名证书文件名</label>
      <input type="text" id="tk-wl-pfx" value="tukuai.pfx">
    </div>
    <div class="tk-wl-field">
      <label>时间戳服务器 (/tr)</label>
      <select id="tk-wl-tsa">
        <option value="http://timestamp.digicert.com">DigiCert (推荐)</option>
        <option value="http://timestamp.sectigo.com">Sectigo</option>
        <option value="http://timestamp.globalsign.com/tsa/r6advanced1">GlobalSign</option>
        <option value="http://time.certum.pl">Certum</option>
      </select>
    </div>
  </div>

  <div class="tk-wl-sec-label">按需附加 JDK 21 隐式模块与安装特性（基础 java.se 已默认内置）：</div>
  <div class="tk-wl-checks">
    <label class="tk-wl-chk"><input type="checkbox" data-mod="jdk.compiler" checked><span>jdk.compiler (动态编译插件)</span></label>
    <label class="tk-wl-chk"><input type="checkbox" data-mod="jdk.httpserver" checked><span>jdk.httpserver (内置HTTP服务)</span></label>
    <label class="tk-wl-chk"><input type="checkbox" data-mod="jdk.crypto.ec,jdk.crypto.cryptoki" checked><span>jdk.crypto.ec (HTTPS/大模型通信)</span></label>
    <label class="tk-wl-chk"><input type="checkbox" data-mod="jdk.charsets,jdk.localedata" checked><span>jdk.charsets (GBK中文编码)</span></label>
    <label class="tk-wl-chk"><input type="checkbox" data-mod="jdk.unsupported,jdk.zipfs,jdk.accessibility" checked><span>jdk.unsupported &amp; zipfs</span></label>
    <label class="tk-wl-chk"><input type="checkbox" id="tk-wl-custom-ui" checked><span>启用自定义 BMP 界面与中文协议</span></label>
    <label class="tk-wl-chk"><input type="checkbox" id="tk-wl-zgc" checked><span>启用 Java 21 分代 ZGC</span></label>
  </div>

  <div class="tk-wl-tabs">
    <button type="button" class="tk-wl-tab is-active" data-tab="step1">1. App-Image 镜像构建</button>
    <button type="button" class="tk-wl-tab" data-tab="step2">2. 去只读首签与引擎注入</button>
    <button type="button" class="tk-wl-tab" data-tab="wxs">3. 定制 main.wxs 源码</button>
    <button type="button" class="tk-wl-tab" data-tab="step4">4. MSI 封装与二次终签</button>
  </div>

  <div class="tk-wl-outbar">
    <span id="tk-wl-out-title">阶段一：生成免安装独立运行镜像 (PowerShell)</span>
    <button type="button" class="tk-wl-copy" id="tk-wl-copy">复制当前代码</button>
  </div>
  <pre class="tk-wl-pre" id="tk-wl-code"></pre>
</div>

<script>
(function () {
  var root = document.getElementById('tk-wix-lab');
  if (!root || root.dataset.bound === '1') return;
  root.dataset.bound = '1';

  var elName = document.getElementById('tk-wl-name');
  var elVer = document.getElementById('tk-wl-ver');
  var elVendor = document.getElementById('tk-wl-vendor');
  var elJar = document.getElementById('tk-wl-jar');
  var elMain = document.getElementById('tk-wl-main');
  var elRoot = document.getElementById('tk-wl-root');
  var elPfx = document.getElementById('tk-wl-pfx');
  var elTsa = document.getElementById('tk-wl-tsa');
  var elUi = document.getElementById('tk-wl-custom-ui');
  var elZgc = document.getElementById('tk-wl-zgc');
  var modChks = Array.prototype.slice.call(root.querySelectorAll('input[data-mod]'));
  var tabs = Array.prototype.slice.call(root.querySelectorAll('.tk-wl-tab'));
  var elTitle = document.getElementById('tk-wl-out-title');
  var elCode = document.getElementById('tk-wl-code');
  var btnCopy = document.getElementById('tk-wl-copy');

  var activeTab = 'step1';
  var outputs = {};

  function cleanDir(p) {
    return (p || 'D:\\pkg_workspace').trim().replace(/[\\/]+$/, '');
  }

  function render() {
    var name = (elName.value || 'ToolKit').trim();
    var ver = (elVer.value || '1.9.9').trim();
    var vendor = (elVendor.value || '土块').trim();
    var jar = (elJar.value || 'ToolKit.jar').trim();
    var mainCls = (elMain.value || 'shaoxia.MainLauncher').trim();
    var ws = cleanDir(elRoot.value);
    var pfx = (elPfx.value || 'tukuai.pfx').trim();
    var tsa = elTsa.value;

    var mods = ['java.se'];
    var hasCompiler = false;
    modChks.forEach(function (c) {
      if (c.checked) {
        var m = c.getAttribute('data-mod');
        mods.push(m);
        if (m.indexOf('jdk.compiler') !== -1) hasCompiler = true;
      }
    });

    var s1 = [
      'jpackage \x60',
      '  --type app-image \x60',
      '  --name "' + name + '" \x60',
      '  --app-version ' + ver + ' \x60',
      '  --vendor "' + vendor + '" \x60',
      '  --input "' + ws + '\\input" \x60',
      '  --main-jar "' + jar + '" \x60',
      '  --main-class ' + mainCls + ' \x60',
      '  --dest "' + ws + '\\image_out" \x60',
      '  --icon "' + ws + '\\assets\\logo_app.ico" \x60',
      '  --add-modules "' + mods.join(',') + '" \x60'
    ];
    if (hasCompiler) {
      s1.push('  --java-options "--add-modules=jdk.compiler" \x60');
    }
    if (elZgc.checked) {
      s1.push('  --java-options "-XX:+UseZGC" \x60');
      s1.push('  --java-options "-XX:+ZGenerational" \x60');
    }
    s1.push('  --java-options "-Xms256m" \x60');
    s1.push('  --java-options "-Xmx2048m" \x60');
    s1.push('  --java-options "-Dsun.awt.disablegrab=true" \x60');
    s1.push('  --java-options "-Djava.awt.im.style=on-the-spot" \x60');
    s1.push('  --java-options "-Dfile.encoding=UTF-8"');
    outputs.step1 = s1.join('\n');

    outputs.step2 = [
      '# 自动定位最新 x64 signtool.exe',
      '\x24signtool = Get-ChildItem "C:\\Program Files (x86)\\Windows Kits\\10\\bin\\*\\x64\\signtool.exe" |',
      '  Sort-Object FullName -Descending | Select-Object -First 1 -ExpandProperty FullName',
      '',
      '\x24exePath = "' + ws + '\\image_out\\' + name + '\\' + name + '.exe"',
      '',
      '# 1. 解除 jpackage 默认附加的只读属性，彻底解决 SignTool Access is denied',
      '(Get-Item \x24exePath).IsReadOnly = \x24false',
      '',
      '# 2. 为原生启动器加盖首次数字签名与权威时间戳',
      '& \x24signtool sign /f "' + ws + '\\assets\\' + pfx + '" /p "<你的PFX密码>" \x60',
      '  /tr "' + tsa + '" /td sha256 /fd sha256 \x24exePath',
      '',
      '# 3. 将外置原生引擎拷入 app/ 子目录（保留第三方组件官方原厂签名）',
      'if (Test-Path "' + ws + '\\native_payload") {',
      '  Copy-Item "' + ws + '\\native_payload\\*" "' + ws + '\\image_out\\' + name + '\\app\\" -Recurse -Force',
      '}'
    ].join('\n');

    outputs.wxs = [
      '<?xml version="1.0" encoding="utf-8"?>',
      '<Wix xmlns="http://schemas.microsoft.com/wix/2006/wi"',
      '     xmlns:util="http://schemas.microsoft.com/wix/UtilExtension">',
      '  <?ifdef JpIsSystemWide ?><?define JpInstallScope="perMachine"?><?else?><?define JpInstallScope="perUser"?><?endif?>',
      '  <?define JpProductLanguage=1033 ?>',
      '  <?define JpInstallerVersion=200 ?>',
      '  <?define JpCompressedMsi=yes ?>',
      '  <?include \x24(var.JpConfigDir)/overrides.wxi ?>',
      '  <?ifdef JpAllowUpgrades ?><?define JpUpgradeVersionOnlyDetectUpgrade="no"?><?else?><?define JpUpgradeVersionOnlyDetectUpgrade="yes"?><?endif?>',
      '  <?ifdef JpAllowDowngrades ?><?define JpUpgradeVersionOnlyDetectDowngrade="no"?><?else?><?define JpUpgradeVersionOnlyDetectDowngrade="yes"?><?endif?>',
      '',
      '  <Product Id="\x24(var.JpProductCode)" Name="\x24(var.JpAppName)" Language="\x24(var.JpProductLanguage)"',
      '           Version="\x24(var.JpAppVersion)" Manufacturer="\x24(var.JpAppVendor)" UpgradeCode="\x24(var.JpProductUpgradeCode)">',
      '    <Package Description="\x24(var.JpAppDescription)" Manufacturer="\x24(var.JpAppVendor)"',
      '             InstallerVersion="\x24(var.JpInstallerVersion)" Compressed="\x24(var.JpCompressedMsi)"',
      '             InstallScope="\x24(var.JpInstallScope)" Platform="x64" />',
      '    <Media Id="1" Cabinet="Data.cab" EmbedCab="yes" />',
      '',
      '    <WixVariable Id="WixUIBannerBmp" Value="' + ws + '\\wix_resources\\banner.bmp" />',
      '    <WixVariable Id="WixUIDialogBmp" Value="' + ws + '\\wix_resources\\dialog.bmp" />',
      '',
      '    <Upgrade Id="\x24(var.JpProductUpgradeCode)">',
      '      <UpgradeVersion OnlyDetect="\x24(var.JpUpgradeVersionOnlyDetectUpgrade)" Property="JP_UPGRADABLE_FOUND"',
      '                      Maximum="\x24(var.JpAppVersion)" MigrateFeatures="yes" IncludeMaximum="\x24(var.JpUpgradeVersionOnlyDetectUpgrade)" />',
      '      <UpgradeVersion OnlyDetect="\x24(var.JpUpgradeVersionOnlyDetectDowngrade)" Property="JP_DOWNGRADABLE_FOUND"',
      '                      Minimum="\x24(var.JpAppVersion)" MigrateFeatures="yes" IncludeMinimum="\x24(var.JpUpgradeVersionOnlyDetectDowngrade)" />',
      '    </Upgrade>',
      '    <Binary Id="JpCaDll" SourceFile="wixhelper.dll"/>',
      '    <CustomAction Id="JpFindRelatedProducts" BinaryKey="JpCaDll" DllEntry="FindRelatedProductsEx" />',
      '    <Directory Id="TARGETDIR" Name="SourceDir"/>',
      '    <Feature Id="DefaultFeature" Title="!(loc.MainFeatureTitle)" Level="1">',
      '      <ComponentGroupRef Id="Shortcuts"/><ComponentGroupRef Id="Files"/><ComponentGroupRef Id="FileAssociations"/>',
      '    </Feature>',
      '    <CustomAction Id="JpSetARPINSTALLLOCATION" Property="ARPINSTALLLOCATION" Value="[INSTALLDIR]" />',
      '    <CustomAction Id="JpSetARPCOMMENTS" Property="ARPCOMMENTS" Value="\x24(var.JpAppDescription)" />',
      '    <CustomAction Id="JpSetARPCONTACT" Property="ARPCONTACT" Value="\x24(var.JpAppVendor)" />',
      '    <CustomAction Id="JpSetARPSIZE" Property="ARPSIZE" Value="\x24(var.JpAppSizeKb)" />',
      '    <?ifdef JpIcon ?><Property Id="ARPPRODUCTICON" Value="JpARPPRODUCTICON"/><Icon Id="JpARPPRODUCTICON" SourceFile="\x24(var.JpIcon)"/><?endif?>',
      '    <UIRef Id="JpUI"/>',
      '    <InstallExecuteSequence>',
      '      <Custom Action="JpSetARPINSTALLLOCATION" After="CostFinalize">Not Installed</Custom>',
      '      <Custom Action="JpSetARPCOMMENTS" After="CostFinalize">Not Installed</Custom>',
      '      <Custom Action="JpSetARPCONTACT" After="CostFinalize">Not Installed</Custom>',
      '      <Custom Action="JpSetARPSIZE" After="CostFinalize">Not Installed</Custom>',
      '      <RemoveExistingProducts Before="CostInitialize"/>',
      '      <Custom Action="JpFindRelatedProducts" After="FindRelatedProducts"/>',
      '    </InstallExecuteSequence>',
      '    <InstallUISequence><Custom Action="JpFindRelatedProducts" After="FindRelatedProducts"/></InstallUISequence>',
      '  </Product>',
      '</Wix>'
    ].join('\n');

    var s4 = [
      'jpackage \x60',
      '  --type msi \x60',
      '  --app-image "' + ws + '\\image_out\\' + name + '" \x60',
      '  --name "' + name + '" \x60',
      '  --app-version ' + ver + ' \x60',
      '  --vendor "' + vendor + '" \x60',
      '  --description "' + name + ' ' + ver + '" \x60',
      '  --dest "' + ws + '\\dist" \x60',
      '  --icon "' + ws + '\\assets\\logo_app.ico" \x60'
    ];
    if (elUi.checked) {
      s4.push('  --license-file "' + ws + '\\assets\\license_zh.rtf" \x60');
      s4.push('  --resource-dir "' + ws + '\\wix_resources" \x60');
    }
    s4.push('  --win-dir-chooser \x60');
    s4.push('  --win-shortcut \x60');
    s4.push('  --win-menu \x60');
    s4.push('  --verbose');
    s4.push('');
    s4.push('# 对最终生成的 MSI 安装包执行二次签名');
    s4.push('\x24msiFile = "' + ws + '\\dist\\' + name + '-' + ver + '.msi"');
    s4.push('(Get-Item \x24msiFile).IsReadOnly = \x24false');
    s4.push('& \x24signtool sign /f "' + ws + '\\assets\\' + pfx + '" /p "<你的PFX密码>" \x60');
    s4.push('  /tr "' + tsa + '" /td sha256 /fd sha256 \x24msiFile');
    outputs.step4 = s4.join('\n');

    var titles = {
      step1: '阶段一：生成免安装独立运行镜像 (PowerShell)',
      step2: '阶段二：解除只读锁、首次签名 ' + name + '.exe 并注入 app/ 外置引擎',
      wxs: '阶段三：保存到 ' + ws + '\\wix_resources\\main.wxs',
      step4: '阶段四：封装 ' + name + '-' + ver + '.msi 并完成二次数字签名'
    };
    elTitle.textContent = titles[activeTab];
    elCode.textContent = outputs[activeTab];
  }

  tabs.forEach(function (btn) {
    btn.addEventListener('click', function () {
      activeTab = btn.getAttribute('data-tab');
      tabs.forEach(function (b) { b.classList.toggle('is-active', b === btn); });
      render();
    });
  });

  btnCopy.addEventListener('click', function () {
    var txt = outputs[activeTab] || '';
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(txt).then(function () {
        btnCopy.textContent = '已复制 ✓';
        setTimeout(function () { btnCopy.textContent = '复制当前代码'; }, 1400);
      });
    }
  });

  [elName, elVer, elVendor, elJar, elMain, elRoot, elPfx].forEach(function (el) {
    el.addEventListener('input', render);
  });
  [elTsa, elUi, elZgc].forEach(function (el) {
    el.addEventListener('change', render);
  });
  modChks.forEach(function (c) { c.addEventListener('change', render); });

  render();
})();
</script>

---

## 六、高频踩坑与排错速查表

| 故障现象或报错信息 | 背后的真实原因 | 标准修复方案 |
| :--- | :--- | :--- |
| `Can not find WiX tools (light.exe, candle.exe)` | 未安装 WiX 3.14，或配置系统 `Path` 后未重启终端窗口 | 将 `C:\Program Files (x86)\WiX Toolset v3.14\bin` 加入系统 `Path` 并重开 PowerShell |
| `SignTool Error: Access is denied` | `jpackage` 生成的 `.exe` 默认携带 `ReadOnly` 只读属性，或杀软正在短暂扫描新文件 | 先执行 `(Get-Item $exe).IsReadOnly = $false` 再签名；若仍被锁，用 `cmd /c copy` 生成临时复件签名后拷回 |
| 安装界面中文许可协议全部显示乱码问号 | 给 `--license-file` 传入了纯文本 UTF-8 `.txt` 或未转义的中文 RTF | 使用本文第三步脚本生成带 `\ansicpg936` 与 `\uNNNN?` 转义的纯 ASCII `.rtf` 文件 |
| 安装后 `app/` 目录里多出一份无用的 `.ico` 或 `.pfx` | 把图标或证书直接塞进了 `--input` 目录（`input` 内一切文件都会原样打包进 `app/`） | `--input` 目录只放 `ToolKit.jar`；图标、证书与协议统一放到外部 `assets/` 目录引用 |
| 控制面板卸载列表里“发布者”显示未知 | 执行 `jpackage` 时漏掉了 `--vendor` 参数（代码签名证书的 `CN` 并不会自动映射为 MSI 发布者） | 在 `app-image` 与 `msi` 两步命令中均显式加上 `--vendor "土块"` |
| 打包后 HTTPS 接口报错或动态编译失效 | `jlink` 裁剪运行时未包含隐式 SPI 模块（如 `jdk.crypto.ec` 或 `jdk.compiler`） | 在 `--add-modules` 中补齐对应模块，并为动态编译加上 `--java-options "--add-modules=jdk.compiler"` |
| 版本号报错 `Version string is not valid` | MSI 规范限制版本号前三段必须为纯数字（如 `1.9.9`），不支持 `-SNAPSHOT` 或 `-beta` 后缀 | 将 `--app-version` 保持为标准三段纯数字格式（如 `1.9.9`） |

---

## 七、作者感悟

总而言之，写到这里我不禁想起技术圈里那句名言——“人生苦短，我用 Python”。如果单纯只是想快速手搓一个桌面小工具，学 Python 确实轻松太多了：它的官方参考实现 **CPython** 本身就是用 C 语言编写的，天然擅长作为“胶水语言”无缝桥接底层 C/C++ 原生生态，再加上庞大的社区支持，生态包几乎随拿随用。反观 Java，作为一门静态强类型字节码语言，从编译构建、JPMS 模块化运行时裁剪（抽取精简 JRE），再到桌面原生安装包封装，整条工具链宛如一头庞大而复杂的“混沌巨兽”。Java 真正封神的主战场在企业级后端与高并发服务端架构——在那里它完善、稳健且不可替代；但单从现代轻量桌面客户端开发的视角来看，在 AI 大模型与智能体（Agent）横扫一切的今天，Java 确实已不再是最轻巧讨喜的选择。

不知不觉，我打磨 **ToolKit** 这套软件也已经半年多了。今天回过头看，一路跋涉过来，确实没有什么技术硬骨头是真正啃不下的。倘若站在今天的视角回望起点，或许我只需要充值一个大模型会员，把界面草图丢给 AI 智能体，让它日夜不停地跑上“七七四十九天”，似乎也能攒出一个大差不差的成品。但 ToolKit 的的确确是我配合着自己的 Gemini（我常戏称它为“美国大豆包”），一行代码、一个像素地亲手死磕改出来的，一起熬过了无数个深夜。

人们往往太在意“快”，太在意立竿见影的结果——包括以前的我也是如此，总渴望立刻做出一款惊艳四座的软件来“一战成名”。可恰恰是因为心急，早期架构才不得不反复推倒、修修补补了很长一段岁月。慢下来之后我才真正明白，世间有许多事情本就是快不得的：感情如此，成长如此，读书如此，打磨作品亦是如此。哪怕我写下了这么多篇技术笔记，也不过是将自己踩坑淌血换来的经验提炼浓缩；您读到这里或许也会会心一笑，心想“我靠，这写的都是啥玩意儿”。

好了，闲话就聊到这里。如果非要用一句话来凝练我此刻最真实的心境，那便是：

**欲速不达，求真求实。**
