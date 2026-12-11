# ESM

**ES 模块（ES Module，简称 ESM）** 是 JavaScript 官方规定的“代码拆分与互相导入”的标准（ES 指 ECMAScript，即 JS 的官方语言标准）。

  

以前写网页 JS，没有官方模块标准，不同文件的代码就像倒进同一个大锅里，常需要把函数直接挂到全局 `window` 上才能互通（比如你 `index.html` 里的 `media-session.js` 就是把 `initProjectBgm` 挂在 `window` 上给后面用的）。有了 ES 模块之后，每个 `.js` 文件都是独立的模块，只靠两个关键字互通：

  

- **`export`（导出）**：把文件里的功能暴露出去给别人用。比如 `kuaifetch.js` 最后写了 `export default kf;`，意思就是对外交出 `kf`。
    
- **`import`（导入）**：把别人暴露出来的功能拿进来用，比如 `import kf from './kuaifetch.min.js';`。
    

**`type="module"`** 是 HTML 中 `<script>` 标签的一个属性开关，用来**告诉浏览器：“这一段 JS 请按 ES 模块的规则来运行，不要按传统普通脚本来跑。”**

  

浏览器默认把 `<script>` 当成老式传统脚本处理，一旦里面写了 `import`，浏览器看不懂就会直接报错。加上 `type="module"` 后，行为会有几个核心变化：

  

|**对比项**|**普通 <script>（传统脚本）**|**<script type="module">（ES 模块）**|
|---|---|---|
|**能否写 `import` / `export`**|不能，写了直接报语法错误|可以，支持从本地路径或网址导入模块|
|**变量作用域**|顶层变量默认共享，容易互相冲突|模块内独立隔离，不会污染全局（想给行内 HTML 事件调用时需手动挂到 `window` 上）|
|**执行时机**|浏览器读到就立刻执行，可能阻塞页面渲染|默认延迟执行，等 HTML 结构解析完成后再运行|
|**本地打开方式**|直接双击 HTML（`file://`）也能跑|受浏览器安全策略限制，双击 `file://` 会被拦截，需要通过本地服务器或线上域名访问|

串回你自己的项目就很清楚了：因为 `kuaifetch.js` 是按 **ES 模块**写的（用 `export` 导出了 `kf`），所以你在 `index.html` 里想用 `import` 引入它，就必须把请求代码放进 `<script type="module">` 里，并且预览时用编辑器本地服务（如 Live Server）或 `npx serve` 打开，而不是直接双击 HTML 文件。**ES 模块（ES Module，简称 ESM）** 是 JavaScript 官方规定的“代码拆分与互相导入”的标准（ES 指 ECMAScript，即 JS 的官方语言标准）。

以前写网页 JS，没有官方模块标准，不同文件的代码就像倒进同一个大锅里，常需要把函数直接挂到全局 `window` 上才能互通（比如你 `index.html` 里的 `media-session.js` 就是把 `initProjectBgm` 挂在 `window` 上给后面用的）。有了 ES 模块之后，每个 `.js` 文件都是独立的模块，只靠两个关键字互通：

* **`export`（导出）**：把文件里的功能暴露出去给别人用。比如 `kuaifetch.js` 最后写了 `export default kf;`，意思就是对外交出 `kf`。


* **`import`（导入）**：把别人暴露出来的功能拿进来用，比如 `import kf from './kuaifetch.min.js';`。



---

**`type="module"`** 是 HTML 中 `<script>` 标签的一个属性开关，用来**告诉浏览器：“这一段 JS 请按 ES 模块的规则来运行，不要按传统普通脚本来跑。”**

浏览器默认把 `<script>` 当成老式传统脚本处理，一旦里面写了 `import`，浏览器看不懂就会直接报错。加上 `type="module"` 后，行为会有几个核心变化：

| 对比项 | 普通 `<script>`（传统脚本） | `<script type="module">`（ES 模块） |
| --- | --- | --- |
| **能否写 `import` / `export**` | 不能，写了直接报语法错误 | 可以，支持从本地路径或网址导入模块 |
| **变量作用域** | 顶层变量默认共享，容易互相冲突 | 模块内独立隔离，不会污染全局（想给行内 HTML 事件调用时需手动挂到 `window` 上） |
| **执行时机** | 浏览器读到就立刻执行，可能阻塞页面渲染 | 默认延迟执行，等 HTML 结构解析完成后再运行 |
| **本地打开方式** | 直接双击 HTML（`file://`）也能跑 | 受浏览器安全策略限制，双击 `file://` 会被拦截，需要通过本地服务器或线上域名访问 |

串回你自己的项目就很清楚了：因为 `kuaifetch.js` 是按 **ES 模块**写的（用 `export` 导出了 `kf`），所以你在 `index.html` 里想用 `import` 引入它，就必须把请求代码放进 `<script type="module">` 里，并且预览时用编辑器本地服务（如 Live Server）或 `npx serve` 打开，而不是直接双击 HTML 文件。