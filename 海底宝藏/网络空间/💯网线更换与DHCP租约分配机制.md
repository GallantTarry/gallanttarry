# 💯网线更换与DHCP租约分配机制

在日常网络排障中，流传着一句耳熟能详的经验法则：**“仅仅更换一根网线，电脑的内网 IP 地址不会发生改变。”**

这句话在**传统台式机与自带主板 RJ45 网口的笔记本**上确实成立——普通双绞线只是工作在 **OSI 物理层（L1）** 的纯铜无源导线，仅负责传导高频电信号，本身没有任何硬件身份；而局域网分配 IP 认的是 **数据链路层（L2）** 网卡接口的标识。

**但在轻薄本普及的现代办公硬件生态下，这条经验法则经常当场失灵：**

如果你使用的是自带转接头的 **Type-C / USB 转 RJ45 网线**或**多功能扩展坞**，拔下工位上的旧线、换插另一条同款转接线，电脑的内网 IP **极大概率会立刻变成一个新地址**。本文将从地址归属边界、DHCP 租约状态机、转接线芯片原理到固定 IP 避坑实操，把这一现象背后的底层逻辑彻底讲透。

![网线更换与DHCP租约机制图](../../media/网线更换与DHCP租约机制图.jpg)

---

## 一、先划清边界：外网 IP 与内网 IP 分别跟什么绑定？

讨论“换线变不变 IP”之前，必须先将家庭或企业网络中的**宽带外网出口地址（WAN 侧）**与**局域网私网地址（LAN 侧）**严格拆开来看：

### 1. 局域网私网 IP（内网 IP）：认网卡标识，不认电脑名字

在局域网内部（常见为 [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918.html) 规定的 `192.168.x.x`、`10.x.x.x` 或 `172.16.x.x` – `172.31.x.x` 私网网段），终端设备的内网 IPv4 地址由 **DHCP 服务器**（家用场景通常集成在无线路由器内，企业网常由核心交换机或独立服务器承担）自动下发。

