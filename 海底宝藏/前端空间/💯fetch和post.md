# 💯fetch和POST

**`fetch` 和 `POST` 不在同一个维度上。它们不是“二选一”的并列关系，而是“发送工具”与“请求方式”的配合关系。**

打个比方：**`fetch` 像快递公司**，负责把请求从客户端发给服务器；**`POST` 像寄件类型**，用来告诉服务器“我要提交一份新数据”。在实际开发中，你正是**用 `fetch` 去发一个 `POST` 请求**。

从下面的结构示意图可以看到，`method`（请求方式）只是 `fetch` 配置对象里的一个参数，`POST` 就是填在这个位置的值之一，再配合 `headers`（请求头）和 `body`（请求体）把数据发出去：

```text
fetch(url, options)                       // 发送工具（快递公司）
├── url: 'https://api.example.com/users'  // 请求地址（收件地址）
└── options                               // 配置对象
    ├── method: 'POST'                    // 请求方式（寄件类型，不写默认为 'GET'）
    ├── headers: { 'Content-Type': ... }  // 请求头（包裹标签，说明数据格式）
    └── body: JSON.stringify(...)         // 请求体（实际寄送的数据）
```

## 核心区别一览

| 对比维度 | `fetch` | `POST` |
| --- | --- | --- |
| **本质** | JavaScript 原生网络请求接口（Fetch API，浏览器与 Node.js 18+、Deno、Bun 等运行时均已内置） | HTTP 协议中的一种请求方法（HTTP Method） |
| **所属层级** | 代码执行层（程序调用的 JS 函数） | 网络协议层（HTTP 请求报文里的动作声明） |
| **核心作用** | 发起网络请求并接收服务器响应 | 声明本次请求的意图是“向服务器提交或创建数据” |
| **常见同类** | `XMLHttpRequest`、`axios`、`jQuery.ajax` | `GET`、`PUT`、`PATCH`、`DELETE` |
| **两者关系** | 载体 / 工具（默认发送 `GET` 请求） | `fetch` 配置中 `method` 的可选值之一 |

## 代码里它们怎么配合？

如果不写任何配置，`fetch` **默认发起的是 `GET` 请求**（只获取数据）：

```javascript
// 用 fetch 发起默认的 GET 请求
fetch('https://api.example.com/users')
  .then(res => {
    if (!res.ok) throw new Error(`HTTP 错误，状态码：${res.status}`);
    return res.json();
  })
  .then(data => console.log(data))
  .catch(err => console.error('请求失败：', err));
```

如果要提交表单或创建数据，就需要在 `fetch` 的第二个参数里显式把 `method` 指定为 `POST`，并把数据放进 `body`：

```javascript
// 用 fetch 发起 POST 请求
fetch('https://api.example.com/users', {
  method: 'POST',                               // 指定请求方式为 POST
  headers: {
    'Content-Type': 'application/json'          // 告诉服务器发送的是 JSON
  },
  body: JSON.stringify({ name: '张三', age: 25 }) // 要提交的具体数据
})
  .then(res => {
    if (!res.ok) throw new Error(`HTTP 错误，状态码：${res.status}`);
    return res.json();
  })
  .then(data => console.log(data))
  .catch(err => console.error('请求失败：', err));
```

> **提示：** `fetch` 只有在网络断开等底层故障时才会直接触发 `.catch()`；服务器返回 `404`、`500` 等错误状态码时，Promise 依然会进入 `.then()`，因此通常需要手动检查 `res.ok`。

## 两种容易混淆的延伸情况

很多人把 `fetch` 和 `POST` 放在一起比较，通常是因为下面两种联想：

- **如果你其实是想问 `GET` 和 `POST` 的区别：** 因为英文 *fetch* 本意是“取回”，且 `fetch(url)` 默认发的就是 `GET` 请求，两者很容易混为一谈。
  - `GET` 用于**查询数据**：参数拼在 URL 后面、一般不带请求体（在 `fetch` 中给 `GET` 强行传 `body` 会直接抛出 `TypeError`）、容易被浏览器缓存。
  - `POST` 用于**提交数据**：参数放在 `body` 请求体里、默认不缓存，适合传输较大数据，也不会把参数直接暴露在 URL、浏览器历史记录和常规访问日志中。（注意：`POST` 本身并不加密，涉及密码等敏感数据时，传输安全依然依赖 **HTTPS**。）
- **如果你是在对比原生 `fetch()` 和 `axios.post()` / `$.post()`：** 后两者是第三方库（Axios、jQuery）专门为 `POST` 请求封装的快捷方法，省去了手动写 `method: 'POST'`、手动 `JSON.stringify()` 以及像上面那样手动判断 `res.ok`（处理非 2xx 状态码）的步骤，底层完成的依然是发送 HTTP `POST` 请求这件事。