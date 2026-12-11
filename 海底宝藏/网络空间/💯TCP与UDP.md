# 💯TCP与UDP

TCP 与 UDP 是计算机网络中最核心的两个传输层协议。为了理清它们与物理介质、IP 地址及应用层协议之间的关系，需要将这些概念放在网络分层的“上下级”框架中来理解。

## 核心概念与协议分层

### 所属学科与协议层级

TCP 和 UDP 属于**计算机网络（Computer Networking）**这门学科。具体来说，它们是网络通信标准中的**传输层（Transport Layer）**核心协议。

### 与网线的关系：必须插网线吗？

**TCP 和 UDP 并非网线协议，也完全不依赖网线。**

网线仅仅是底层数据传输的“物理媒介”之一。TCP 和 UDP 可以运行在网线、光纤、Wi-Fi、5G 蜂窝网络等不同链路上。不过仅有物理链路还不够（例如两台设备仅做了普通蓝牙配对），通信前提是两台设备之间**能够通过 IP 互通**；对于下文示例中的局域网传输程序，通信双方还需要连接在同一个局域网内。

### 与 HTTPS 的关系

HTTPS 与 TCP/UDP 之间是典型的分层协作关系。可以把整个网络传输过程类比为一个**庞大的跨国物流系统**：

| **网络分层** | **扮演的角色** | **代表事物** | **作用** |
| ----- | ----- | ----- | ----- |
| **物理层/链路层** | **基础设施（马路、航道）** | 网线、Wi-Fi、光纤 | 提供电信号或光信号传输的物理通道。 |
| **网络层** | **导航系统** | IP 地址 | 决定数据包从 A 主机如何经过层层路由器找到 B 主机。 |
| **传输层** | **物流派送员（老干部/莽汉）** | **TCP、UDP** | 负责真正将数据跨网络从 A 搬运到 B。 |
| **应用层** | **包裹里的货物与包装** | **HTTPS**、HTTP、SSH | 决定这些数据具体是网页、文件还是远程指令。 |

**配合过程如下：**

HTTPS 并不是用来替代传输层协议的，而是传输层的“大客户”。HTTPS 的核心作用是**给货物打包并上好密码锁（数据格式化与加密）**。在常见的 HTTP/1.1 和 HTTP/2 连接中，HTTPS 通常运行在 TLS 与 TCP 之上——它把打包好的加密数据交给底层稳重的 TCP（老干部），TCP 顺着网线或 Wi-Fi（马路），根据 IP 地址（导航），按顺序将数据送达。不过到了新一代的 **HTTP/3**，连接改走 **QUIC** 协议，而 QUIC 的数据包封装在 **UDP** 之中；因此看到 `https://` 也不能直接断定底层一定使用了 TCP。

* **TCP 场景：** 例如使用 Spring Boot 编写常规 Web 接口或管理后台（走 HTTP/1.1 或 HTTP/2），最上层暴露给客户端的是 HTTP/HTTPS 协议，底层真正把数据库查询出的 JSON 数据可靠传输给前端的依然是 TCP。
* **UDP 场景：** 反过来，在多人实时竞技游戏（如 FPS 射击游戏）或音视频通话中，角色移动、开火同步这类对延迟极度敏感的操作，底层通常会采用 UDP 这个“莽汉”高速发包，哪怕偶尔丢包也不会阻塞重传，因为画面的实时性大于一切。

简而言之：**网线/Wi-Fi 是修好的路，IP 是导航，TCP/UDP 是路上跑的物流车，而 HTTPS 只是车厢里装的带密码锁的集装箱。**

---

## Java 实战对比：UDP 与 TCP

在 Java 网络编程中，这两个协议的核心区别在于**“无连接的数据报（UDP）”**与**“面向连接的字节流（TCP）”**。下面通过一组精简的 Java SE 代码，模拟局域网文件传输工具中常见的完整链路：**先用 UDP 广播发现目标设备并获取 IP，再用 TCP 建立连接可靠地传输文件**。

> 说明：以下示例基于标准 Java SE 编写，可在同一局域网下的两台主机上分别运行，也可在单台机器上开启两个终端进行本地自测。

### 第一阶段：设备发现（UDP 莽汉）

这个阶段的特点是**广撒网、轻量快速**。发送端向局域网发出一次广播，不关心哪些设备离线或未收到，只等待在线的接收端回一句“我在”，从而顺藤摸瓜获取对方的真实 IP 地址。

*(运行顺序：先启动接收端的 `UdpReceiver` 监听端口，再运行发送端的 `UdpSender` 发起广播。)*

#### 1. 发送广播并等待回信（发送端）

发送端向局域网广播寻呼消息，随后守在原地等待接收端回话，并从回包中解析出对方的真实 IP。

