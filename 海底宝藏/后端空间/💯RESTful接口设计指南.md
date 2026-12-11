# 💯RESTful接口设计指南

前后端分离架构中，接口是前端与后端唯一的协作契约。**RESTful** 是一套基于 HTTP 协议标准语义的接口设计风格，核心目标只有一个：**让接口路径可预测、操作意图清晰、前后端配合有章可循**。

本文以一个标准的**图书管理后端服务**为例，完整演示后端如何开放接口、前端如何用原生 `fetch` 对接，以及双方在参数传递、状态码与错误处理上如何逐一配合。

---

## 一、RESTful 的三条核心原则

理解 RESTful 不需要背诵复杂概念，抓住三个正交维度即可：

1. **URL 只表示“资源”（名词复数）：** 路径用来定位数据对象，不出现动词（如用 `/api/v1/books`，不用 `/api/v1/getAllBooks`）。
2. **HTTP 方法表示“动作”（动词）：** 用 `GET`、`POST`、`PUT`、`PATCH`、`DELETE` 表达增删改查意图。
3. **HTTP 状态码表示“结果”：** 直接使用标准状态码区分成功、创建、无内容、参数错误或资源不存在，不把所有结果都包装在 `200` 里。

以图书资源为例，一个完整服务通常只需要以下 6 个标准接口：

| 业务场景 | HTTP 方法 | 接口路径 | 成功状态码 | 语义说明 |
| :--- | :--- | :--- | :--- | :--- |
| 查询图书列表 | `GET` | `/api/v1/books?category=CS` | `200 OK` | 按条件筛选资源集合 |
| 查询单本图书 | `GET` | `/api/v1/books/{id}` | `200 OK` | 按 ID 获取单条详情 |
| 新增图书 | `POST` | `/api/v1/books` | `201 Created` | 创建新资源，服务端生成 ID |
| 全量修改图书 | `PUT` | `/api/v1/books/{id}` | `200 OK` | 提交完整字段，整体替换 |
| 局部修改图书 | `PATCH` | `/api/v1/books/{id}` | `200 OK` | 仅修改传入的部分字段（如改价） |
| 删除图书 | `DELETE` | `/api/v1/books/{id}` | `204 No Content` | 删除资源，响应体为空 |

---

## 二、先定契约：数据结构与状态码约定

写代码之前，前后端先对齐三件事，后续联调就能大幅减少沟通偏差。

### 1. 统一资源模型（JSON）

```json
{
  "id": 101,
  "title": "深入理解计算机系统",
  "category": "CS",
  "price": 139
}
```

### 2. 常用 HTTP 状态码约定

| 状态码 | 含义 | 前后端配合方式 |
| :--- | :--- | :--- |
| `200 OK` | 请求成功 | 后端返回 JSON 数据；前端直接解析使用 |
| `201 Created` | 创建成功 | 后端返回新建对象并在 Header 附带 `Location`；前端读取新资源 ID |
| `204 No Content` | 成功但无内容 | 后端不返回响应体；**前端禁止调用 `res.json()`** |
| `400 Bad Request` | 参数校验失败 | 后端返回具体错误字段；前端在表单项下方展示提示 |
| `404 Not Found` | 资源不存在 | 后端明确抛出未找到异常；前端提示“记录不存在”或跳转缺省页 |
| `500 Internal Server Error` | 服务端内部异常 | 后端记录日志并返回兜底文案；前端展示通用异常提示 |

### 3. 统一错误响应结构

当状态码为 `4xx` 或 `5xx` 时，后端返回固定结构的 JSON，方便前端统一解析：

```json
{
  "code": "BOOK_NOT_FOUND",
  "message": "ID 为 999 的图书不存在"
}
```

---

## 三、环环相扣：后端开接口 × 前端 `fetch` 接接口

下面按真实开发顺序，将 5 组核心场景的**后端实现（Spring Boot）**与**前端调用（原生 `fetch`）**成对拆解。所有接口统一挂在控制器前缀 `/api/v1/books` 下。

### 3.1 查询列表与条件筛选（`GET` 集合）

**后端如何开接口：** 使用 `@GetMapping`，通过 `@RequestParam` 接收 URL `?` 后面的筛选条件。

```java
@RestController
@RequestMapping("/api/v1/books")
public class BookController {

    private final BookService bookService;

    public BookController(BookService bookService) {
        this.bookService = bookService;
    }

    // 匹配: GET /api/v1/books?category=CS&keyword=系统
    @GetMapping
    public ResponseEntity<List<BookResponse>> listBooks(
            @RequestParam(required = false) String category,
            @RequestParam(required = false) String keyword) {
        List<BookResponse> books = bookService.findAll(category, keyword);
        return ResponseEntity.ok(books); // 返回 200 OK + JSON 数组
    }
}
```

**前端如何用 `fetch` 接：** 使用 `URLSearchParams` 构造查询参数，自动完成字符转义。