* **底层查账主键（`Option 61` 与 `MAC`）**：根据 [RFC 2131（DHCPv4 协议规范）](https://www.rfc-editor.org/rfc/rfc2131.html) 与 [RFC 2132](https://www.rfc-editor.org/rfc/rfc2132.html)，路由器内部维护着一张 **DHCP 租约记录表（Lease Table）**。服务器在检索历史租约时，优先比对客户端上报的 **`Option 61`（客户端标识符，Client Identifier）**；若未携带该选项，则直接比对报文头部的 **`chaddr`（客户端硬件地址，即网卡 MAC 地址）**。
* **主流系统的默认行为**：Windows 与 macOS 的 DHCPv4 客户端默认直接把 `Option 61` 填为当前活动网卡的 **MAC 地址**（硬件类型 `0x01` 加 6 字节物理地址）。因此在日常桌面环境中，可以准确地理解为：**私网 IP 严格绑定在具体那块参与通信的网卡 MAC 地址上**。
* **澄清一个高频误区——“路由器不是认我的电脑主机名吗？”**
  终端申请 IP 时，确实常通过 `Option 12（Host Name）` 顺带把电脑名称（如 `MacBook-Pro` 或 `DESKTOP-A1B2`）发给路由器，但**主机名仅供路由器管理后台列表展示备注，绝非分配 IP 的依据**。最直观的证明是：同一台笔记本同时连上 Wi-Fi 并插上网线，两边上报的主机名一模一样，但因为无线网卡与有线网卡拥有不同的 MAC 地址，路由器依然会给它分配**两个不同的内网 IP**。

> **Linux 服务端补充说明**：部分现代 Linux 发行版（如默认启用 `systemd-networkd` 的 Ubuntu Server）遵循 [RFC 4361](https://www.rfc-editor.org/rfc/rfc4361.html)，默认使用由 `/etc/machine-id` 派生的 `DUID + IAID` 作为 `Option 61` 客户端标识符，而非纯 MAC 地址。这也是克隆 Linux 虚拟机后即便重置了虚拟网卡 MAC，仍可能拿到相同 DHCP 地址的原因（在 Netplan 配置中显式声明 `dhcp-identifier: mac` 即可切回按 MAC 识别）。

### 2. 宽带外网出口 IP（公网 IP / 运营商 CGNAT）：认宽带账号与线路

* **分配主体**：由宽带运营商（ISP，如电信、联通、移动）的宽带接入服务器（BRAS / BNG），在光猫或路由器执行 PPPoE 拨号（或 IPoE 自动接入）时按**宽带账号与入户线路**动态下发。
* **现实形态**：受限于全球 IPv4 地址枯竭，如今普通家庭宽带在路由器 WAN 口拿到的往往是 [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598.html) 定义的 `100.64.0.0/10` 运营商级内网地址（CGNAT），再由运营商大网关统一转换为公网 IPv4 出网；仅在光猫/路由器重拨或运营商定时轮换时才会变动。**无论你在房间里拔插多少次网线，都不会触发外网出口 IP 变更。**

### 3. 顺带一提：开启 IPv6 后，换线会变地址吗？

国内主流宽带现已全面双栈支持 IPv6（常见以 `240e:`、`2408:`、`2409:` 开头）。终端通过 **SLAAC（无状态地址自动配置，[RFC 4862](https://www.rfc-editor.org/rfc/rfc4862.html) / [RFC 7217](https://www.rfc-editor.org/rfc/rfc7217.html)）** 或 **DHCPv6（[RFC 8415](https://www.rfc-editor.org/rfc/rfc8415.html)）** 生成本机 IPv6 地址时，接口标识符同样绑定在**具体的网络接口**上：同一板载网口更换普通铜线时，稳定型 IPv6 地址保持不变（直至运营商重拨更换前缀）；而更换带芯片的 Type-C 转接线时，系统会将其枚举为全新网络接口，IPv6 地址也会随之重新生成。

---

## 二、协议底层拆解：DHCP 是怎么“发新号”与“续旧号”的？

看懂了路由器手里的“租约账本”，我们再深入一层，看看网线插上的一瞬间，电脑与路由器在协议层究竟聊了什么（基于 `UDP` 协议：客户端 `68` 端口 ⇄ 服务端 `67` 端口）：

| 触发时机 | 客户端状态（RFC 2131） | 实际报文交互流程 | 最终 IP 结果 |
| :--- | :--- | :--- | :--- |
| **陌生新网卡首次连入**<br>（如插上一根全新的 Type-C 芯片网线） | **`INIT`**<br>（全新初始化） | **完整 `DORA` 四步广播握手**：<br>1. `DHCPDISCOVER`（广播寻管家）<br>2. `DHCPOFFER`（查账无记录，挑空闲 IP 提议）<br>3. `DHCPREQUEST`（广播确认申领该提议）<br>4. `DHCPACK`（正式写入租约表并盖章生效） | **分配全新空闲 IP**<br>（启用前客户端还会按 [RFC 5227](https://www.rfc-editor.org/rfc/rfc5227.html) 发 ARP 探测防冲突） |
| **同一网卡拔插网线重连**<br>（如台式机换一根普通纯铜双绞线） | **`INIT-REBOOT`**<br>（断线重连核验） | **精简两步快速核验**：<br>1. 物理链路恢复（Link Up），客户端直接广播 `DHCPREQUEST`，在 `Option 50` 中指名请求沿用断线前的旧 IP；<br>2. 路由器核对 MAC 与网段无误，直接回 `DHCPACK` 放行（若换插到了其他子网，则回 `DHCPNAK` 打回重走 DORA）。 | **毫秒级恢复原 IP**<br>（连完整的四步广播都无需重跑） |
| **持续在线期间自动续命**<br>（网线一直插着正常办公） | **`BOUND` → `RENEWING`**<br>（后台静默续期） | **双计时器平滑续租**：<br>• 租期过半（**`T1 = 50%`**，如 24 小时租期的第 12 小时），电脑用**单播**静默向原路由器发 `DHCPREQUEST`，收到 `ACK` 后租期重置；<br>• 若原路由器失联，到 **`T2 = 87.5%`** 时改为**广播**重绑（`REBINDING`）；直至 **100% 期满**才释放地址。 | **全程不断流、不换 IP** |

> **排障实战彩蛋：为什么有时换完网线，电脑查出 `169.254.x.x` 且彻底上不了网？**
>
> 当网口物理指示灯正常亮起（Link Up，触发系统发起寻址），但连续发出的 `DHCPDISCOVER` 广播没有任何服务器应答时，Windows 与 macOS 会遵循 [RFC 3927](https://www.rfc-editor.org/rfc/rfc3927.html) 启动**链路本地寻址（APIPA）**，在 `169.254.0.0/16` 网段自拟一个无网关的临时地址。
>
> 需要注意的是：**普通网线铜芯折断一般不会触发 `169.254.x.x`**（1/2/3/6 号核心线断路会直接 Link Down，系统提示“网络电缆被拔出”；仅 4/5/7/8 断路则会从千兆降速至百兆并照常拿到正常 IP）。实战中看到 **“灯亮 + `169.254.x.x`”**，九成以上是 **L2/L3 逻辑或上联故障**——例如网线误插进了未接上层路由的孤立交换机、路由器 DHCP 服务关闭或地址池耗尽、交换机 VLAN 隔离 / 802.1X 准入拦截，仅在极少数严重串扰或单通的劣质线缆上（勉强协商成功但广播丢包）才会触发。排障时优先查**上联跳线、VLAN 策略与路由器 DHCP 状态**，一查一个准！

---

## 三、现代硬件盲区：为什么换根网线等于换了块网卡？

### 1. 高频踩坑：自带独立网卡芯片的 Type-C / USB 转接线与扩展坞

如今的轻薄办公本（如 MacBook Air / Pro、ThinkPad X1 Carbon、Dell XPS、Surface 等）为了压缩机身厚度，**不仅砍掉了厚重的 RJ45 水晶头母口，也一并省去了主板上的内置有线以太网控制器芯片**。

在现代办公桌上，大家随手插拔的所谓“网线”，绝大多数属于以下两种形态：

1. **一体化 Type-C / USB-A 转 RJ45 网线**（USB 插头金属壳内部直接集成了微型电路板与网卡芯片）；
2. **Type-C 多功能扩展坞（Docking Station）**侧面的千兆 / 2.5G 有线网口。

这两类配件与传统纯铜双绞线有着本质的代差：

* **MAC 地址长在线上，不在电脑上**：Type-C 转接线或扩展坞内部封装了一颗完整的 **USB 以太网控制器芯片**（千兆常见如 `Realtek RTL8153`、`ASIX AX88179`，2.5G 常见如 `Realtek RTL8156`；雷电 / USB4 扩展坞则常内置 PCIe 通道的 `Intel I225` 芯片）。每颗芯片在出厂时，都已在内部非易失性存储器（eFuse / EEPROM）中烧录了**独立的全球唯一物理 MAC 地址**。
* **换线的连带连锁反应**：当你把工位上的 A 号 Type-C 网线拔下，换插同事递过来的 B 号同款 Type-C 网线时，**操作系统的硬件总线实际经历了一次“卸载旧外置网卡 → 枚举全新外置网卡”的热插拔过程**。系统随即带着 B 线芯片那串陌生的 MAC 地址发起 `DORA` 广播；而在路由器的租约账本里，刚才 A 线的旧租约尚未过期（正占着原 IP），面对眼前这串查无记录的新 MAC，路由器自然将其判定为**第二台全新入网的设备**，从地址池里另行分配一个**全新的内网 IP**。

### 2. 企业级解药：商用本 BIOS 里的「MAC 地址直通」

在推行共享工位（Hot-Desking）与企业 802.1X 网络准入控制的公司里，员工每天抱着笔记本坐不同工位、插桌上不同的扩展坞。如果每次换工位都因为扩展坞芯片而改变 MAC 和 IP，内网白名单与固定地址策略就会彻底瘫痪。

为了解决这一痛点，联想 ThinkPad、戴尔 Latitude / XPS、惠普 EliteBook 等商用笔记本在主板 BIOS 中专门设计了 **MAC 地址直通（MAC Address Pass-Through，简称 MAPT）** 功能：

* 主板出厂时在 BIOS 固件里额外预留了一串专属于这台笔记本的**系统级直通 MAC 地址**；
* 开启该选项并接入受支持的 USB-C / 雷电扩展坞时，系统底层驱动会自动用这串直通 MAC **覆盖掉扩展坞内置芯片的出厂 MAC**；
* 这样一来，无论你在公司换插哪一个工位的扩展坞，向路由器上报的 `chaddr` 与 `Option 61` 始终是笔记本自己的同一串直通 MAC，**内网 IP 与准入权限都能纹丝不动**；
* **硬件兼容门槛提醒**：MAPT 并非单靠笔记本 BIOS 就能通吃所有外设，它需要**扩展坞网卡芯片、系统驱动与主板 ACPI 固件三方协同**（常见于品牌原厂扩展坞及支持直通特性的 Realtek `RTL8153` / `RTL8156`、特定 Intel 控制器）。若开启 BIOS 开关后插上杂牌低价转接线或不支持该指令的 `ASIX` 方案扩展坞，直通会静默失效，系统仍会回退上报线缆芯片的出厂 MAC。

### 3. 普通纯铜双绞线：哪 3 种情况下换线也会变 IP？

即便使用的是两头均为 RJ45 水晶头的纯铜无源双绞线、电脑主板网卡 MAC 分毫未变，在以下三种网络工程场景中，换线操作同样会导致内网 IP 改变：

1. **换插到了划分不同 VLAN 或访客网络的端口**：企业交换机的不同物理面板口常被划入不同的 `VLAN`（虚拟局域网），部分家用路由器也支持将特定 LAN 口设为独立的访客网段或 IPTV 专口。换线时若顺手插进了另一个子网的网口，重连核验会收到 `DHCPNAK` 并重新申请新网段地址（例如从 `192.168.10.x` 变为 `192.168.20.x`）。
2. **断网期间旧租约已过期，且原 IP 恰好被其他设备抢占**：需要补充的是，许多家用路由器（如基于 `dnsmasq` 的固件）默认会根据 MAC 地址哈希计算候选 IP，或在后台保留过期记录作为软预留——因此即便断网超过租期，只要地址池宽裕，重连时往往仍能拿回原 IP；**唯有在租期耗尽且局域网地址池紧张、原 IP 已被新连入设备占走时**，路由器才会改派其他空闲 IP。
3. **换线排障时顺手断电重启了路由器**：不少消费级路由器为了减少闪存擦写寿命损耗，将 DHCP 租约表保存在断电即失的内存（`RAM / tmpfs`）中。一旦拔电重启，旧账本瞬间清零，家里手机、电视、电脑重连抢号的先后次序发生变化，分到的尾号自然重新洗牌。

---

## 四、换了路由器内网 IP 会变吗？如何稳妥锁死固定 IP？

**如果直接换上一台未做特殊配置的新路由器，电脑的内网 IP 几乎 100% 会重新分配。**

原因非常直观——你把局域网里的“发号管家”连人带账本一起换掉了：

1. **各品牌路由器的出厂默认网段不同**：例如 TP-Link / 水星常见为 `192.168.1.0/24` 或 `192.168.0.0/24`，华为 / 荣耀常见为 `192.168.3.0/24`，小米常见为 `192.168.31.0/24`，华硕常见为 `192.168.50.0/24`。网络前缀变了，全屋设备的内网门牌号必然整体迁移。
2. **新路由器的 DHCP 租约表是一张白纸**：即使新旧路由器碰巧同属 `192.168.1.0/24` 网段，新管家首次通电时没有任何历史绑定记忆，只能按终端发起 `DORA` 握手的先后顺序，从地址池起始号段（如 `.100` 起）依次重新发牌。

### 工程实战：怎样让 NAS、打印机或本地服务器永远固定同一个内网 IP？

当你在局域网内部署了 NAS 私有云、网络共享打印机、SSH 开发机或端口转发规则时，按推荐优先级可采用以下两种固化方案（换新路由器时，只需先在后台将新路由器的 **LAN 口网关网段**修改为与旧路由器一致，再套用下列配置即可）：

#### 方案一（首选推荐）：路由器后台配置「DHCP 静态地址保留（IP-MAC 绑定）」

* **操作方式**：电脑或 NAS 系统内保持默认的**“自动获得 IP 地址与 DNS”**不用动；登录路由器管理后台，在“DHCP 静态 IP 分配 / 地址保留”列表中，将该设备的 **MAC 地址**与指定的内网 IP（如 `192.168.1.88`）绑定保存。
* **核心优势**：集中管理最省心，日后调整 DNS 或网关时全网自动同步，且路由器会主动为你预留该地址，**从根源上杜绝局域网 IP 冲突**。
* **Type-C 网线避坑提示**：静态绑定认的是网卡 MAC——若目标设备通过 Type-C 转接线联网，绑定的其实是**那根转接线芯片的 MAC**。请给这根线做好标记专机专用，否则一旦换线，静态绑定就会因 MAC 不匹配而失效。

#### 方案二：在终端操作系统内手动填写静态 IP（严守三条防翻车铁律）

如果你无权登录公司或房东的路由器后台，只能在电脑网络适配器属性中关闭 DHCP、手动指定静态 IPv4 配置，请务必严守以下三条工程铁律：

1. **静态 IP 必须避开路由器的动态 DHCP 地址池区间（防撞车铁律）**：
   假设路由器网关是 `192.168.1.1`，动态地址池设为 `192.168.1.100` ~ `192.168.1.249`，手动填写的静态 IP **应选在地址池之外的 `.2` ~ `.99` 范围**（例如 `192.168.1.50`）。选定前请先确认无人占用——由于 Windows 防火墙和多数终端默认禁 `ping`，仅靠 `ping` 不通容易误判撞车，**稳妥做法是 `ping` 完立即执行 `arp -a` 检查二层 ARP 表是否解析出对应 MAC**（有权限时最好直接对照路由器后台设备列表）。若图省事随手填了一个池内的 `.105`，因为你没走 DHCP 登记，当这台电脑休眠未响应探测时，路由器很可能把 `.105` 分给新连 Wi-Fi 的手机；等电脑唤醒瞬间就会爆发**局域网 IP 地址冲突**，导致两台设备双双断流！
2. **切勿漏填子网掩码、默认网关与 DNS 服务器（防“假断网”铁律）**：
   将 IP 切为手动模式时，Windows 会同步要求手动填写 **DNS 服务器**。若只填了 IP（`192.168.1.50`）、子网掩码（`255.255.255.0`）和默认网关（`192.168.1.1`）却把 DNS 留空，就会出现经典的**“能登已在线软件、能 `ping` 通外网纯数字 IP，但浏览器打不开任何域名网站”**的半瘫痪现象（DNS 可填入路由器网关 IP，或 `223.5.5.5`、`119.29.29.29` 等公共 DNS）。
3. **仅推荐用于固定台式机/服务器，笔记本慎用（防“换网断联”铁律）**：
   在操作系统内写死静态 IP 会彻底丧失跨局域网的自动适配能力。如果你在公司给网口（或随身 Type-C 转接线）手动填死了 `10.10.20.50`，下班带回家插上 `192.168.1.0/24` 的家用路由器时，设备会因为网段与网关不匹配直接彻底断网，必须再次手动改回“自动获得 IP 地址”。**这也是日常优先推荐方案一（路由器侧绑定）的根本原因——既能锁死内网地址，又保留了设备带出门即插即用的漫游灵活性。**

> **Type-C 网线避坑提示**：与方案一相呼应，Windows 与 macOS 的手动静态 IPv4 配置同样是**按网卡适配器实例（GUID / 硬件端口）独立保存**的。若你给 A 号 Type-C 转接线手动填了 `192.168.1.50`，一旦换插 B 号转接线，系统会将其枚举为全新外置网卡并默认启用自动获取（DHCP），原手动静态配置同样不会跟着迁移过去。

---

## 五、全景对比速查表与交互式租约沙盒

先把日常最易遇到的 6 类连接变动浓缩为一张速查对照表：

| 终端与硬件连接场景 | 实际参与通信的 MAC 归属 | 动作后上报 MAC 是否改变 | 内网 IP 结果 | 底层协议机制说明 |
| :--- | :--- | :---: | :---: | :--- |
| **台式机 / 带 RJ45 口笔记本**<br>（同网段更换普通纯铜双绞线） | 电脑主板板载网卡 | **不变** | **保持不变** | 纯铜线仅为 L1 导电介质；网卡重连走 `INIT-REBOOT` 命中租约表续用原 IP |
| **轻薄本 / MacBook**<br>（更换另一条 Type-C 转接线或扩展坞） | **外接线缆插头 / 扩展坞内置网卡芯片** | **改变** | **大概率改变** | 换线等价于插入全新外置网卡，携新芯片 MAC 触发完整 `DORA` 申请新 IP |
| **商用笔记本开启 BIOS MAC 直通**<br>（跨工位更换兼容的 USB-C 扩展坞） | 笔记本 BIOS 系统直通 MAC（覆盖坞站芯片） | **不变** | **保持不变** | 驱动以机身专属直通 MAC 覆盖扩展坞出厂 MAC，路由器识别为同一老设备 |
| **任意电脑更换普通纯铜网线**<br>（但换插进不同 VLAN / 访客网段端口） | 原网卡自身 | **不变** | **必定改变** | 物理端口广播域与子网前缀已变，原地址核验收到 `DHCPNAK` 后重领新子网 IP |
| **局域网更换全新路由器**<br>（未手动对齐旧网段与静态保留表） | 原网卡自身 | **不变** | **基本必变** | 新路由器默认网段往往不同，且全新 `Lease Table` 为空，按接入先后重新排号 |
| **接入孤立交换机或 DHCP 隔绝端口**<br>（物理亮灯但广播无法触达 DHCP 服务） | 原网卡自身 | **不变** | **变为 `169.254.x.x`** | 连续 `DHCPDISCOVER` 广播无响应，系统触发 RFC 3927 链路本地寻址（无法上网） |

### 动手实验：换线与 DHCP 租约分配交互沙盒

点击下方 **6 个典型场景预设按钮**，或任意自由组合三个下拉菜单（切换即自动推演，也可点击「重播握手过程」回看动画），实时观察**上报网卡 MAC 的变化**、**DHCP 握手报文路径**以及**路由器租约账本（Lease Table）**的动态增删过程：

<style>
.tk-dhcp {
  --dh-bg: #14161a;
  --dh-panel: #1c1f26;
  --dh-sub: #101216;
  --dh-border: #323846;
  --dh-line: rgba(148, 163, 184, 0.18);
  --dh-text: #f1f5f9;
  --dh-muted: #94a3b8;
  --dh-green: #10b981;
  --dh-primary-fg: #052e16;
  --dh-red: #f43f5e;
  --dh-amber: #f59e0b;
  --dh-blue: #38bdf8;
  --dh-code-bg: rgba(56, 189, 248, 0.12);
  box-sizing: border-box;
  margin: 22px 0 28px;
  padding: 20px;
  border: 1.5px solid var(--dh-border);
  border-radius: 12px;
  background: var(--dh-bg);
  color: var(--dh-text);
  font-family: "Inter", -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif;
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.42);
}
body.theme-light .tk-dhcp {
  --dh-bg: #faf8f3;
  --dh-panel: #ffffff;
  --dh-sub: #f3efe6;
  --dh-border: #181715;
  --dh-line: rgba(24, 23, 21, 0.16);
  --dh-text: #181715;
  --dh-muted: #57524a;
  --dh-green: #1f6e50;
  --dh-primary-fg: #ffffff;
  --dh-red: #c93b2b;
  --dh-amber: #b86b14;
  --dh-blue: #204e78;
  --dh-code-bg: rgba(32, 78, 120, 0.1);
  box-shadow: 5px 5px 0 rgba(24, 23, 21, 0.14);
}
.tk-dhcp, .tk-dhcp *, .tk-dhcp *::before, .tk-dhcp *::after {
  box-sizing: border-box;
}
.tk-dhcp-head {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  padding-bottom: 12px;
  margin-bottom: 14px;
  border-bottom: 1.5px solid var(--dh-line);
}
.tk-dhcp-title {
  font-size: 16px;
  font-weight: 800;
  color: var(--dh-text);
  display: flex;
  align-items: center;
  gap: 8px;
}
.tk-dhcp-dot {
  width: 10px;
  height: 10px;
  border-radius: 2px;
  background: var(--dh-green);
  display: inline-block;
}
.tk-dhcp-tag {
  font-family: "JetBrains Mono", Consolas, monospace;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.05em;
  color: var(--dh-muted);
}
.tk-dhcp-presets {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  margin-bottom: 14px;
}
.tk-dhcp-btn {
  appearance: none;
  border: 1px solid var(--dh-border);
  background: var(--dh-panel);
  color: var(--dh-text);
  padding: 6px 11px;
  border-radius: 6px;
  font-size: 12px;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.14s ease, border-color 0.14s ease, background 0.14s ease;
  font-family: inherit;
}
.tk-dhcp-btn:hover {
  transform: translateY(-1px);
  border-color: var(--dh-blue);
}
.tk-dhcp-btn.is-primary {
  background: var(--dh-green);
  border-color: var(--dh-green);
  color: var(--dh-primary-fg);
}
.tk-dhcp-btn.is-current {
  border-color: var(--dh-blue);
  box-shadow: 0 0 0 1.5px var(--dh-blue);
}
.tk-dhcp-controls {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 10px;
  margin-bottom: 14px;
}
.tk-dhcp-field {
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.tk-dhcp-label {
  font-size: 11.5px;
  font-weight: 700;
  color: var(--dh-muted);
}
.tk-dhcp-select {
  width: 100%;
  padding: 7px 10px;
  border-radius: 6px;
  border: 1px solid var(--dh-border);
  background: var(--dh-sub);
  color: var(--dh-text);
  font-size: 12.5px;
  font-weight: 600;
  font-family: inherit;
  outline: none;
}
.tk-dhcp-select:focus {
  border-color: var(--dh-blue);
}
.tk-dhcp-summary {
  background: var(--dh-panel);
  border: 1px solid var(--dh-border);
  border-radius: 8px;
  padding: 12px 14px;
  margin-bottom: 12px;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}
.tk-dhcp-kv {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  font-size: 12.5px;
}
.tk-dhcp-kv span b {
  font-family: "JetBrains Mono", Consolas, monospace;
  color: var(--dh-blue);
}
.tk-dhcp-verdict {
  padding: 4px 11px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 800;
  border: 1px solid currentColor;
}
.tk-dhcp-verdict.is-same {
  color: var(--dh-green);
  background: rgba(16, 185, 129, 0.12);
}
.tk-dhcp-verdict.is-changed {
  color: var(--dh-amber);
  background: rgba(245, 158, 11, 0.14);
}
.tk-dhcp-verdict.is-err {
  color: var(--dh-red);
  background: rgba(244, 63, 94, 0.14);
}
.tk-dhcp-pipe {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 8px;
  margin-bottom: 12px;
}
.tk-dhcp-step {
  background: var(--dh-sub);
  border: 1px solid var(--dh-line);
  border-radius: 6px;
  padding: 8px 9px;
  text-align: center;
  font-size: 11.8px;
  font-weight: 700;
  color: var(--dh-muted);
  transition: all 0.18s ease;
}
.tk-dhcp-step.is-active {
  border-color: var(--dh-blue);
  color: var(--dh-blue);
  transform: translateY(-1px);
}
.tk-dhcp-step.is-ok {
  border-color: var(--dh-green);
  color: var(--dh-green);
}
.tk-dhcp-step.is-warn {
  border-color: var(--dh-amber);
  color: var(--dh-amber);
}
.tk-dhcp-step.is-err {
  border-color: var(--dh-red);
  color: var(--dh-red);
}
.tk-dhcp-grid {
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 12px;
}
.tk-dhcp-box {
  background: var(--dh-panel);
  border: 1px solid var(--dh-border);
  border-radius: 8px;
  padding: 12px;
  min-width: 0;
}
.tk-dhcp-btitle {
  font-size: 12.5px;
  font-weight: 800;
  margin-bottom: 9px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  color: var(--dh-text);
}
.tk-dhcp-btitle small {
  font-family: "JetBrains Mono", Consolas, monospace;
  font-size: 11px;
  color: var(--dh-muted);
}
.tk-dhcp-tbl-wrap {
  width: 100%;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}
.tk-dhcp-tbl {
  width: 100%;
  min-width: 340px;
  border-collapse: collapse;
  font-size: 12px;
}
.tk-dhcp-tbl th, .tk-dhcp-tbl td {
  padding: 7px 8px;
  text-align: left;
  border-bottom: 1px solid var(--dh-line);
}
.tk-dhcp-tbl th {
  color: var(--dh-muted);
  font-weight: 700;
  background: var(--dh-sub);
  white-space: nowrap;
}
.tk-dhcp-tbl td {
  font-family: "JetBrains Mono", Consolas, monospace;
  font-size: 11.5px;
}
.tk-dhcp-tbl td:nth-child(1),
.tk-dhcp-tbl td:nth-child(2) {
  white-space: nowrap;
}
.tk-dhcp-tbl tr.is-hit td {
  color: var(--dh-green);
  font-weight: 800;
}
.tk-dhcp-tbl tr.is-new td {
  color: var(--dh-amber);
  font-weight: 800;
}
.tk-dhcp-log {
  background: var(--dh-sub);
  border: 1px solid var(--dh-line);
  border-radius: 6px;
  padding: 10px 12px;
  font-size: 12.5px;
  line-height: 1.68;
  color: var(--dh-text);
}
.tk-dhcp-log p {
  margin: 0 0 6px 0 !important;
  font-size: 12.5px !important;
  line-height: 1.65 !important;
}
.tk-dhcp-log p:last-child {
  margin-bottom: 0 !important;
}
.tk-dhcp-log code {
  font-family: "JetBrains Mono", Consolas, monospace;
  font-size: 11.5px;
  padding: 1px 5px;
  border-radius: 4px;
  background: var(--dh-code-bg);
  color: var(--dh-blue);
}
@media (max-width: 820px) {
  .tk-dhcp-controls { grid-template-columns: 1fr; }
  .tk-dhcp-pipe { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .tk-dhcp-grid { grid-template-columns: 1fr; }
}
</style>

<section id="tk-dhcp-lab" class="tk-dhcp" aria-label="网线更换与 DHCP 租约分配交互沙盒">
  <div class="tk-dhcp-head">
    <div class="tk-dhcp-title"><span class="tk-dhcp-dot"></span><span>换线与换路由：DHCP 租约分配交互沙盒</span></div>
    <span class="tk-dhcp-tag">RFC 2131 LEASE SIMULATOR</span>
  </div>
  <div class="tk-dhcp-presets">
    <button type="button" class="tk-dhcp-btn is-primary" id="tk-dh-run">▶ 重播握手过程</button>
    <button type="button" class="tk-dhcp-btn" id="tk-dh-p0">1. 台式机换普通网线</button>
    <button type="button" class="tk-dhcp-btn is-current" id="tk-dh-p1">2. 轻薄本换另一条 Type-C 线</button>
    <button type="button" class="tk-dhcp-btn" id="tk-dh-p2">3. 商务本开 MAC 直通换扩展坞</button>
    <button type="button" class="tk-dhcp-btn" id="tk-dh-p3">4. 普通网线插进另一 VLAN 口</button>
    <button type="button" class="tk-dhcp-btn" id="tk-dh-p4">5. 更换新品牌路由器</button>
    <button type="button" class="tk-dhcp-btn" id="tk-dh-p5">6. 插进未接路由的孤立交换机</button>
  </div>
  <div class="tk-dhcp-controls">
    <div class="tk-dhcp-field">
      <span class="tk-dhcp-label">01 终端与网卡形态</span>
      <select id="tk-dh-hw" class="tk-dhcp-select" aria-label="终端与网卡形态">
        <option value="onboard">台式机 / 游戏本（主板板载 RJ45 网卡）</option>
        <option value="typec" selected>现代轻薄本（无网口，依赖 Type-C 芯片线/坞）</option>
        <option value="mapt">商用笔记本（已开启 BIOS MAC 地址直通）</option>
      </select>
    </div>
    <div class="tk-dhcp-field">
      <span class="tk-dhcp-label">02 物理换线动作</span>
      <select id="tk-dh-act" class="tk-dhcp-select" aria-label="物理换线动作">
        <option value="pure">更换普通 RJ45 纯铜双绞线（保留原网口/原扩展坞）</option>
        <option value="newchip" selected>换插另一条 Type-C 芯片网线 / 另一扩展坞</option>
      </select>
    </div>
    <div class="tk-dhcp-field">
      <span class="tk-dhcp-label">03 上联网络与路由器环境</span>
      <select id="tk-dh-net" class="tk-dhcp-select" aria-label="上联网络环境">
        <option value="same" selected>原路由器 · 同网段端口（旧租约有效）</option>
        <option value="vlan">原交换机 · 误插进 VLAN 20 隔离网口</option>
        <option value="expired">原路由器 · 断网数日租约过期且原 IP 被占</option>
        <option value="newrouter">更换全新路由器（默认 192.168.31.0/24）</option>
        <option value="nodhcp">孤立傻瓜交换机 / DHCP 隔绝或严重丢包（无响应）</option>
      </select>
    </div>
  </div>
  <div class="tk-dhcp-summary">
    <div class="tk-dhcp-kv">
      <span>换线前：<b id="tk-dh-old">A0:CE:C8:11:22:33 → 192.168.1.105</b></span>
      <span>换线后上报：<b id="tk-dh-new">A0:CE:C8:99:88:77 → 192.168.1.106</b></span>
    </div>
    <span class="tk-dhcp-verdict is-changed" id="tk-dh-badge">内网 IP 发生改变（新网卡芯片入网）</span>
  </div>
  <div class="tk-dhcp-pipe" id="tk-dh-pipe">
    <div class="tk-dhcp-step is-warn">① 新 USB 网卡芯片枚举</div>
    <div class="tk-dhcp-step is-warn">② 广播 DHCPDISCOVER</div>
    <div class="tk-dhcp-step is-warn">③ 收到 DHCPOFFER (.106)</div>
    <div class="tk-dhcp-step is-warn">④ REQUEST → ACK 落账</div>
  </div>
  <div class="tk-dhcp-grid">
    <div class="tk-dhcp-box">
      <div class="tk-dhcp-btitle">
        <span>路由器 DHCP 租约账本（Lease Table）</span>
        <small id="tk-dh-pool">LAN: 192.168.1.1/24</small>
      </div>
      <div class="tk-dhcp-tbl-wrap">
        <table class="tk-dhcp-tbl">
          <thead>
            <tr>
              <th>客户端标识 / MAC</th>
              <th>分配 IP</th>
              <th>租约状态</th>
            </tr>
          </thead>
          <tbody id="tk-dh-tbody">
            <tr>
              <td>A0:CE:C8:11:22:33</td>
              <td>192.168.1.105</td>
              <td>原网卡租约保留（尚未过期）</td>
            </tr>
            <tr class="is-new">
              <td>A0:CE:C8:99:88:77</td>
              <td>192.168.1.106</td>
              <td>★ 新芯片线首次分配</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
    <div class="tk-dhcp-box">
      <div class="tk-dhcp-btitle">
        <span>底层归因与排障解读</span>
        <small id="tk-dh-mode">INIT → DORA</small>
      </div>
      <div class="tk-dhcp-log" id="tk-dh-log">
        <p><strong>硬件层真相：</strong>换插了内置独立 USB 网卡芯片的 Type-C 转接线/扩展坞，系统枚举出全新外置网卡，上报的物理 MAC 从 <code>A0:CE:C8:11:22:33</code> 变为 <code>A0:CE:C8:99:88:77</code>。</p>
        <p><strong>账本核验结果：</strong>路由器在租约表里找不到这串新 MAC，且原地址 <code>192.168.1.105</code> 仍在有效期内归旧网卡持有，因此按全新设备走完整 <code>DORA</code> 下发 <code>192.168.1.106</code>。</p>
      </div>
    </div>
  </div>
</section>

<script>
(function () {
  var root = document.getElementById('tk-dhcp-lab');
  if (!root || root.dataset.ready === '1') return;
  root.dataset.ready = '1';

  var elHw = document.getElementById('tk-dh-hw');
  var elAct = document.getElementById('tk-dh-act');
  var elNet = document.getElementById('tk-dh-net');
  var elOld = document.getElementById('tk-dh-old');
  var elNew = document.getElementById('tk-dh-new');
  var elBadge = document.getElementById('tk-dh-badge');
  var elPool = document.getElementById('tk-dh-pool');
  var elMode = document.getElementById('tk-dh-mode');
  var elTbody = document.getElementById('tk-dh-tbody');
  var elLog = document.getElementById('tk-dh-log');
  var stepEls = Array.prototype.slice.call(root.querySelectorAll('#tk-dh-pipe .tk-dhcp-step'));
  var presetBtns = [
    document.getElementById('tk-dh-p0'),
    document.getElementById('tk-dh-p1'),
    document.getElementById('tk-dh-p2'),
    document.getElementById('tk-dh-p3'),
    document.getElementById('tk-dh-p4'),
    document.getElementById('tk-dh-p5')
  ];
  var timers = [];

  function clearTimers() {
    while (timers.length) clearTimeout(timers.pop());
  }

  function appendFormattedText(parent, text) {
    var parts = text.split(/(`[^`]+`)/g);
    parts.forEach(function (part) {
      if (part.length >= 2 && part.charAt(0) === '`' && part.charAt(part.length - 1) === '`') {
        var code = document.createElement('code');
        code.textContent = part.slice(1, -1);
        parent.appendChild(code);
      } else if (part) {
        parent.appendChild(document.createTextNode(part));
      }
    });
  }

  function compute() {
    var hw = elHw.value;
    var act = elAct.value;
    var net = elNet.value;

    /* 阶段一：正交判定硬件连接、MAC 变化与客户端初始状态 */
    var oldMac = hw === 'onboard' ? '00:E0:4C:68:0A:11' : (hw === 'mapt' ? '54:EE:75:30:40:50' : 'A0:CE:C8:11:22:33');
    var oldIp = hw === 'typec' ? '192.168.1.105' : '192.168.1.102';
    var macChanged = false;
    var isMaptSwap = false;
    var newMac = oldMac;
    var hwDesc = '';

    if (act === 'newchip') {
      if (hw === 'mapt') {
        macChanged = false;
        isMaptSwap = true;
        newMac = oldMac;
        hwDesc = '虽然换插了另一台兼容扩展坞，但商用本 BIOS 开启了 MAC 直通，驱动仍以机身专属直通 MAC 覆盖扩展坞芯片';
      } else if (hw === 'onboard') {
        macChanged = true;
        newMac = 'A0:CE:C8:99:88:77';
        hwDesc = '从主板 RJ45 口改插到了内置独立芯片的 Type-C 转接线/扩展坞，系统枚举出全新外置网卡';
      } else {
        macChanged = true;
        newMac = 'A0:CE:C8:99:88:77';
        hwDesc = '换插了另一条内置独立 USB 网卡芯片的 Type-C 转接线/扩展坞，系统枚举出全新外置网卡';
      }
    } else {
      macChanged = false;
      newMac = oldMac;
      if (hw === 'onboard') {
        hwDesc = '主板板载 RJ45 网卡未变，仅替换了 L1 普通纯铜双绞线';
      } else if (hw === 'mapt') {
        hwDesc = '保留原扩展坞未拔出，仅更换其 RJ45 侧的普通纯铜双绞线，上报直通 MAC 不变';
      } else {
        hwDesc = '保留原 Type-C 扩展坞未拔出（内置芯片未变），仅更换其 RJ45 侧的普通纯铜双绞线';
      }
    }

    /* 阶段二：叠加网络与路由器状态，联合生成协议路径、账本与解读 */
    var newIp = oldIp;
    var verdictCls = 'is-same';
    var verdictText = '内网 IP 保持不变';
    var stepTone = 'is-ok';
    var poolText = 'LAN: 192.168.1.1/24';
    var modeText = 'INIT-REBOOT → ACK';
    var steps = [];
    var rows = [];
    var logs = [];

    if (net === 'nodhcp') {
      newIp = '169.254.84.19';
      verdictCls = 'is-err';
      verdictText = '无法联网（回退 169.254 APIPA 地址）';
      stepTone = 'is-err';
      poolText = '未检测到可用 DHCP Server';
      modeText = 'RFC 3927 APIPA';
      steps = [
        macChanged ? '① 新芯片枚举且载波亮起' : (isMaptSwap ? '① 直通 MAC 接管新坞且亮灯' : '① 物理网口载波亮起 (Link Up)'),
        '② 连续广播 DHCPDISCOVER',
        '③ 超时未收到任何 OFFER',
        '④ 自拟 169.254.84.19/16'
      ];
      rows = [
        { cls: '', mac: '（无服务器响应）', ip: '—', state: '上联链路未通达可用 DHCP 服务' }
      ];
      logs = [
        ['故障定位：', hwDesc + '。物理口虽正常 Link Up，但广播出去的 `DHCPDISCOVER` 石沉大海（常见于孤立交换机、路由器 DHCP 关闭/地址池耗尽、VLAN 隔离或严重丢包线缆）。'],
        ['系统兜底：', '操作系统按 `RFC 3927` 自动生成 `169.254.x.x` 链路本地地址，无默认网关，无法访问外网。']
      ];
    } else if (net === 'newrouter') {
      newIp = '192.168.31.100';
      verdictCls = 'is-changed';
      verdictText = macChanged ? '内网 IP 改变（新网卡芯片 + 更换新路由器）' : '内网 IP 改变（更换路由器管家）';
      stepTone = 'is-warn';
      poolText = '新路由 LAN: 192.168.31.1/24';
      if (macChanged) {
        modeText = 'INIT → DORA';
        steps = [
          '① 枚举新芯片网卡接入新路由',
          '② 新网卡首次广播 DISCOVER',
          '③ 新路由空白账本提议 .31.100',
          '④ REQUEST → ACK 写入新账本'
        ];
      } else {
        modeText = isMaptSwap ? 'INIT / NAK → DORA' : 'DHCPNAK → DORA';
        steps = [
          isMaptSwap ? '① 直通 MAC 接入新路由 LAN 口' : '① 原网卡接入新路由 LAN 口',
          isMaptSwap ? '② 新路由查无旧账且网段不符' : '② 请求旧网段遭拒或超时',
          '③ 重发 DISCOVER 获配 .31.100',
          '④ REQUEST → ACK 写入新账本'
        ];
      }
      rows = [
        { cls: 'is-new', mac: newMac, ip: newIp, state: '★ 新路由器空白账本首号分配' }
      ];
      logs = [
        ['硬件与网段变化：', hwDesc + (macChanged ? '，上报 MAC 已变为 `' + newMac + '`' : '，上报 MAC 仍为 `' + newMac + '`') + '；同时新路由器默认采用 `192.168.31.0/24` 子网且租约账本完全空白。'],
        ['固化建议：', '若有 NAS 或本地服务，只需将新路由 LAN 口改回 `192.168.1.1` 并在后台添加 IP-MAC 静态保留即可恢复原地址' + (macChanged ? '（注意换用新芯片线后需按新 MAC 重新绑定）' : '') + '。']
      ];
    } else if (net === 'vlan') {
      newIp = '192.168.20.101';
      verdictCls = 'is-changed';
      verdictText = macChanged ? '内网 IP 改变（新芯片网卡 + 跨入 VLAN 20）' : '内网 IP 改变（跨入 VLAN 20 新子网）';
      stepTone = 'is-warn';
      poolText = 'VLAN 20: 192.168.20.1/24';
      if (macChanged) {
        modeText = 'INIT → DORA';
        steps = [
          '① 枚举新网卡并接入 VLAN 20',
          '② 无旧缓存，直接发 DISCOVER',
          '③ VLAN 20 网关提议 .20.101',
          '④ REQUEST → ACK 落入新子网'
        ];
      } else {
        modeText = isMaptSwap ? 'INIT / NAK → DORA' : 'DHCPNAK → DORA';
        steps = [
          isMaptSwap ? '① 直通 MAC 新坞接入 VLAN 20' : '① 原网卡插入 VLAN 20 网口',
          isMaptSwap ? '② 新适配器寻址或旧网段遭 NAK' : '② 请求旧网段 IP 收到 DHCPNAK',
          isMaptSwap ? '③ 在 VLAN 20 发起完整 DORA' : '③ 退回 INIT 重发 DISCOVER',
          '④ 获配新网段 192.168.20.101'
        ];
      }
      rows = [
        { cls: 'is-new', mac: newMac, ip: newIp, state: '★ VLAN 20 地址池下发' }
      ];
      logs = [
        ['硬件与广播域切换：', hwDesc + (macChanged ? '，上报 MAC 已变为 `' + newMac + '`；同时' : '，上报 MAC（`' + newMac + '`）虽未改变，但') + '换插的面板端口属于独立的 `VLAN 20` 子网（`192.168.20.0/24`）。'],
        ['协议路径解读：', macChanged
          ? '新枚举的 USB 网卡本地并无旧租约记录，系统直接以 `INIT` 状态在 `VLAN 20` 内发起完整 `DORA`，获配新网段地址 `192.168.20.101`。'
          : (isMaptSwap
              ? '虽然上报的直通 MAC 未变，但换插新扩展坞常被系统识别为新适配器实例直接从 `INIT` 发起 `DORA`（若沿用旧缓存请求 `192.168.1.x` 也会被 `VLAN 20` 网关以 `DHCPNAK` 打回），最终获配 `192.168.20.101`。'
              : '客户端尝试沿用原 `192.168.1.x` 地址时，`VLAN 20` 网关判定子网不符，立即回复 `DHCPNAK` 打回重走 `DORA`，最终下发 `192.168.20.101`。')]
      ];
    } else if (net === 'expired') {
      newIp = '192.168.1.118';
      verdictCls = 'is-changed';
      stepTone = 'is-warn';
      if (macChanged) {
        verdictText = '内网 IP 改变（新网卡入网且旧号已过期被占）';
        modeText = 'INIT → DORA';
        steps = [
          '① 离线多日后枚举新芯片网卡',
          '② 陌生 MAC 广播 DHCPDISCOVER',
          '③ 原号已被他机占用，提议 .118',
          '④ REQUEST → ACK 落账新号'
        ];
        rows = [
          { cls: '', mac: 'DC:A6:32:77:88:99', ip: oldIp, state: '旧线租约已过期，已被他机抢占' },
          { cls: 'is-new', mac: newMac, ip: newIp, state: '★ 新芯片网卡分配空闲新号' }
        ];
        logs = [
          ['双重变化叠加：', hwDesc + '，上报 MAC 变为 `' + newMac + '`；与此同时，原网卡（`' + oldMac + '`）的旧租约也已过期，原地址 `' + oldIp + '` 已被局域网其他设备领走。'],
          ['账本核验结果：', '面对这串全新的 MAC，路由器按全新入网设备走完整 `DORA`，从剩余空闲地址池中分配了 `192.168.1.118`。']
        ];
      } else {
        verdictText = '内网 IP 改变（旧租期耗尽且原号被占）';
        modeText = 'INIT → DORA';
        steps = [
          isMaptSwap ? '① 直通 MAC 离线超期，本地租约失效' : '① 离线超期，本地租约已失效',
          '② 直接进入 INIT 广播 DISCOVER',
          '③ 旧号已被他机占用，提议 .118',
          '④ REQUEST → ACK 落账新号'
        ];
        rows = [
          { cls: '', mac: 'DC:A6:32:77:88:99', ip: oldIp, state: '原租约已过期，已被他机抢占' },
          { cls: 'is-new', mac: newMac, ip: newIp, state: '★ 旧号已失，改派新空闲号' }
        ];
        logs = [
          ['租期与地址池竞争：', hwDesc + '，上报 MAC（`' + newMac + '`）并未改变；但因设备离线已超过租期且地址池紧张，原 `' + oldIp + '` 已被其他新入网设备抢占。'],
          ['协议路径解读：', '按 `RFC 2131`，客户端本地已判定旧租约失效，不会走 `INIT-REBOOT`（也不会触发 `DHCPNAK`），而是直接从 `INIT` 状态广播 `DHCPDISCOVER`（部分系统会在 `Option 50` 附带旧 IP 作为偏好建议）；路由器发现原号被占后，直接通过 `DHCPOFFER` 下发空闲地址 `192.168.1.118`。']
        ];
      }
    } else if (macChanged) {
      newIp = '192.168.1.106';
      verdictCls = 'is-changed';
      verdictText = '内网 IP 发生改变（新网卡芯片入网）';
      stepTone = 'is-warn';
      modeText = 'INIT → DORA';
      steps = [
        '① 新 USB 网卡芯片枚举',
        '② 广播 DHCPDISCOVER',
        '③ 收到 DHCPOFFER (.106)',
        '④ REQUEST → ACK 落账'
      ];
      rows = [
        { cls: '', mac: oldMac, ip: oldIp, state: '原网卡租约保留（尚未过期）' },
        { cls: 'is-new', mac: newMac, ip: newIp, state: '★ 新芯片线首次分配' }
      ];
      logs = [
        ['硬件层真相：', hwDesc + '，上报的物理 MAC 从 `' + oldMac + '` 变为 `' + newMac + '`。'],
        ['账本核验结果：', '路由器在租约表里找不到这串新 MAC，且原地址 `' + oldIp + '` 仍在有效期内归旧网卡持有，因此按全新设备走完整 `DORA` 分配了 `' + newIp + '`。']
      ];
    } else {
      newIp = oldIp;
      verdictCls = 'is-same';
      verdictText = isMaptSwap
        ? '内网 IP 保持不变（BIOS MAC 直通生效）'
        : '内网 IP 保持不变（命中有效租约）';
      stepTone = 'is-ok';
      modeText = isMaptSwap ? 'MAPT → 命中原租约 ACK' : 'INIT-REBOOT → ACK';
      steps = isMaptSwap
        ? [
            '① 直通 MAC 覆盖新扩展坞',
            '② 携原直通 MAC 向路由寻址',
            '③ 路由器查账本命中有效记录',
            '④ 回复 DHCPACK 续用原地址'
          ]
        : [
            '① 更换 L1 纯铜线，网卡芯片未变',
            '② 广播 DHCPREQUEST 续用原号',
            '③ 路由器查账本命中有效记录',
            '④ 毫秒级回 DHCPACK 维持原号'
          ];
      rows = [
        { cls: 'is-hit', mac: newMac, ip: newIp, state: '✓ 命中有效租约 · 刷新倒计时' }
      ];
      if (isMaptSwap) {
        logs = [
          ['企业直通黑科技：', hwDesc + '（`' + newMac + '`）。'],
          ['账本无缝续接：', '路由器查账本发现依然是老熟人 MAC 且原租约有效，直接下发原地址 `' + newIp + '`，跨工位移动办公零感知。']
        ];
      } else {
        logs = [
          ['L1 无源介质替换：', hwDesc + '，参与通信的依然是原网卡（`' + newMac + '`）。'],
          ['快速核验放行：', '客户端进入 `INIT-REBOOT` 状态直接请求续用 `' + newIp + '`，路由器核对租约账本命中有效记录，毫秒级回 `DHCPACK` 维持原 IP 不变。']
        ];
      }
    }

    return {
      oldStr: oldMac + ' → ' + oldIp,
      newStr: newMac + ' → ' + newIp,
      verdictCls: verdictCls,
      verdictText: verdictText,
      stepTone: stepTone,
      poolText: poolText,
      modeText: modeText,
      steps: steps,
      rows: rows,
      logs: logs
    };
  }

  function render(state, animate) {
    clearTimers();
    elOld.textContent = state.oldStr;
    elNew.textContent = state.newStr;
    elBadge.className = 'tk-dhcp-verdict ' + state.verdictCls;
    elBadge.textContent = state.verdictText;
    elPool.textContent = state.poolText;
    elMode.textContent = state.modeText;

    stepEls.forEach(function (el, i) {
      el.textContent = state.steps[i] || '';
      el.className = 'tk-dhcp-step';
    });

    function paintDetails() {
      while (elTbody.firstChild) elTbody.removeChild(elTbody.firstChild);
      state.rows.forEach(function (r) {
        var tr = document.createElement('tr');
        if (r.cls) tr.className = r.cls;
        [r.mac, r.ip, r.state].forEach(function (txt) {
          var td = document.createElement('td');
          td.textContent = txt;
          tr.appendChild(td);
        });
        elTbody.appendChild(tr);
      });

      while (elLog.firstChild) elLog.removeChild(elLog.firstChild);
      state.logs.forEach(function (pair) {
        var p = document.createElement('p');
        var st = document.createElement('strong');
        st.textContent = pair[0];
        p.appendChild(st);
        appendFormattedText(p, pair[1]);
        elLog.appendChild(p);
      });
    }

    if (!animate) {
      stepEls.forEach(function (el) { el.classList.add(state.stepTone); });
      paintDetails();
      return;
    }

    stepEls.forEach(function (el, idx) {
      timers.push(setTimeout(function () {
        if (idx > 0) {
          stepEls[idx - 1].classList.remove('is-active');
          stepEls[idx - 1].classList.add(state.stepTone);
        }
        el.classList.add('is-active');
        if (idx === stepEls.length - 1) {
          paintDetails();
          timers.push(setTimeout(function () {
            el.classList.remove('is-active');
            el.classList.add(state.stepTone);
          }, 180));
        }
      }, idx * 120));
    });
  }

  function markPreset(idx) {
    presetBtns.forEach(function (b, i) {
      if (!b) return;
      if (i === idx) b.classList.add('is-current');
      else b.classList.remove('is-current');
    });
  }

  function applyPreset(idx, hw, act, net) {
    markPreset(idx);
    elHw.value = hw;
    elAct.value = act;
    elNet.value = net;
    render(compute(), true);
  }

  document.getElementById('tk-dh-run').addEventListener('click', function () {
    render(compute(), true);
  });
  presetBtns[0].addEventListener('click', function () { applyPreset(0, 'onboard', 'pure', 'same'); });
  presetBtns[1].addEventListener('click', function () { applyPreset(1, 'typec', 'newchip', 'same'); });
  presetBtns[2].addEventListener('click', function () { applyPreset(2, 'mapt', 'newchip', 'same'); });
  presetBtns[3].addEventListener('click', function () { applyPreset(3, 'onboard', 'pure', 'vlan'); });
  presetBtns[4].addEventListener('click', function () { applyPreset(4, 'onboard', 'pure', 'newrouter'); });
  presetBtns[5].addEventListener('click', function () { applyPreset(5, 'onboard', 'pure', 'nodhcp'); });

  [elHw, elAct, elNet].forEach(function (sel) {
    sel.addEventListener('change', function () {
      markPreset(-1);
      render(compute(), true);
    });
  });

  render(compute(), false);
})();
</script>

---

## 六、1 分钟上机实证：一眼看穿你的网口真身与 DHCP 租期

不用拆开网线外壳，你现在就可以打开系统终端，用两行自带命令亲眼核实自己电脑的有线网口究竟是“主板板载芯片”还是“外接线缆芯片”，并查看当前租约的精确到期时刻：

### 1. Windows 10 / 11（CMD / PowerShell）

按下 `Win + R` 输入 `cmd`（或打开 Windows Terminal / PowerShell）回车，执行：

```cmd
ipconfig /all
```

在输出的有线以太网适配器段落中，重点核对以下四行：

* **描述 (Description)**：
    * 若带有 **`USB`** 字样（如 `Realtek USB GbE Family Controller`、`ASIX AX88179 USB 3.0 to Gigabit Ethernet`），一锤定音说明**网卡芯片藏在外部 Type-C 转接线或扩展坞里**，换线就会换一串物理地址；
    * 若显示 `Realtek PCIe GbE Family Controller` 或 `Intel(R) Ethernet Connection I219-V` 等，常见为主板板载有线网卡；但需注意一个小盲区——**雷电（Thunderbolt / USB4）扩展坞内置的 PCIe 网卡（如 `Intel I225`）描述里同样不含 `USB` 字样**。最绝对的判别法是**拔下扩展坞或转接线再看一次 `ipconfig /all`**：只要该适配器条目随之消失，MAC 就长在外部配件上。
* **物理地址 (Physical Address)**：当前向路由器亮出的 6 字节 MAC 地址。
* **DHCP 服务器 (DHCP Server)**：给你发号的路由器管家地址（如 `192.168.1.1`）。
* **获得租约的时间 / 租约过期的时间**：精确到秒的租约起止账期（过半即自动触发 `T1` 静默续租）。

若换插了不同 VLAN 的网口或排障完 `169.254.x.x` 故障后希望立即重拿地址，可手动释放并重新申请租约（注意 **CMD 与 PowerShell 的命令连接符不同**，且推荐指定网卡名避免把正在使用的 Wi-Fi 一并释放）：

```cmd
:: 命令提示符 (CMD) 写法（用 & 顺序拼接）
ipconfig /release "以太网" & ipconfig /renew "以太网"
```

```powershell
# PowerShell 写法（用 ; 顺序拼接；& 在 PowerShell 中是调用运算符，直接照抄 CMD 会报错）
ipconfig /release "以太网"; ipconfig /renew "以太网"
```

> **适配器名称提示**：使用 Type-C / USB 外置网卡或扩展坞时，Windows 往往会将其编号为 `"以太网 2"`、`"以太网 3"`（英文系统为 `"Ethernet 2"`），请把上方引号中的 `"以太网"` 替换为 `ipconfig /all` 里实际显示的适配器标题名称。
>
> **远程桌面（RDP）操作提醒**：切勿在远程会话中单独执行 `/release` 而不连写 `/renew`；此外，如果此次换口跨入了新 VLAN 或新网段，即使连写成功，只要 `/renew` 分配到了**新 IP**，当前 RDP 会话依然会断开，需要改用新地址重新连接。

### 2. macOS 系统

打开「终端（Terminal）」，依次运行以下命令：

```bash
# 1. 列出所有物理网络硬件端口，一眼区分内置网口与 USB/雷电扩展坞网卡（记下对应的 Device 名如 en5）
networksetup -listallhardwareports

# 2. 直接透视路由器最近一次发给该网口的原始 DHCPACK 报文内容（将 en5 替换为实际设备名）
ipconfig getpacket en5

# 3. 若换插网口或排障后需手动重新向路由器触发 DHCP 申请（需管理员密码）
sudo ipconfig set en5 DHCP
```

`ipconfig getpacket` 是 macOS 内置的排障利器，无需抓包工具即可原样打印路由器回传的 `yiaddr`（分配的 IP）、`chaddr`（网卡 MAC）、`server_identifier`（DHCP 服务器）以及十六进制 `lease_time`（例如 `0x15180` 换算为十进制即 `86400` 秒 = 24 小时）。

### 3. Linux 系统（Ubuntu / Debian / RHEL 等）

打开终端运行：

```bash
# 1. 查看各网卡 IPv4 地址、是否由 DHCP 动态分配（dynamic 标记）及剩余有效秒数（valid_lft）
ip -4 addr show

# 2. 查看有线网卡芯片型号：USB 转接线/扩展坞查 USB 总线，板载网卡及雷电/USB4 PCIe 扩展坞查 PCIe 总线
lsusb
lspci | grep -iE 'eth|net'

# 3. 若换口或排障后需手动重新触发 DHCP 续约/重领（按系统网络管理器二选一）
# NetworkManager（桌面版 / RHEL / Fedora 常见）：先查连接名，再重新激活连接以完整重领租约
nmcli connection show
sudo nmcli connection up "<连接名>"

# systemd-networkd（Ubuntu Server 常见，将 eth0 替换为实际接口名）
sudo networkctl renew eth0
```

在 `ip -4 addr show` 输出中，`inet 192.168.1.102/24 brd ... scope global dynamic` 下方的 `valid_lft 82410sec` 就是内核正在实时倒计时的当前 DHCP 租约剩余秒数。

> **SSH 远程操作提醒**：通过 SSH 远程管理 Linux 主机时，若换口或重领后网卡拿到了**新 IP**，当前 SSH 会话同样会断开，需改用新地址重连；在纯本地终端排障时，若网卡此前因接入无 DHCP 的孤立口而处于失败/未激活状态，相比仅对已激活设备热重载配置的 `nmcli device reapply`，直接执行 `sudo nmcli connection up "<连接名>"`（或先 `sudo nmcli device disconnect eth0 && sudo nmcli device connect eth0`）能更稳妥地重新走完完整 DHCP 流程。

---

## 参考规范与延伸阅读

* **DHCPv4 核心协议与配置选项**：[RFC 2131 — Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131.html)、[RFC 2132 — DHCP Options and BOOTP Vendor Extensions（含 Option 12 主机名、Option 50 请求地址与 Option 61 客户端标识符）](https://www.rfc-editor.org/rfc/rfc2132.html)
* **客户端标识与地址冲突防护**：[RFC 4361 — Node-specific Client Identifiers for DHCPv4](https://www.rfc-editor.org/rfc/rfc4361.html)、[RFC 5227 — IPv4 Address Conflict Detection](https://www.rfc-editor.org/rfc/rfc5227.html)、[RFC 3927 — Dynamic Configuration of IPv4 Link-Local Addresses (`169.254.0.0/16`)](https://www.rfc-editor.org/rfc/rfc3927.html)
* **地址空间划分与 IPv6 自动寻址**：[RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918.html)、[RFC 6598 — Shared Address Space (CGNAT)](https://www.rfc-editor.org/rfc/rfc6598.html)、[RFC 4862 — IPv6 Stateless Address Autoconfiguration (SLAAC)](https://www.rfc-editor.org/rfc/rfc4862.html)、[RFC 7217 — A Method for Generating Semantically Opaque Interface Identifiers with IPv6 Stateless Address Autoconfiguration (SLAAC)](https://www.rfc-editor.org/rfc/rfc7217.html)、[RFC 8415 — Dynamic Host Configuration Protocol for IPv6 (DHCPv6)](https://www.rfc-editor.org/rfc/rfc8415.html)