```java
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;

public class UdpSender {
    public static void main(String[] args) throws Exception {
        // 创建 UDP Socket，并设置 5 秒超时（防止无人回信时无限阻塞）
        try (DatagramSocket socket = new DatagramSocket()) {
            socket.setBroadcast(true); // 允许发送广播包
            socket.setSoTimeout(5000);

            String msg = "寻找局域网内的接收端设备！";
            byte[] data = msg.getBytes(StandardCharsets.UTF_8);

            // 目标设为受限广播地址，端口设为 8888
            InetAddress destIp = InetAddress.getByName("255.255.255.255");
            DatagramPacket packet = new DatagramPacket(data, data.length, destIp, 8888);

            // 1. 发出广播包（不管对方是否在线，直接发送）
            socket.send(packet);
            System.out.println("UDP 广播已发送，等待接收端回信...");

            // 2. 准备缓冲区，接收对方的回信
            byte[] replyBuffer = new byte[1024];
            DatagramPacket replyPacket = new DatagramPacket(replyBuffer, replyBuffer.length);
            socket.receive(replyPacket);

            String replyMsg = new String(replyPacket.getData(), 0, replyPacket.getLength(), StandardCharsets.UTF_8);
            String receiverIp = replyPacket.getAddress().getHostAddress();
            System.out.println("收到接收端回信：" + replyMsg);
            System.out.println("成功获取接收端 IP：" + receiverIp + "（下一步连接其 9999 端口传输文件）");
        }
    }
}
```

> 提示：若本机安装了 WSL、Docker 或其他虚拟网卡，`255.255.255.255` 广播有时会发往虚拟网卡导致 5 秒超时（`SocketTimeoutException`）。遇到无响应时，可将目标地址替换为当前局域网段广播地址（如 `192.168.1.255`），单机自测时也可直接改为 `127.0.0.1`。

#### 2. 接收广播并回信（接收端）

接收端在后台监听 8888 端口，收到广播后，顺着来信的 IP 与端口回复一条“我在”，将自己的 IP 暴露给发送端。

```java
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.nio.charset.StandardCharsets;

public class UdpReceiver {
    public static void main(String[] args) throws Exception {
        // 在 8888 端口监听广播
        try (DatagramSocket socket = new DatagramSocket(8888)) {
            System.out.println("接收端正在监听 8888 端口，等待广播呼叫...");

            // 1. 准备缓冲区，接收广播包
            byte[] buffer = new byte[1024];
            DatagramPacket packet = new DatagramPacket(buffer, buffer.length);

            // 阻塞等待，直到局域网内有广播消息到达
            socket.receive(packet);

            String receivedMsg = new String(packet.getData(), 0, packet.getLength(), StandardCharsets.UTF_8);
            System.out.println("收到广播：" + receivedMsg);
            System.out.println("呼叫方 IP 是：" + packet.getAddress().getHostAddress());

            // 2. 顺着来信的 IP 和端口回复确认信息
            byte[] replyData = "我在！9999 端口随时可接收文件".getBytes(StandardCharsets.UTF_8);
            DatagramPacket replyPacket = new DatagramPacket(
                    replyData,
                    replyData.length,
                    packet.getAddress(), // 发送端的 IP
                    packet.getPort()     // 发送端发广播时使用的端口
            );
            socket.send(replyPacket);
            System.out.println("已向发送端回复“我在”！");
        }
    }
}
```

### 第二阶段：文件传输（TCP 老干部）

通过上面的 UDP 回信获取接收端 IP 后，即可进入文件传输阶段。这个阶段的特点是**一对一连接、丢包重传、按序交付**：传输途中如果丢包，TCP 会自动重传丢失的数据，并按顺序交给应用程序（当然，如果中途彻底断网且重传超时，TCP 也会报错中断，并不能无视断网硬传）。

同时需要注意一个实战细节：接收端读到流结束（`read() == -1`），只说明发送端正常关闭了输出流，**并不自动等于整个文件都发全了**（例如 100 MB 的文件，发送端只写了 60 MB 就提前关闭输出，接收端照样会读到流结束）。因此在下面的代码里，发送端会先告知文件总大小，接收端核对字节数并成功落盘后，再回复“已收齐”确认回执。

*(运行顺序：先在当前运行目录准备好测试文件 `my_video.mp4`，启动接收端的 `TcpServer` 监听端口，再运行发送端的 `TcpClient` 发起传输。)*

#### 1. 服务端（文件接收端）

接收端在 `9999` 端口监听连接，先读取文件总大小，接收完毕并核对无误后再回复确认。