```javascript
async function fetchBookList({ category, keyword } = {}) {
  const params = new URLSearchParams();
  if (category) params.set('category', category);
  if (keyword) params.set('keyword', keyword);

  const query = params.toString();
  const url = query ? `/api/v1/books?${query}` : '/api/v1/books';

  const res = await fetch(url);
  if (!res.ok) throw await res.json();

  return await res.json(); // 直接拿到 Book 数组
}

// 调用示例
const csBooks = await fetchBookList({ category: 'CS' });
```

> **配合要点：** 筛选、搜索、分页参数统一放在 Query String 中，切勿写成 `/api/v1/books/search`。当数据量较大需要分页时，通常追加 `page` / `size` 参数，并由后端返回包含 `items` 与 `total` 的分页对象（如 `PageResponse<BookResponse>`）。

---

### 3.2 查询单条资源（`GET` 单条）

**后端如何开接口：** 在路径中定义占位符 `/{id}`，通过 `@PathVariable` 提取路径变量。找不到记录时抛出异常，由全局处理器返回 `404`。

```java
// 匹配: GET /api/v1/books/101
@GetMapping("/{id}")
public ResponseEntity<BookResponse> getBook(@PathVariable Long id) {
    BookResponse book = bookService.getByIdOrThrow(id);
    return ResponseEntity.ok(book); // 返回 200 OK
}
```

**前端如何用 `fetch` 接：** 将 ID 拼入路径，并显式区分 `404` 与其他异常。

```javascript
async function fetchBookById(id) {
  const res = await fetch(`/api/v1/books/${encodeURIComponent(id)}`);

  if (res.status === 404) {
    return null; // 业务层可据此渲染“图书不存在”
  }
  if (!res.ok) throw await res.json();

  return await res.json();
}
```

> **配合要点：** `@PathVariable` 严格对应 URL 路径中的 `{id}`。注意 `fetch` 在收到 `404` 或 `500` 时**不会**自动抛出异常，必须通过 `res.ok` 或 `res.status` 判断。

---

### 3.3 新增资源（`POST`）

**后端如何开接口：** 使用 `@PostMapping`，通过 `@RequestBody` 将请求体中的 JSON 反序列化为 Java 对象，`@Valid` 触发字段校验；创建成功后返回 `201 Created` 及新资源地址 `Location`。

```java
// 匹配: POST /api/v1/books
@PostMapping
public ResponseEntity<BookResponse> createBook(@Valid @RequestBody CreateBookRequest req) {
    BookResponse created = bookService.create(req);
    URI location = URI.create("/api/v1/books/" + created.id());
    return ResponseEntity.created(location).body(created); // 返回 201 Created
}
```

**前端如何用 `fetch` 接：** 指定 `method: 'POST'`，在请求头声明 `Content-Type: application/json`，并用 `JSON.stringify` 序列化数据体。

```javascript
async function createBook(payload) {
  const res = await fetch('/api/v1/books', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload), // 必须序列化为 JSON 字符串
  });

  if (!res.ok) throw await res.json(); // 如 400 参数校验失败
  return await res.json(); // 拿到包含服务端生成 id 的新图书对象
}

// 调用示例
const newBook = await createBook({ title: '图解 HTTP', category: 'NET', price: 69 });
```

> **配合要点：** 前端若漏写 `Content-Type: application/json`，Spring Boot 的 `@RequestBody` 会拒绝解析并返回 `415 Unsupported Media Type`。

---

### 3.4 修改资源：全量替换（`PUT`）与局部更新（`PATCH`）

修改资源最容易混淆的是 `PUT` 与 `PATCH`，二者的分工非常明确：

- **`PUT`（全量替换）：** 前端必须提交该资源的**完整字段**，后端按完整对象整体覆盖。
- **`PATCH`（局部更新）：** 前端只需提交**要改的字段**（例如只修改价格 `price`），后端保留其余字段不变。

**后端如何开接口：** 同时用到 `@PathVariable`（定位改哪条）和 `@RequestBody`（接收改什么内容）。

```java
// 全量替换: PUT /api/v1/books/101
@PutMapping("/{id}")
public ResponseEntity<BookResponse> replaceBook(
        @PathVariable Long id,
        @Valid @RequestBody ReplaceBookRequest req) {
    return ResponseEntity.ok(bookService.replace(id, req));
}

// 局部更新: PATCH /api/v1/books/101
@PatchMapping("/{id}")
public ResponseEntity<BookResponse> patchBook(
        @PathVariable Long id,
        @Valid @RequestBody PatchBookRequest req) {
    // Service 层仅覆盖 req 中不为 null 的字段
    return ResponseEntity.ok(bookService.patch(id, req));
}
```

**前端如何用 `fetch` 接：** 整体编辑表单用 `PUT`，仅修改单个属性（如调价）优先用 `PATCH`。

```javascript
// 1. PUT：提交完整字段，全量替换 101 号图书
async function replaceBook(id, fullBook) {
  const res = await fetch(`/api/v1/books/${encodeURIComponent(id)}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(fullBook),
  });
  if (!res.ok) throw await res.json();
  return await res.json();
}

