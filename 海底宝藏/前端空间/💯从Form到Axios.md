# 💯从Form到Axios

**理清前端网络请求只需记住一句话：AJAX 是“无刷新异步通信”的思想，`XHR` 和 `Fetch` 是浏览器原生实现，`Axios` 则是面向工程化的第三方封装库。**

---

## 一、四个时代：从“填表员”到“现代特工”

| 阶段 | 时间 | 核心技术 | 体验类比 | 一句话特征 |
| --- | --- | --- | --- | --- |
| **上古时代** | 1990s | HTML `<form>` | 走路送信 | 同步提交，每次请求都要整页白屏刷新 |
| **启蒙时代** | 2005 年左右 | 原生 `XHR`（AJAX 诞生） | 骑马送信 | 首次实现后台异步通信，但 API 繁琐、易陷回调地狱 |
| **现代原生** | 2015 年至今 | 原生 `Fetch` | 自动挡汽车 | 浏览器与 Node.js 原生内置，基于 `Promise`，写法简洁 |
| **工程化外挂** | 现代开发 | `Axios`（第三方库） | 带管家的劳斯莱斯 | 基于 XHR/Fetch 封装，开箱提供拦截器与自动 JSON 转换 |

### 为什么纯 `<form>` 时代会被淘汰？

在没有 JavaScript 异步请求的年代，登录或提交数据只能老老实实写一个原生 `<form>` 标签：

```html
<form action="/api/users/login" method="POST">
  账号：<input type="text" name="username">
  密码：<input type="password" name="password">
  <button type="submit">登录</button>
</form>
```

这种方式有两个明显痛点：

1. **全局白屏刷新**：点击提交后，浏览器会销毁当前页面，等待后端重新渲染一整份新 HTML 再加载，任何一次操作都会闪白重载。
2. **HTTP 动词受限**：原生 `<form>` 的 `method` 属性在 HTTP 请求层面只支持 `GET` 和 `POST`，不支持 `PUT`、`DELETE` 等 RESTful 动词（这也是不少历史项目习惯把非查询接口统一写成 `POST` 的主要原因之一）。

**AJAX（Asynchronous JavaScript and XML）** 出现后，前端从“每次交表都要重新排队的填表员”，变成了“在后台静默交换情报的特工”：JS 拦截表单默认提交，在后台收发 JSON 数据，全面解锁 `GET`/`POST`/`PUT`/`DELETE`，拿到结果后再局部更新页面，彻底消灭了白屏。

---

## 二、Fetch 与 Axios 核心对比

既然现代环境已经原生内置了优雅的 `Fetch`，为什么大型业务项目仍常选 `Axios`？核心差异在于工程化封装的完整度：

| 对比维度 | Fetch（现代原生 Web API） | Axios（成熟第三方库） |
| --- | --- | --- |
| **安装与依赖** | 运行环境原生内置，零额外体积 | 需 `npm install axios` 引入外部依赖 |
| **JSON 转换** | 需手动 `JSON.stringify` 并调用 `await res.json()` | 自动序列化与反序列化，直接从 `res.data` 取值 |
| **拦截器机制** | 无原生拦截器，需自行编写高阶函数封装 | 原生内置请求/响应拦截器，便于统一鉴权与报错处理 |
| **超时控制** | 现代标准一行搞定：`signal: AbortSignal.timeout(5000)` | 配置直观，直接传入 `timeout: 5000` |
| **HTTP 错误判断** | **易踩坑**：404/500 仍会 resolve，必须手动校验 `res.ok` | **符合直觉**：默认非 2xx 状态码直接 reject，自动进入 `catch` |
| **跨平台支持** | 现代浏览器、Node.js 18+、Bun、Deno 及边缘运行时全量内置 | 同构支持，浏览器走 XHR/Fetch，Node.js 走原生 `http/https` |

### 同场景代码对照（登录请求 + 5 秒超时）

同样向 `/api/users/login` 发送 JSON 数据并设置 5 秒超时，两种写法差异一目了然：

```javascript
// 1. 原生 Fetch：需手动设置请求头、序列化、校验 res.ok 并解析 JSON
const res = await fetch('/api/users/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ username, password }),
  signal: AbortSignal.timeout(5000)
});
if (!res.ok) throw new Error(`HTTP ${res.status}`);
const data = await res.json();

// 2. Axios：自动处理请求头、JSON 转换、超时与非 2xx 异常
const { data } = await axios.post(
  '/api/users/login',
  { username, password },
  { timeout: 5000 }
);
```

---

## 三、辟谣：现代 Fetch 的超时与中断

不少老文章至今仍断言“Fetch 无法直接设置超时”，这属于 **2022 年前的过时认知**。

现代标准（Chrome 103+、Firefox 100+、Safari 16+、Node.js 17.3+）已全量支持原生 `AbortSignal.timeout(ms)`，一行代码即可实现超时中断：

```javascript
try {
  const response = await fetch('/api/user', {
    signal: AbortSignal.timeout(5000) // 超过 5000ms 自动触发超时中断
  });
  if (!response.ok) {
    throw new Error(`请求失败，状态码：${response.status}`);
  }
  const data = await response.json();
} catch (err) {
  if (err.name === 'TimeoutError') {
    console.error('请求超时');
  } else {
    console.error('请求异常：', err.message);
  }
}
```

<details>
<summary>历史兼容写法：早期手动封装 <code>AbortController</code>（老环境备查）</summary>

```javascript
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), 5000);

try {
  const response = await fetch('/api/user', { signal: controller.signal });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  const data = await response.json();
} catch (err) {
  if (err.name === 'AbortError') {
    console.error('请求超时或被手动取消');
  }
} finally {
  clearTimeout(timeoutId); // 必须手动清理定时器，防止内存泄漏
}
```

</details>

---

## 四、技术选型建议

- **优先选 Fetch**：
  - 追求极致轻量、零外部依赖的小型项目或纯静态页面；
  - 编写通用 SDK 或工具函数（避免把第三方库强加给调用方）；
  - Node.js 18+ 脚本、CLI 工具，或 Cloudflare Workers 等边缘运行时（Edge Runtime）。
- **优先选 Axios**：
  - 中大型单页应用（Vue / React / Angular）；
  - 需要统一的请求/响应治理（JWT 无感刷新、401 统一跳转登录、全局防重提交与并发取消）；
  - 需要精确监听文件上传与下载进度的业务场景。