```java
import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.File;
import java.io.FileOutputStream;
import java.net.ServerSocket;
import java.net.Socket;

public class TcpServer {
    public static void main(String[] args) throws Exception {
        // 使用跨平台相对路径，保存在当前运行目录
        // （若在 Android 等移动端实现，需替换为应用专属存储目录）
        File outputFile = new File("received_video.mp4");

        // 在 9999 端口监听连接
        try (ServerSocket serverSocket = new ServerSocket(9999)) {
            System.out.println("TCP 服务端已启动，等待发送端连接...");

            // 阻塞等待，直到客户端成功建立连接
            try (Socket clientSocket = serverSocket.accept();
                 DataInputStream in = new DataInputStream(clientSocket.getInputStream());
                 DataOutputStream out = new DataOutputStream(clientSocket.getOutputStream())) {

                System.out.println("连接成功！专线已拉起，开始接收数据...");

                // 1. 先读取发送端告知的文件总字节数
                long expectedSize = in.readLong();
                long receivedBytes = 0;

                // 2. 一边读取网络数据，一边写入本地文件
                try (FileOutputStream fileOut = new FileOutputStream(outputFile)) {
                    byte[] buffer = new byte[8192];
                    int len;
                    while ((len = in.read(buffer)) != -1) {
                        fileOut.write(buffer, 0, len);
                        receivedBytes += len;
                    }
                    fileOut.flush();
                }

                // 3. 核对字节数，确认完整落盘后再回复客户端
                if (receivedBytes == expectedSize) {
                    System.out.println("文件接收完毕，已保存至：" + outputFile.getAbsolutePath()
                            + "，共 " + receivedBytes + " 字节！");
                    out.writeUTF("已收齐（共 " + receivedBytes + " 字节）");
                } else {
                    System.out.println("文件不完整！预期 " + expectedSize + " 字节，实收 " + receivedBytes + " 字节");
                    out.writeUTF("文件未收齐，请重传");
                }
                out.flush();
            }
        }
    }
}
```

#### 2. 客户端（文件发送端）

发送端填入第一阶段 `UdpSender` 获取的接收端 IP，先确认本地待发送文件存在并打开文件流，再主动连接其 `9999` 端口，先报文件大小、再传内容，最后等待接收端回复“已收齐”。

```java
import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.File;
import java.io.FileInputStream;
import java.net.Socket;

public class TcpClient {
    public static void main(String[] args) throws Exception {
        // 填入第一阶段 UdpSender 打印出的接收端 IP（单机自测时可填 127.0.0.1）
        String receiverIp = "192.168.1.23";
        // 待发送文件路径（此处使用相对路径，实际运行时可替换为目标文件绝对路径）
        File file = new File("my_video.mp4");

        // 先校验本地文件是否就绪，避免建立空连接后瞬间断开导致服务端抛 EOFException
        if (!file.exists() || !file.isFile()) {
            System.err.println("待发送文件不存在或不是有效文件：" + file.getAbsolutePath());
            return;
        }

        // 先打开本地文件流，确认可读后再根据接收端的 IP 和端口发起 TCP 连接（三次握手）
        try (FileInputStream fileIn = new FileInputStream(file);
             Socket socket = new Socket(receiverIp, 9999);
             DataOutputStream out = new DataOutputStream(socket.getOutputStream());
             DataInputStream in = new DataInputStream(socket.getInputStream())) {

            System.out.println("已连接到接收端，准备发送文件，总大小：" + file.length() + " 字节");

            // 1. 先告知接收端文件总大小
            out.writeLong(file.length());

            // 2. 一边读取本地文件，一边写入网络输出流
            byte[] buffer = new byte[8192];
            int len;
            while ((len = fileIn.read(buffer)) != -1) {
                out.write(buffer, 0, len);
            }
            out.flush();

            // 3. 半关闭输出：通知对方“文件流已发送完毕”，同时保留输入流等待回执
            socket.shutdownOutput();

            // 4. 读取接收端核对字节数后的确认回执
            String reply = in.readUTF();
            System.out.println("收到接收端确认：" + reply);
        }
    }
}
```

### 核心差别总结表

| **特性** | **Java 中的 UDP（DatagramSocket）** | **Java 中的 TCP（Socket / ServerSocket）** |
| ----- | ----- | ----- |
| **连接机制** | 无连接。装进数据包（`DatagramPacket`）直接发送。 | 面向连接。必须通过 `accept()` 和 `new Socket()` 完成握手后才能传输。 |
| **数据形态** | **数据报（Datagram）**：像信件，一封一封独立收发。 | **字节流（Stream）**：像水管，无消息边界，按字节连续收发。 |
| **可靠性** | 不保证可靠交付。丢包不重传，到达顺序可能乱序。 | 可靠字节流。自动重传丢失的数据，并按序交给应用（文件是否传全仍需应用层核对）。 |
| **应用场景** | 局域网设备发现、游戏实时同步、音视频通话、QUIC（HTTP/3）底层承载。 | 大文件传输、常规 Web 接口（HTTP/1.1、HTTP/2）、数据库连接。 |

在 Spring Boot 等 Web 框架中，常规 HTTP/1.1 或 HTTP/2 请求底层的 TCP 读写已由 Tomcat 等 Web 容器封装完毕，开发者无需手动操作 `Socket` 和 `InputStream`，只需通过 `@RestController` 编写上传下载接口即可。但局域网 UDP 广播发现设备的逻辑，通常仍需在后台单独开启线程运行 `DatagramSocket`。

## 参考规范

* [RFC 768《用户数据报协议 (UDP)》](https://www.rfc-editor.org/rfc/rfc768.html)
* [RFC 9293《传输控制协议 (TCP)》](https://www.rfc-editor.org/rfc/rfc9293.html#section-2.2)
* [RFC 9114《HTTP/3》](https://www.rfc-editor.org/rfc/rfc9114.html#section-1.2)