// 2. PATCH：仅修改 101 号图书的价格，其余字段不受影响
async function updateBookPrice(id, newPrice) {
  const res = await fetch(`/api/v1/books/${encodeURIComponent(id)}`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ price: newPrice }),
  });
  if (!res.ok) throw await res.json();
  return await res.json();
}
```

---

### 3.5 删除资源（`DELETE`）

**后端如何开接口：** 使用 `@DeleteMapping("/{id}")`，删除成功后返回标准 `204 No Content`。

```java
// 匹配: DELETE /api/v1/books/101
@DeleteMapping("/{id}")
public ResponseEntity<Void> deleteBook(@PathVariable Long id) {
    bookService.deleteById(id);
    return ResponseEntity.noContent().build(); // 返回 204 No Content（无响应体）
}
```

**前端如何用 `fetch` 接：** 判断 `res.ok` 即可，**切勿对 `204` 响应调用 `res.json()`**，否则会因响应体为空而抛出解析异常。

```javascript
async function deleteBook(id) {
  const res = await fetch(`/api/v1/books/${encodeURIComponent(id)}`, {
    method: 'DELETE',
  });

  if (!res.ok) throw await res.json();
  // 204 No Content 没有响应体，直接结束即可
}
```

### 参数传递对照速查

| 数据放在 HTTP 哪里 | 前端 `fetch` 写法 | 后端 Spring Boot 注解 | 典型用途 |
| :--- | :--- | :--- | :--- |
| URL 路径里 | `/api/v1/books/${id}` | `@PathVariable` | 定位单条资源 |
| URL 问号后 | `new URLSearchParams(...)` | `@RequestParam` | 筛选、搜索、分页 |
| 请求体（Body）里 | `body: JSON.stringify(data)` | `@RequestBody` | 新增、修改提交 JSON |
| 请求头（Header）里 | `headers: { Authorization: ... }` | `@RequestHeader` | 传递 Token、追踪 ID |

---

## 四、交互式全链路演示：直观感受前后端配合

点击下方任意接口标签，可左右对照查看**前端 `fetch` 代码**与**后端 Spring Boot 映射方法**；点击**「发送请求」**即可触发内存模拟服务，实时观察请求管线、HTTP 响应报文与内存数据表的变化。

> **推荐体验顺序：** 先点击 **PUT 全量替换** 修改 101 号图书的书名与价格，再点击 **PATCH 局部改价** 观察书名保持不变仅价格更新，最后点击 **DELETE 删除** 与 **GET 查单条** 观察 `204` 与 `404` 响应。

<div id="book-api-lab" style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif; background: #0f141c; color: #e6edf3; border: 1px solid rgba(148,163,184,0.22); border-radius: 12px; padding: 18px; margin: 20px 0; box-shadow: 0 12px 32px rgba(0,0,0,0.35); box-sizing: border-box; overflow: hidden;">
  <style>
    #book-api-lab, #book-api-lab * { box-sizing: border-box !important; }
    #book-api-lab .bal-top { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 10px; margin-bottom: 14px; padding-bottom: 12px; border-bottom: 1px solid rgba(255,255,255,0.08); }
    #book-api-lab .bal-title { font-size: 14px; font-weight: 700; color: #f8fafc; line-height: 1.4; }
    #book-api-lab .bal-actions { display: flex; gap: 8px; flex-shrink: 0; }
    #book-api-lab .bal-btn { font-family: inherit; border-radius: 7px; padding: 6px 14px; font-size: 12px; font-weight: 600; cursor: pointer; border: 1px solid transparent; transition: opacity 0.15s, transform 0.15s; line-height: 1.4; }
    #book-api-lab .bal-btn-run { background: #2563eb; color: #fff; }
    #book-api-lab .bal-btn-run:hover { opacity: 0.9; transform: translateY(-1px); }
    #book-api-lab .bal-btn-reset { background: rgba(255,255,255,0.06); color: #cbd5e1; border-color: rgba(255,255,255,0.14); }
    #book-api-lab .bal-btn-reset:hover { background: rgba(255,255,255,0.12); color: #fff; }
    #book-api-lab .bal-tabs { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 14px; }
    #book-api-lab .bal-tab { font-family: inherit; display: inline-flex; align-items: center; gap: 6px; padding: 6px 10px; border-radius: 7px; font-size: 12px; background: rgba(255,255,255,0.04); color: #cbd5e1; border: 1px solid rgba(255,255,255,0.1); cursor: pointer; transition: all 0.2s; line-height: 1.3; }
    #book-api-lab .bal-tab:hover { background: rgba(255,255,255,0.09); }
    #book-api-lab .bal-tab.active { background: rgba(37,99,235,0.2); border-color: #60a5fa; color: #fff; }
    #book-api-lab .bal-m { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 10px; font-weight: 700; padding: 2px 5px; border-radius: 4px; }
    #book-api-lab .bm-GET { background: rgba(59,130,246,0.22); color: #60a5fa; }
    #book-api-lab .bm-POST { background: rgba(16,185,129,0.22); color: #34d399; }
    #book-api-lab .bm-PUT { background: rgba(245,158,11,0.22); color: #fbbf24; }
    #book-api-lab .bm-PATCH { background: rgba(168,85,247,0.22); color: #c084fc; }
    #book-api-lab .bm-DELETE { background: rgba(239,68,68,0.22); color: #f87171; }
    #book-api-lab .bal-flow { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 8px; margin-bottom: 14px; padding: 10px; background: rgba(0,0,0,0.28); border-radius: 9px; border: 1px solid rgba(255,255,255,0.06); }
    #book-api-lab .bal-step { min-width: 0; padding: 8px 10px; border-radius: 7px; background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.07); transition: all 0.25s; }
    #book-api-lab .bal-step.lit { background: rgba(37,99,235,0.2); border-color: #60a5fa; box-shadow: 0 0 12px rgba(96,165,250,0.22); }
    #book-api-lab .bal-sk { font-size: 11px; color: #94a3b8; margin-bottom: 3px; }
    #book-api-lab .bal-sv { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 11.5px; font-weight: 700; color: #f1f5f9; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    #book-api-lab .bal-row { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; margin-bottom: 12px; }
    #book-api-lab .bal-card { min-width: 0; background: rgba(22,28,38,0.88); border: 1px solid rgba(255,255,255,0.08); border-radius: 9px; padding: 12px; display: flex; flex-direction: column; gap: 8px; overflow: hidden; }
    #book-api-lab .bal-ct { font-size: 12px; font-weight: 700; color: #94a3b8; display: flex; justify-content: space-between; align-items: center; gap: 8px; min-width: 0; }
    #book-api-lab .bal-ct-right { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 11px; color: #60a5fa; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    #book-api-lab .bal-code { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace !important; font-size: 11.5px !important; line-height: 1.6 !important; color: #dbeafe !important; background: #090d14 !important; border: 1px solid rgba(255,255,255,0.07) !important; border-radius: 7px !important; padding: 10px 12px !important; margin: 0 !important; white-space: pre !important; word-break: normal !important; overflow-wrap: normal !important; overflow-x: auto !important; min-height: 118px; }
    #book-api-lab .bal-note { font-size: 12px; line-height: 1.55; color: #93c5fd; background: rgba(59,130,246,0.1); border-left: 3px solid #3b82f6; padding: 8px 12px; border-radius: 0 7px 7px 0; margin-bottom: 12px; }
    #book-api-lab .bal-status { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 11px; font-weight: 700; padding: 2px 8px; border-radius: 5px; white-space: nowrap; }
    #book-api-lab .bs-ok { background: rgba(16,185,129,0.2); color: #34d399; }
    #book-api-lab .bs-err { background: rgba(239,68,68,0.2); color: #f87171; }
    #book-api-lab .bal-db { display: flex; flex-direction: column; border: 1px solid rgba(255,255,255,0.07); border-radius: 7px; overflow: hidden; background: #090d14; }
    #book-api-lab .bal-db-row { display: grid; grid-template-columns: 44px minmax(0, 1fr) 54px 56px; gap: 8px; padding: 8px 10px; font-size: 12px; border-bottom: 1px solid rgba(255,255,255,0.06); align-items: center; }
    #book-api-lab .bal-db-row:last-child { border-bottom: none; }
    #book-api-lab .bal-db-head { background: rgba(255,255,255,0.04); color: #94a3b8; font-weight: 700; font-size: 11px; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; }
    #book-api-lab .bal-db-cell { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; color: #e2e8f0; }
    #book-api-lab .bal-db-mono { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; color: #93c5fd; }
    @media (max-width: 720px) { #book-api-lab .bal-flow { grid-template-columns: repeat(2, minmax(0, 1fr)); } #book-api-lab .bal-row { grid-template-columns: minmax(0, 1fr); } }
  </style>
  <div class="bal-top">
    <div class="bal-title">⚡ 图书服务（/api/v1/books）前后端联调演示</div>
    <div class="bal-actions">
      <button type="button" class="bal-btn bal-btn-run" id="bal-run">发送请求</button>
      <button type="button" class="bal-btn bal-btn-reset" id="bal-reset">重置数据</button>
    </div>
  </div>
  <div class="bal-tabs" id="bal-tabs"></div>
  <div class="bal-flow">
    <div class="bal-step" id="bal-s0"><div class="bal-sk">1. 前端发送</div><div class="bal-sv" id="bal-v0">GET /books</div></div>
    <div class="bal-step" id="bal-s1"><div class="bal-sk">2. 后端路由</div><div class="bal-sv" id="bal-v1">@GetMapping</div></div>
    <div class="bal-step" id="bal-s2"><div class="bal-sk">3. 参数绑定</div><div class="bal-sv" id="bal-v2">@RequestParam</div></div>
    <div class="bal-step" id="bal-s3"><div class="bal-sk">4. HTTP 响应</div><div class="bal-sv" id="bal-v3">等待触发</div></div>
  </div>
  <div class="bal-row">
    <div class="bal-card">
      <div class="bal-ct"><span>前端调用（Fetch API）</span><span class="bal-ct-right" id="bal-req-line"></span></div>
      <div class="bal-code" id="bal-fe-code"></div>
    </div>
    <div class="bal-card">
      <div class="bal-ct"><span>后端接口（Spring Boot）</span><span class="bal-ct-right" id="bal-be-ann"></span></div>
      <div class="bal-code" id="bal-be-code"></div>
    </div>
  </div>
  <div class="bal-note" id="bal-note"></div>
  <div class="bal-row" style="margin-bottom:0;">
    <div class="bal-card">
      <div class="bal-ct"><span>HTTP 响应报文</span><span id="bal-status-pill"></span></div>
      <div class="bal-code" id="bal-res-box">// 点击上方「发送请求」查看完整响应</div>
    </div>
    <div class="bal-card">
      <div class="bal-ct"><span>后端内存数据表（books）</span><span id="bal-count" style="color:#94a3b8;font-size:11px;"></span></div>
      <div class="bal-db">
        <div class="bal-db-row bal-db-head"><div>id</div><div>title</div><div>cat</div><div>price</div></div>
        <div id="bal-db-rows"></div>
      </div>
    </div>
  </div>
</div>
<script>
(function() {
  function initBookLab() {
    var root = document.getElementById('book-api-lab');
    if (!root || root.dataset.ready === '1') return;
    root.dataset.ready = '1';
    var seed = [
      { id: 101, title: '深入理解计算机系统', category: 'CS', price: 139 },
      { id: 102, title: '设计数据密集型应用', category: 'CS', price: 128 },
      { id: 103, title: '代码整洁之道', category: 'SE', price: 89 }
    ];
    var books = JSON.parse(JSON.stringify(seed));
    var nextId = 104;
    var cases = [
      {
        key: 'list', label: '查列表', method: 'GET', url: '/api/v1/books?category=CS', shortReq: 'GET /books?category=CS',
        mapping: '@GetMapping', bind: '@RequestParam',
        fe: "const res = await fetch(\n  '/api/v1/books?category=CS'\n);\nif (!res.ok) throw await res.json();\nconst list = await res.json();",
        be: "@GetMapping\npublic ResponseEntity<List<BookResponse>> list(\n    @RequestParam(required = false) String category) {\n  return ResponseEntity.ok(service.findAll(category));\n}",
        note: '配合要点：前端把筛选条件拼在 ? 后面，后端用 @RequestParam 同名形参自动接收。',
        exec: function() {
          var list = books.filter(function(b) { return b.category === 'CS'; });
          return { status: 200, text: 'OK', headers: 'Content-Type: application/json', body: list };
        }
      },
      {
        key: 'detail', label: '查单条', method: 'GET', url: '/api/v1/books/101', shortReq: 'GET /books/101',
        mapping: '@GetMapping("/{id}")', bind: '@PathVariable Long id',
        fe: "const res = await fetch('/api/v1/books/101');\nif (res.status === 404) return null;\nif (!res.ok) throw await res.json();\nconst book = await res.json();",
        be: "@GetMapping(\"/{id}\")\npublic ResponseEntity<BookResponse> getBook(\n    @PathVariable Long id) {\n  return ResponseEntity.ok(\n      service.getByIdOrThrow(id));\n}",
        note: '配合要点：@PathVariable 从路径提取 101；若先点「删除」再点本接口，可直观看到 404 错误契约。',
        exec: function() {
          var found = books.find(function(b) { return b.id === 101; });
          if (!found) return { status: 404, text: 'Not Found', headers: 'Content-Type: application/json', body: { code: 'BOOK_NOT_FOUND', message: 'ID 为 101 的图书不存在' } };
          return { status: 200, text: 'OK', headers: 'Content-Type: application/json', body: found };
        }
      },
      {
        key: 'create', label: '新增', method: 'POST', url: '/api/v1/books', shortReq: 'POST /books',
        mapping: '@PostMapping', bind: '@Valid @RequestBody',
        fe: "const res = await fetch('/api/v1/books', {\n  method: 'POST',\n  headers: { 'Content-Type': 'application/json' },\n  body: JSON.stringify({\n    title: '图解 HTTP', category: 'NET', price: 69\n  })\n});\nif (!res.ok) throw await res.json();\nconst created = await res.json();",
        be: "@PostMapping\npublic ResponseEntity<BookResponse> create(\n    @Valid @RequestBody CreateBookRequest req) {\n  BookResponse saved = service.create(req);\n  URI uri = URI.create(\"/api/v1/books/\" + saved.id());\n  return ResponseEntity.created(uri).body(saved);\n}",
        note: '配合要点：POST 非幂等，连续点击会新增多条不同 ID 的记录；响应状态码为 201 Created 并附带 Location 头。',
        exec: function() {
          var item = { id: nextId++, title: '图解 HTTP', category: 'NET', price: 69 };
          books.push(item);
          return { status: 201, text: 'Created', headers: 'Content-Type: application/json\nLocation: /api/v1/books/' + item.id, body: item };
        }
      },
      {
        key: 'put', label: '全量替换', method: 'PUT', url: '/api/v1/books/101', shortReq: 'PUT /books/101',
        mapping: '@PutMapping("/{id}")', bind: '@PathVariable + @RequestBody',
        fe: "const res = await fetch('/api/v1/books/101', {\n  method: 'PUT',\n  headers: { 'Content-Type': 'application/json' },\n  body: JSON.stringify({\n    title: 'CSAPP（第3版）', category: 'CS', price: 159\n  })\n});\nif (!res.ok) throw await res.json();\nconst replaced = await res.json();",
        be: "@PutMapping(\"/{id}\")\npublic ResponseEntity<BookResponse> replace(\n    @PathVariable Long id,\n    @Valid @RequestBody ReplaceBookRequest req) {\n  return ResponseEntity.ok(service.replace(id, req));\n}",
        note: '配合要点：PUT 用于全量替换，前端需提交完整字段，后端整体覆盖 101 号图书的书名、分类与价格。',
        exec: function() {
          var target = books.find(function(b) { return b.id === 101; });
          if (!target) return { status: 404, text: 'Not Found', headers: 'Content-Type: application/json', body: { code: 'BOOK_NOT_FOUND', message: '无法替换：ID 为 101 的图书不存在' } };
          target.title = 'CSAPP（第3版）';
          target.category = 'CS';
          target.price = 159;
          return { status: 200, text: 'OK', headers: 'Content-Type: application/json', body: target };
        }
      },
      {
        key: 'patch', label: '局部改价', method: 'PATCH', url: '/api/v1/books/101', shortReq: 'PATCH /books/101',
        mapping: '@PatchMapping("/{id}")', bind: '@PathVariable + @RequestBody',
        fe: "const res = await fetch('/api/v1/books/101', {\n  method: 'PATCH',\n  headers: { 'Content-Type': 'application/json' },\n  body: JSON.stringify({ price: 118 })\n});\nif (!res.ok) throw await res.json();\nconst updated = await res.json();",
        be: "@PatchMapping(\"/{id}\")\npublic ResponseEntity<BookResponse> patch(\n    @PathVariable Long id,\n    @Valid @RequestBody PatchBookRequest req) {\n  return ResponseEntity.ok(service.patch(id, req));\n}",
        note: '配合要点：PATCH 仅提交 price 字段，后端只更新价格，书名（无论是否刚被 PUT 改过）与分类保持原样。',
        exec: function() {
          var target = books.find(function(b) { return b.id === 101; });
          if (!target) return { status: 404, text: 'Not Found', headers: 'Content-Type: application/json', body: { code: 'BOOK_NOT_FOUND', message: '无法修改：ID 为 101 的图书不存在' } };
          target.price = 118;
          return { status: 200, text: 'OK', headers: 'Content-Type: application/json', body: target };
        }
      },
      {
        key: 'delete', label: '删除', method: 'DELETE', url: '/api/v1/books/101', shortReq: 'DELETE /books/101',
        mapping: '@DeleteMapping("/{id}")', bind: '@PathVariable Long id',
        fe: "const res = await fetch('/api/v1/books/101', {\n  method: 'DELETE'\n});\nif (!res.ok) throw await res.json();\n// 204 无响应体，切勿调用 res.json()",
        be: "@DeleteMapping(\"/{id}\")\npublic ResponseEntity<Void> delete(\n    @PathVariable Long id) {\n  service.deleteById(id);\n  return ResponseEntity.noContent().build();\n}",
        note: '配合要点：首次删除返回 204 No Content（空响应体）；再次删除返回 404，资源最终状态保持一致（幂等）。',
        exec: function() {
          var idx = books.findIndex(function(b) { return b.id === 101; });
          if (idx === -1) return { status: 404, text: 'Not Found', headers: 'Content-Type: application/json', body: { code: 'BOOK_NOT_FOUND', message: 'ID 为 101 的图书已被删除或不存在' } };
          books.splice(idx, 1);
          return { status: 204, text: 'No Content', headers: '(无响应体)', body: null };
        }
      }
    ];
    var active = cases[0];
    var elTabs = document.getElementById('bal-tabs');
    var elFe = document.getElementById('bal-fe-code');
    var elBe = document.getElementById('bal-be-code');
    var elBeAnn = document.getElementById('bal-be-ann');
    var elNote = document.getElementById('bal-note');
    var elReqLine = document.getElementById('bal-req-line');
    var elResBox = document.getElementById('bal-res-box');
    var elStatus = document.getElementById('bal-status-pill');
    var elDbRows = document.getElementById('bal-db-rows');
    var elCount = document.getElementById('bal-count');
    function renderTable() {
      elDbRows.innerHTML = '';
      if (books.length === 0) {
        var empty = document.createElement('div');
        empty.style.cssText = 'padding:14px;text-align:center;color:#64748b;font-size:12px;';
        empty.textContent = '（当前表为空，可点击「重置数据」恢复）';
        elDbRows.appendChild(empty);
      } else {
        books.forEach(function(b) {
          var row = document.createElement('div');
          row.className = 'bal-db-row';
          var cols = [
            { text: String(b.id), cls: 'bal-db-cell bal-db-mono' },
            { text: b.title, cls: 'bal-db-cell' },
            { text: b.category, cls: 'bal-db-cell bal-db-mono' },
            { text: '¥' + b.price, cls: 'bal-db-cell bal-db-mono' }
          ];
          cols.forEach(function(c) {
            var cell = document.createElement('div');
            cell.className = c.cls;
            cell.textContent = c.text;
            cell.title = c.text;
            row.appendChild(cell);
          });
          elDbRows.appendChild(row);
        });
      }
      elCount.textContent = '共 ' + books.length + ' 条';
    }
    function selectCase(c) {
      active = c;
      elReqLine.textContent = c.method + ' ' + c.url;
      elReqLine.title = c.method + ' ' + c.url;
      elBeAnn.textContent = c.mapping;
      elFe.textContent = c.fe;
      elBe.textContent = c.be;
      elNote.textContent = c.note;
      var v0 = document.getElementById('bal-v0');
      var v1 = document.getElementById('bal-v1');
      var v2 = document.getElementById('bal-v2');
      var v3 = document.getElementById('bal-v3');
      v0.textContent = c.shortReq; v0.title = c.method + ' ' + c.url;
      v1.textContent = c.mapping; v1.title = c.mapping;
      v2.textContent = c.bind; v2.title = c.bind;
      v3.textContent = '点击发送触发'; v3.title = '';
      [0, 1, 2, 3].forEach(function(i) { document.getElementById('bal-s' + i).classList.remove('lit'); });
      Array.prototype.forEach.call(elTabs.children, function(btn) {
        btn.classList.toggle('active', btn.dataset.key === c.key);
      });
    }
    cases.forEach(function(c) {
      var btn = document.createElement('button');
      btn.type = 'button';
      btn.className = 'bal-tab';
      btn.dataset.key = c.key;
      var m = document.createElement('span');
      m.className = 'bal-m bm-' + c.method;
      m.textContent = c.method;
      var t = document.createElement('span');
      t.textContent = c.label;
      btn.appendChild(m);
      btn.appendChild(t);
      btn.addEventListener('click', function() { selectCase(c); });
      elTabs.appendChild(btn);
    });
    document.getElementById('bal-run').addEventListener('click', function() {
      var r = active.exec();
      var label = r.status + ' ' + r.text;
      [0, 1, 2, 3].forEach(function(i) {
        var el = document.getElementById('bal-s' + i);
        el.classList.remove('lit');
        setTimeout(function() {
          el.classList.add('lit');
          if (i === 3) document.getElementById('bal-v3').textContent = label;
        }, i * 70);
      });
      elStatus.className = 'bal-status ' + (r.status < 400 ? 'bs-ok' : 'bs-err');
      elStatus.textContent = label;
      var out = 'HTTP/1.1 ' + label + '\n' + r.headers + '\n\n';
      out += r.body === null ? '(Empty Body)' : JSON.stringify(r.body, null, 2);
      elResBox.textContent = out;
      renderTable();
    });
    document.getElementById('bal-reset').addEventListener('click', function() {
      books = JSON.parse(JSON.stringify(seed));
      nextId = 104;
      elStatus.textContent = '';
      elStatus.className = '';
      elResBox.textContent = '// 数据已重置，点击上方「发送请求」重新测试';
      document.getElementById('bal-v3').textContent = '等待触发';
      [0, 1, 2, 3].forEach(function(i) { document.getElementById('bal-s' + i).classList.remove('lit'); });
      renderTable();
    });
    selectCase(cases[0]);
    renderTable();
  }
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', initBookLab);
  } else {
    setTimeout(initBookLab, 50);
  }
})();
</script>

---

## 五、从能跑到好用：生产环境的 4 项标准配合

跑通基本 CRUD 之后，决定线上接口稳定性的通常是以下四个细节。

### 5.1 前端：统一封装 `fetch` 请求函数

实际项目中不要在每个页面重复写查询拼接、`headers`、`res.ok` 与 `204` 判断。统一封装一个精简的 `apiRequest`，即可覆盖前文全部 6 个接口场景：

```javascript
export async function apiRequest(endpoint, { method = 'GET', params, body, timeout = 8000 } = {}) {
  let url = endpoint;
  if (params) {
    const search = new URLSearchParams();
    Object.entries(params).forEach(([k, v]) => {
      if (v !== undefined && v !== null && v !== '') search.set(k, String(v));
    });
    const qs = search.toString();
    if (qs) url += (url.includes('?') ? '&' : '?') + qs;
  }

  const headers = { Accept: 'application/json' };
  if (body !== undefined) {
    headers['Content-Type'] = 'application/json';
  }

  const res = await fetch(url, {
    method,
    headers,
    body: body !== undefined ? JSON.stringify(body) : undefined,
    signal: AbortSignal.timeout(timeout), // 超时自动中断请求
  });

  if (!res.ok) {
    const err = await res.json().catch(() => ({ message: res.statusText }));
    throw Object.assign(new Error(err.message || '请求失败'), { status: res.status, ...err });
  }

  // 兼容 DELETE 返回的 204 No Content
  return res.status === 204 ? null : res.json();
}

// 封装后的日常业务调用
const books = await apiRequest('/api/v1/books', { params: { category: 'CS' } });
const created = await apiRequest('/api/v1/books', {
  method: 'POST',
  body: { title: '图解 HTTP', category: 'NET', price: 69 },
});
await apiRequest(`/api/v1/books/${created.id}`, { method: 'DELETE' });
```

### 5.2 后端：用独立 DTO 隔离实体，并统一拦截异常

不要直接把数据库 `Entity` 暴露给前端——否则前端可能传入多余字段覆盖敏感列（如 `deleted`、`createTime`），数据库表结构重构也会直接破坏接口契约。推荐用 Java `record` 按场景拆分 DTO，并用 `@RestControllerAdvice` 统一转换异常：

```java
// 1. POST 新增请求 DTO
public record CreateBookRequest(
    @NotBlank(message = "书名不能为空") String title,
    @NotBlank(message = "分类不能为空") String category,
    @NotNull @Min(value = 1, message = "价格必须大于 0") Integer price
) {}

// 2. PUT 全量替换 DTO（所有核心字段均为必填）
public record ReplaceBookRequest(
    @NotBlank(message = "书名不能为空") String title,
    @NotBlank(message = "分类不能为空") String category,
    @NotNull @Min(value = 1, message = "价格必须大于 0") Integer price
) {}

// 3. PATCH 局部更新 DTO（字段可为 null，仅对传入的非空值校验范围）
public record PatchBookRequest(
    @Size(min = 1, max = 100, message = "书名长度需在 1~100 之间") String title,
    @Size(min = 1, max = 32, message = "分类长度需在 1~32 之间") String category,
    @Min(value = 1, message = "价格必须大于 0") Integer price
) {}

// 4. 统一响应 DTO（只暴露前端需要的字段）
public record BookResponse(Long id, String title, String category, Integer price) {}
```

```java
// 统一错误响应 DTO（与第二节错误契约严格对齐）
public record ErrorResponse(String code, String message) {}

// 全局异常拦截：统一将异常转为标准状态码与错误 JSON
@RestControllerAdvice
public class ApiExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(ApiExceptionHandler.class);

    @ExceptionHandler(BookNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(BookNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(new ErrorResponse("BOOK_NOT_FOUND", ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleInvalid(MethodArgumentNotValidException ex) {
        String msg = ex.getBindingResult().getFieldErrors().stream()
                .map(e -> e.getField() + ": " + e.getDefaultMessage())
                .findFirst().orElse("请求参数无效");
        return ResponseEntity.badRequest()
                .body(new ErrorResponse("INVALID_PARAM", msg));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnexpected(Exception ex) {
        log.error("服务端未预期异常", ex);
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(new ErrorResponse("INTERNAL_ERROR", "服务暂时不可用，请稍后重试"));
    }
}
```

### 5.3 本地联调：跨域（CORS）的标准配合方式

前端开发服务器（如 `http://localhost:5173`）直接 `fetch` 后端服务（如 `http://localhost:8080`）时，由于端口不同会触发浏览器同源策略拦截。工程中主要有两种标准配合方案：

**方案 A（开发环境首选）：前端代理转发**

在 `vite.config.js` 中将 `/api` 转发到后端端口。前端代码统一请求相对路径 `/api/v1/books`，既避开本地跨域，上线后也能与 Nginx 反向代理路径保持一致。

```javascript
export default {
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },
};
```

**方案 B（跨域名公开调用）：后端配置 CORS**

若前端与后端部署在不同域名且直接访问，后端需显式放行受信来源、请求方法（注意包含 `PUT`、`PATCH`、`DELETE`）与请求头：

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("http://localhost:5173")
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
                .allowedHeaders("Content-Type", "Authorization");
    }
}
```

### 5.4 安全性与幂等性速查

理解这两个 HTTP 基础属性，能帮前后端避开绝大多数线上数据事故：

| 方法 | 安全性（不修改数据） | 幂等性（执行 1 次与 N 次结果一致） | 工程注意事项 |
| :--- | :---: | :---: | :--- |
| `GET` | 是 | 是 | 严禁在 `GET` 接口里写库或删数据，防止被浏览器预加载或爬虫误触发 |
| `POST` | 否 | **否** | 网络抖动重试可能产生重复记录，下单、支付类接口需做防重或幂等键控制 |
| `PUT` | 否 | 是 | 覆盖整个对象，重复提交结果相同 |
| `PATCH` | 否 | 赋值操作幂等 | 局部改字段首选；若是“库存 -1”类相对运算则不幂等 |
| `DELETE` | 否 | 是 | 删 1 次和删 N 次，目标资源最终状态都是“已不存在” |