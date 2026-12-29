# 2025–2026 全栈 & AI 面试题库（含个人项目深挖、Color 11 技术栈专项、真题与手写/设计）

> 共收录 **212 题**（通用高频 99 题 + 个人项目深挖 50 题 + Color 11 技术栈专项 20 题 + 真题收录 23 题 + 手写/设计/行为/SQL 20 题）。
> 配套交互式在线刷题页：[interview-hub.html](interview-hub.html)（双击本地可用，或直接免费托管至 GitHub Pages / Cloudflare Pages）。

## 目录

- 一、前端进阶（React 19 / Next.js / TS / 性能与网络）（25 题）
- 二、Node.js & NestJS（事件循环 / IoC / AOP / ORM / 安全）（18 题）
- 三、数据库 & Redis（索引 / 事务 / N+1 / 缓存 / 分布式锁 / 限流幂等）（22 题）
- 四、异步队列 / 实时通信 / 工程化（Bull / SSE / Docker / 排障）（12 题）
- 五、AI 全栈专题（SSE 流式 / RAG & pgvector / MCP / Agent / Token 计费）（22 题）
- 六、我的项目深挖（nest-admin / Color 11 / 活动实践平台）（50 题）
- 七、Color 11 技术栈专项（Flutter / Prisma / PostgreSQL）（20 题）
- 八、真题收录（面试截图 / 实战真题）（23 题）
- 九、手写代码 / 开放系统设计 / STAR 行为面与高频 SQL（20 题）

---

## 一、前端进阶（React 19 / Next.js / TS / 性能与网络）

### FE-01. React Fiber 架构解决了什么问题？时间切片（Time Slicing）和并发渲染是如何工作的？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`React 19` `Fiber` `并发渲染`
- **核心要点**：
  - Stack Reconciler 递归不可中断，长任务阻塞主线程导致掉帧卡顿
  - Fiber 把虚拟 DOM 树改造成链表（child / sibling / return），支持随时暂停与恢复
  - 双缓存树（current / workInProgress）在 commit 阶段一次性切换，避免半成品闪烁
  - Scheduler 通过 MessageChannel 切片让出主线程，配合 Lane 优先级模型打断低优更新
- **参考答法**：React 16 之前递归比对虚拟 DOM 无法中断，组件树大时会长时间占用主线程导致输入卡顿。Fiber 将每个节点抽象为链表结构的工作单元（child/sibling/return），把渲染拆成可中断的 render（协调）阶段和不可中断的 commit（提交）阶段。Scheduler 用 MessageChannel 在每帧空闲时执行切片，结合 Lane 优先级让高优交互（如输入）打断低优列表渲染（如 useTransition），最后通过双缓存树一次性提交 DOM 变更。
- **面试官连环追问**：
  - 为什么 Scheduler 优先用 MessageChannel 而不是 requestIdleCallback 或 setTimeout(fn, 0)？
  - React 19 新增的 Actions / useActionState / useOptimistic 解决了哪些表单异步痛点？

### FE-02. React Hooks 为什么不能写在条件判断或循环里？什么是 Hooks 的闭包陷阱，如何根治？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`React` `Hooks` `闭包陷阱`
- **核心要点**：
  - Hooks 状态按调用顺序存在 Fiber.memoizedState 单向链表中，条件分支会错位
  - 闭包陷阱：useEffect / 定时器 / 事件回调捕获了旧渲染帧的 state 快照
  - 解法：函数式更新 setState(prev => prev + 1)、正确声明依赖数组、或用 useRef / useEffectEvent 保存最新引用
- **参考答法**：React 在组件对应的 Fiber 节点上用单向链表按执行顺序记录每个 Hook 的状态，没有 key 映射，因此必须在顶层按固定顺序调用。闭包陷阱是因为每次渲染都是独立函数调用，异步回调或未声明依赖的 useEffect 会锁死旧的 state。常见解法包括使用函数式更新、补齐依赖数组并配合 cleanup 清理旧副作用，或用 useRef 同步最新值（React 19 可关注 useEffectEvent 拆分非响应式逻辑）。
- **面试官连环追问**：
  - useEffect 和 useLayoutEffect 的执行时机差异是什么？什么场景必须用 useLayoutEffect？

### FE-03. Next.js App Router 中 Server Components（RSC）与传统 SSR 有什么本质区别？

- **来源**：通用高频 ｜ **难度**：高 ｜ **标签**：`Next.js` `App Router` `RSC`
- **核心要点**：
  - 传统 SSR 仍需把组件 JS 打包发给浏览器做 Hydration；RSC 代码只在服务端执行，零客户端 JS 体积
  - RSC 可直接查库/读文件/用密钥，无需多绕一层 API；通过 RSC Payload 流式传给客户端
  - Client Components（"use client"）负责状态、事件和浏览器 API，但仍会参与首屏 SSR 预渲染
- **参考答法**：传统 SSR 是“服务端先吐 HTML，浏览器再下载全量组件 JS 做注水（Hydration）”；而 RSC 是组件级架构拆分，Server Component 的代码和依赖（如 markdown 解析器、ORM）永远不会打进客户端 bundle，直接以序列化树（RSC Payload）流式下发并与现有 Client Component 合并，大幅降低 TTI 和包体积。边界原则是：尽量把 "use client" 下沉到叶子交互组件，数据获取留在 Server Component。
- **面试官连环追问**：
  - Client Component 里能不能直接 import Server Component？如果不能，怎么把 Server Component 塞进 Client Component？
  - Streaming SSR + Suspense 是如何降低 TTFB 和白屏时间的？

### FE-04. 什么是 Hydration Mismatch（水合不匹配）？常见原因和排查修复方式有哪些？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Next.js` `Hydration` `缓存`
- **核心要点**：
  - 服务端生成的 HTML 与浏览器首次渲染的虚拟 DOM 树不一致
  - 高频诱因：Date.now()/Math.random()、直接读 window/localStorage、时区差异、非法 HTML 嵌套（如 p 套 div）
  - 修复：非确定性值放 useEffect 后渲染、动态组件 dynamic(..., { ssr: false })、显式传统一时区或 suppressHydrationWarning
- **参考答法**：Hydration 是客户端复用服务端 HTML 并绑定事件的过程。只要服务端与客户端首帧渲染结果不同就会报错。典型原因是首帧直接用了当前时间、随机数、浏览器 API 或非规范 HTML 标签嵌套。解决思路是保证首帧纯函数确定性：依赖浏览器的 UI 延后到 mounted 后的 useEffect 渲染，或对该局部组件关闭 SSR，纯文本时间差可用统一时区格式化。
- **面试官连环追问**：
  - Next.js App Router 的多层缓存（Data Cache / Full Route Cache / Router Cache）在更新数据后怎么精准失效？

### FE-05. TypeScript 中 interface 与 type 的区别？unknown、any、never 各自适用什么场景？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`TypeScript` `类型体操` `工程化`
- **核心要点**：
  - interface 支持声明合并（Declaration Merging）和 extends；type 支持联合类型、交叉类型、映射类型与条件类型
  - any 关闭类型检查；unknown 是类型安全的顶层类型，使用前必须类型收窄
  - never 是底层类型，用于永远不返回的函数（throw/死循环）和 switch 穷尽性检查（Exhaustiveness Check）
- **参考答法**：对象契约/库扩展优先 interface，联合/工具类型/元组用 type。安全编程应禁用 any，外部不可信数据（如 JSON.parse、catch error）用 unknown 配合类型守卫收窄。never 最实用的场景是在判别联合（Discriminated Union）的 switch default 分支里赋值给 never，一旦枚举新增成员未处理，编译期就会直接报错。
- **面试官连环追问**：
  - 请口述如何手写 DeepPartial<T> 或用 infer 提取函数返回值类型 ReturnType<T>？

### FE-06. 如何用 TypeScript 保证前后端 API 契约一致？Monorepo 共享类型有哪些坑？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`TypeScript` `协变逆变` `泛型`
- **核心要点**：
  - 单一事实来源：共享包（packages/shared）存 DTO/枚举/错误码，或 OpenAPI/Swagger 自动生成客户端类型
  - TS 类型仅存在于编译期，运行时入参仍需 class-validator / Zod 做真实校验
  - 常见坑：共享包未先 build 导致类型滞后、ESM/CJS 产物不兼容、前端误引入后端装饰器依赖
- **参考答法**：全栈 TS 项目常见两种契约同步方案：一是 Monorepo 抽离 packages/shared 存放纯类型/枚举或 Zod schema（编译+运行时双保障）；二是后端通过 Swagger/OpenAPI 生成前端/移动端 SDK（如 Flutter 的 swagger_parser）。必须注意共享包不要耦合 NestJS/Prisma 运行时依赖，并在 CI 中把 build:shared 放在 typecheck 之前。
- **面试官连环追问**：
  - Zod 和 class-validator 在全栈项目里各有什么优缺点？

### FE-07. 浏览器事件循环中宏任务、微任务、渲染（rAF / 重绘）的执行顺序是什么？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`JavaScript` `事件循环` `Promise`
- **核心要点**：
  - 同步代码 → 清空当前全部微任务队列（Promise.then / queueMicrotask / MutationObserver）
  - 判断是否到渲染时机（约 16.6ms）→ 执行 requestAnimationFrame → 布局/绘制
  - 取出下一个宏任务（setTimeout / I/O / UI 事件），循环往复
  - 微任务里递归产生新微任务会饿死渲染与宏任务
- **参考答法**：每次从宏任务队列取一个任务执行完后，引擎会彻底清空微任务队列（包括执行过程中新产生的微任务），然后浏览器按帧率决定是否触发 rAF、样式计算、布局和绘制，接着进入下一轮宏任务。需要注意 async/await 本质是 Promise 语法糖，await 之后的代码相当于放进 .then 微任务。
- **面试官连环追问**：
  - 浏览器事件循环和 Node.js（Libuv）事件循环有什么区别？

### FE-08. 如何系统性优化一个中大型 Web 应用的首屏性能？请结合 Core Web Vitals 指标说明。

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`性能优化` `Web Vitals` `首屏`
- **核心要点**：
  - LCP（最大内容绘制）：SSR/SSG、关键资源 preload、图片 WebP/AVIF + 尺寸裁剪、CDN + HTTP/2/3
  - INP（交互响应延迟）：拆分长任务、虚拟列表、避免频繁大范围重渲染、Web Worker 卸载重计算
  - CLS（累积布局偏移）：图片/骨架屏预留固定宽高比、字体 font-display: swap/optional、避免顶部动态插入 DOM
  - 构建层：路由懒加载、Tree Shaking、拆包（vendor/async）、Gzip/Brotli 压缩
- **参考答法**：先用 Lighthouse / Performance 面板和线上 RUM 监控定位瓶颈，再按指标对症下药：LCP 关注“关键资源尽快到+尽快画”（减少阻塞 CSS/JS、预加载首屏大图、接口并行/SSR）；INP 关注“主线程不卡顿”（虚拟滚动、防抖节流、useTransition、Worker）；CLS 关注“布局不跳动”（预占宽高、骨架屏与真实 DOM 高度一致）。
- **面试官连环追问**：
  - 前端监控中如何采集线上白屏和真实用户的 LCP/INP 数据？

### FE-09. 浏览器强缓存与协商缓存如何配合工作？前端发版后如何避免用户命中旧的 index.html？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`网络` `HTTP缓存` `强缓存与协商缓存`
- **核心要点**：
  - 强缓存（不发请求）：Cache-Control: max-age=31536000, immutable（带内容 hash 的 JS/CSS）
  - 协商缓存（发 304 校验）：ETag/If-None-Match（优先级高）与 Last-Modified/If-Modified-Since
  - 最佳实践：HTML 设 Cache-Control: no-cache（走协商缓存），静态资源文件名带 contenthash 设长强缓存
- **参考答法**：静态资源通过构建工具生成内容哈希文件名，配置 max-age=1年 + immutable 吃满强缓存；入口 index.html 设置 Cache-Control: no-cache（注意不是 no-store），每次打开都向服务器/CDN 用 ETag 校验是否更新，未变更返回 304 省流量，发版后立刻拉取新 HTML 进而加载新 hash 资源，彻底解决缓存滞后。
- **面试官连环追问**：
  - Cache-Control: no-cache 和 no-store 的区别是什么？

### FE-10. 什么是浏览器的 CORS 预检请求（OPTIONS）？哪些情况会触发预检，如何减少预检开销？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`网络` `CORS` `安全`
- **核心要点**：
  - 非简单请求会先发 OPTIONS 预检：如 PUT/DELETE/PATCH、自定义 Header（Authorization / Idempotence-Key）、Content-Type 为 application/json
  - 服务端需返回 Access-Control-Allow-Origin/Methods/Headers，带 Cookie 时还需 Allow-Credentials: true 且 Origin 不能为 *
  - 优化：设置 Access-Control-Max-Age 缓存预检结果，或通过同域 Nginx/BFF 反向代理消除跨域
- **参考答法**：只要请求包含非简单方法、JSON 请求体或 Authorization 等自定义头，浏览器就会先发 OPTIONS 询问服务端是否放行。生产环境可通过 Access-Control-Max-Age 缓存预检结果减少 RTT，更彻底的方式是前端与 API 挂载在同一域名下通过网关按路径转发，天然同源无跨域。
- **面试官连环追问**：
  - XSS 和 CSRF 的攻击原理分别是什么？现代前后端分离项目如何防御？

### FE-11. Vite 为什么开发环境比 Webpack 快得多？生产环境为什么仍用 Rollup（或 Rolldown）打包？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`工程化` `Vite` `Webpack`
- **核心要点**：
  - 开发期：Vite 利用浏览器原生 ESM，按需编译当前路由模块，不打包整棵依赖树
  - 依赖预构建：用 Go 写的 esbuild 将 node_modules 的 CJS/UMD 转 ESM 并合并零散小文件
  - 生产期：大量细碎 ESM 请求会造成网络瀑布流，仍需打包做 Tree Shaking、代码分割与 CSS 压缩
- **参考答法**：Webpack 开发启动需先全量打包构建依赖图，项目越大越慢；Vite 把依赖（esbuild 预构建）和源码（原生 ESM 按需转换）分离，启动接近秒开，HMR 也只重新请求变更模块。但生产环境如果不打包，几百个 ESM 模块的串行网络往返会严重拖慢首屏，因此生产仍走 Rollup/Rolldown 做打包、拆包和 Tree Shaking。
- **面试官连环追问**：
  - ESM 的 Tree Shaking 为什么比 CommonJS 更容易实现？sideEffects 字段有什么用？

### FE-12. 如何实现一个带最大并发数限制的异步请求调度器（如同时最多跑 3 个上传任务）？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`手写代码` `Promise` `并发控制`
- **核心要点**：
  - 维护待执行队列 queue 和当前运行数 running
  - 每次触发时在 running < limit 条件下循环出队执行，finally 中 running-- 并递归拉取下一个
  - 用外层 Promise.all 收集结果并保证返回顺序与输入任务数组一致
- **参考答法**：核心是用计数器 running 配合等待队列：提交任务时返回 Promise，如果 running < limit 立刻执行，否则把执行器压入队列；任意任务无论成功失败在 finally 里将 running 减 1 并从队列头部取出下一个任务执行。大文件分片上传或批量图片处理时非常常用。
- **面试官连环追问**：
  - 如果某个分片失败需要自动重试 3 次，且支持 AbortController 一键取消剩余任务，怎么扩展？

### FE-13. React 项目中 Context、Zustand/Redux、TanStack Query 分别适合管理哪类状态？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`状态管理` `React` `Zustand`
- **核心要点**：
  - TanStack Query / SWR：服务端异步状态（缓存、去重、失效重拉、乐观更新、分页）
  - Zustand / Redux Toolkit：跨组件客户端全局状态（登录态、主题、编辑器/画布状态），支持按 selector 精确订阅避免全量重渲染
  - Context：低频变更的依赖注入（Theme / Locale / Auth Provider），高频更新会触发所有消费组件重渲染
- **参考答法**：现代 React 最佳实践是区分“服务端状态”和“客户端状态”：接口数据直接交给 TanStack Query 解决缓存与竞态；全局 UI/画布状态用 Zustand 按切片订阅（避免 Context 穿透导致的无效渲染）；表单局部状态用 React Hook Form。
- **面试官连环追问**：
  - 连续快速切换搜索条件时，后发先至的接口响应覆盖新结果（竞态条件）怎么解决？

### FE-14. 页面要渲染 10 万条数据（或高度不固定的 AI 聊天消息列表），如何设计和实现虚拟列表？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`前端场景` `长列表` `虚拟滚动`
- **核心要点**：
  - 定高虚拟列表：总高度 = count * itemHeight，根据 scrollTop 算出 startIndex / endIndex，只渲染可视区 + buffer 缓冲项，用 transform: translateY 定位
  - 不定高虚拟列表：先给预估高度，渲染后用 ResizeObserver 测量真实高度并更新前缀和数组，滚动定位用二分查找
  - 聊天列表额外注意点：新消息追加时区分用户是否吸底，避免打断向上翻阅历史
- **参考答法**：核心是只挂载视口内及上下缓冲区的少量 DOM 节点。不定高场景（如带代码块/图片的 AI 对话）维护一个位置缓存数组（预估高度 → 实际渲染后用 ResizeObserver 修正并同步总高度），通过二分查找快速定位当前 scrollTop 对应的起始索引。
- **面试官连环追问**：
  - AI 流式打字机持续撑高最后一条消息高度时，怎么保证滚动条平滑吸底且不抖动？

### FE-15. 大文件上传的切片、秒传、断点续传全链路是如何设计的？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`前端场景` `大文件上传` `断点续传`
- **核心要点**：
  - 前端用 Blob.prototype.slice 切分固定大小分片，在 Web Worker 中计算文件 Hash（或抽样 Hash）防阻塞主线程
  - 上传前先调校验接口：文件已存在直接“秒传”；部分存在则返回已上传分片索引实现“断点续传”
  - 前端并发控制上传剩余分片，全部完成后调用合并接口，服务端按序合并并校验最终 Hash
- **参考答法**：先算唯一指纹（抽样或 Worker 增量 SparkMD5），再走“预检 → 并发分片上传（带失败重试）→ 合并”三步。对象存储（如 S3/OSS/Supabase Storage）场景下，更推荐后端签发预签名 URL（Presigned URL）让前端直传云存储，不占业务服务器带宽。
- **面试官连环追问**：
  - 为什么推荐前端通过 Signed URL 直传对象存储，而不是经过 NestJS 后端中转？

### FE-16. 前端遇到 Access Token 过期（401）时，如果同一时刻有 5 个并发接口同时 401，如何实现“只刷新一次 Token”并重放所有请求？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`前端场景` `双Token` `无感刷新`
- **核心要点**：
  - 在请求拦截器里维护一个全局单例 refreshPromise（或 isRefreshing 锁 + 等待队列）
  - 第一个 401 触发 /auth/refresh 并把 Promise 存下来，其余 4 个 401 直接 await 同一个 refreshPromise
  - 刷新成功后更新本地 Token，统一重放挂起的请求；刷新失败则清空队列、登出跳登录页
  - 注意避免 /auth/refresh 自身返回 401 时陷入死循环
- **参考答法**：核心是“单飞模式（Single-flight）”：用一个模块级变量保存正在进行的刷新 Promise。并发请求同时拿到 401 时共享这同一个刷新请求，拿到新 Access Token 后各自替换 Authorization 头重放原请求，并在 finally 中重置刷新 Promise；同时标记重试位防止无限重试。
- **面试官连环追问**：
  - Refresh Token 存 localStorage 还是 httpOnly Cookie 更安全？两者分别防什么攻击？

### FE-17. 浏览器渲染流水线中重排（Reflow）与重绘（Repaint）的区别？如何利用合成层（Composite）优化动画？

- **来源**：通用高频 ｜ **难度**：低 ｜ **标签**：`CSS` `渲染原理` `重排重绘`
- **核心要点**：
  - 重排影响几何尺寸/位置，开销大且会触发后续重绘；重绘只改外观（颜色/阴影）
  - 动画优先用 transform / opacity，直接走 GPU 合成层，跳过 Layout 与 Paint
  - 避免在循环中交替读写 offsetHeight 等几何属性（防强制同步布局 Layout Thrashing）
- **参考答法**：修改宽高、位置等触发 Layout→Paint→Composite，而 transform/opacity 在独立合成层上仅需 Composite，能稳定 60fps。同时要避免过度滥用 will-change 造成显存爆炸，批量 DOM 读写要分离以防止浏览器被迫同步回流。
- **面试官连环追问**：
  - 为什么说现代浏览器里用 transform: translateX 代替 left 做位移动画性能更好？

### FE-18. React 组件什么情况下会重渲染？React.memo / useMemo / useCallback 什么时候该用、什么时候是负优化？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`React` `性能优化` `重渲染`
- **核心要点**：
  - 触发重渲染：自身 state 变化、父组件重渲染、消费的 Context 值变化
  - 组件下沉状态（State Colocation）和 children 透传往往比盲目套 memo 更有效
  - React.memo 对 props 做浅比较，若父组件每次传新引用对象/匿名函数，memo 形同虚设，需配合 useCallback/useMemo
  - React 19 推出的 React Compiler 正逐步自动化这部分细粒度记忆化
- **参考答法**：先通过 React DevTools Profiler 定位真实耗时组件，再优先用结构优化（把频繁变动的 state 下沉到子组件，或用 children 插槽隔离）。只有在子组件渲染开销大且 props 稳定、或作为 useEffect 依赖时，才使用 memo/useMemo/useCallback；对轻量组件滥用反而增加浅比较和内存开销。
- **面试官连环追问**：
  - 为什么把不动的内容作为 children 传给带 state 的父组件，父组件刷新时 children 不会重渲染？

### FE-19. XSS 和 CSRF 有什么区别？在带 Markdown 渲染的 AI 聊天应用里如何防 XSS？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`安全` `认证` `XSS/CSRF`
- **核心要点**：
  - XSS 是注入恶意脚本窃取 Cookie/Token 或冒充操作；CSRF 是诱导用户在已登录态下向目标站发起跨站请求
  - 防 XSS：输出转义、CSP 内容安全策略、敏感 Cookie 设 HttpOnly；Markdown 渲染后用 DOMPurify 清洗 HTML，禁用 javascript: 协议链接
  - 防 CSRF：Cookie 设 SameSite=Lax/Strict、校验 Origin/Referer、关键操作使用自定义 Header（如 Authorization Bearer）
- **参考答法**：AI 应用输出 Markdown/HTML 时极易被 Prompt Injection 诱导输出恶意 `<img onerror=...>` 或 `<a href="javascript:...">`。必须做到：默认不启用 raw HTML 渲染，若需支持 HTML 则经过 DOMPurify 白名单过滤，并配置严格的 CSP 策略；认证采用 Authorization 头或 SameSite+HttpOnly Cookie 防御 CSRF。
- **面试官连环追问**：
  - 设置了 HttpOnly 的 Cookie 能否防住 CSRF？为什么？

### FE-20. 用 React Flow 实现 AI Agent 可视化工作流画布时，数据结构、环检测和节点实时状态如何设计？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`React Flow` `画布` `前端差异化`
- **核心要点**：
  - 持久化数据结构：nodes（id/type/position/data配置）+ edges（source/target/sourceHandle/targetHandle）存为 JSONB
  - 执行前校验：用 Kahn 拓扑排序或 DFS 检测是否存在环（Cycle），并计算合法执行顺序
  - 实时状态反馈：后端 Bull Worker 按节点执行并通过 SSE 推送 node:running/success/failed 事件，前端只按 nodeId 局部更新节点状态高亮，避免整张画布卡顿
- **参考答法**：画布状态与表单配置解耦，保存时将 nodes/edges 序列化入库并支持草稿/发布版本；点击运行时后端先做 DAG 拓扑校验（拒绝成环工作流）再丢进队列，通过 SSE 推送节点级状态和日志，前端根据 nodeId 精准更新对应节点样式和输出抽屉。
- **面试官连环追问**：
  - 画布上有几百个节点时，拖拽一个节点如何避免所有节点跟着重渲染？

### FE-21. Vue 3 响应式系统为什么用 Proxy 替代 Object.defineProperty？reactive / ref / effect / track / trigger 是如何协作的？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Vue 3` `响应式原理` `Proxy`
- **核心要点**：
  - Object.defineProperty 痛点：只能劫持对象已有属性（新增/删除需 $set/$delete）、无法直接监听数组下标与 length、初始化必须递归遍历深层对象性能差
  - Proxy 优势：代理整个对象，原生拦截 13 种操作（增删改查、in、数组变动等），且支持**懒代理**（只有访问到嵌套子对象时才递归包装）
  - 依赖收集三层结构：WeakMap(target) → Map(key) → Set(activeEffect)；读取属性时 track 收集当前 effect，修改属性时 trigger 通知所有依赖 effect 重新执行
  - ref 底层：基本类型无法被 Proxy 代理，所以用带 .value getter/setter 的 RefImpl 对象包装（若 .value 是对象则内部再转 reactive）
- **参考答法**：Proxy 彻底解决了 Vue 2 无法监听属性新增/删除、数组索引变化和深层初始化递归开销三大痛点。核心机制是“WeakMap → Map → Set”三级依赖桶：组件渲染函数本质是一个 effect，读属性触发 Proxy get → track 收集依赖，改属性触发 set → trigger 派发更新并进入异步微任务队列批量刷新 DOM。
- **代码示例**：
```
// 极简 Vue 3 响应式核心骨架
const bucket = new WeakMap();
let activeEffect = null;

function track(target, key) {
  if (!activeEffect) return;
  let depsMap = bucket.get(target) || (bucket.set(target, new Map()), bucket.get(target));
  let deps = depsMap.get(key) || (depsMap.set(key, new Set()), depsMap.get(key));
  deps.add(activeEffect);
}
function trigger(target, key) {
  bucket.get(target)?.get(key)?.forEach(fn => fn());
}
function reactive(obj) {
  return new Proxy(obj, {
    get(target, key, receiver) { track(target, key); return Reflect.get(target, key, receiver); },
    set(target, key, val, receiver) { const ok = Reflect.set(target, key, val, receiver); trigger(target, key); return ok; }
  });
}
```
- **面试官连环追问**：
  - 为什么 Proxy 的 get/set 内部必须配合 Reflect.get(target, key, receiver) 而不是直接 target[key]？（解决对象 getter 内部 this 指向原对象导致漏收集依赖）
  - 为什么依赖桶最外层用 WeakMap 而不是普通 Map？（防内存泄漏，目标对象被回收时桶内记录自动释放）

### FE-22. Vue 3 编译阶段做了哪些核心优化（PatchFlag / 静态提升 / 事件缓存 / Block Tree），为什么比 Vue 2 快很多？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Vue 3` `编译优化` `PatchFlag`
- **核心要点**：
  - PatchFlag（动态标记）：编译模板时给动态节点打位掩码（如 1=TEXT、2=CLASS、8=PROPS），Diff 时只比对被标记的动态部分，跳过静态属性
  - HoistStatic（静态提升）：纯静态节点只创建一次提升到 render 函数外部，每次重渲染直接复用 VNode，不再重复创建和 Diff
  - CacheHandlers（事件缓存）：把 @click="onClick" 缓存起来，避免每次渲染生成新匿名函数导致子组件无效重渲染
  - Block Tree：只收集当前块内的动态子节点形成扁平数组，Diff 复杂度从“跟整棵模板树大小成正比”降为“只跟动态节点数量成正比”
- **参考答法**：Vue 3 最大的性能杀手锏是“编译期动静分离 + 运行期靶向更新”：通过静态提升免去静态节点重建，通过 Block Tree + PatchFlag 让更新直接定位到发生变化的文本或属性，彻底摆脱了传统虚拟 DOM 全树逐层对比的开销。
- **面试官连环追问**：
  - 为什么 React 很难直接照搬 Vue 3 这种模板编译期 PatchFlag 优化？（JSX 过于灵活，所以 React 19 选择了 React Compiler 做自动细粒度记忆化）

### FE-23. Vue 3 的 Composition API（组合式函数）相比 Vue 2 的 Options API + Mixin 解决了哪些痛点？

- **来源**：通用高频 ｜ **难度**：低 ｜ **标签**：`Vue 3` `Composition API` `Mixin`
- **核心要点**：
  - Options API 痛点：同一个业务功能的 data/computed/watch/methods 被拆散在文件各处，组件一大需要反复上下横跳
  - Mixin 痛点：① 属性/方法命名冲突且覆盖规则隐蔽；② 数据来源不明（不知道 this.foo 是哪个 mixin 塞进来的）；③ 多个 mixin 间隐式耦合难重构
  - Composition API 优势：按功能高内聚组织代码；自定义 Hooks（useXxx）显式入参、显式解构返回值（可重命名防冲突）；天然支持完整 TypeScript 类型推导与 Tree Shaking
- **参考答法**：Mixin 属于隐式合并，超过 2 个就变成维护噩梦；Composition API 把逻辑复用变成普通函数调用，入参出参清晰透明、可重命名无冲突、TS 推导丝滑，还能轻松抽离跨组件复用的业务 Hook。
- **面试官连环追问**：
  - Vue 3 的组合式函数（Composable）和 React 自定义 Hook 在使用规则上有什么区别？（Vue setup 只执行一次，没有 React Hooks 不能写在条件判断里的限制，且无闭包陷阱）

### FE-24. React 19 新增的 Actions、useActionState、useFormStatus 和 useOptimistic 分别解决什么业务痛点？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`React 19` `Actions` `useOptimistic`
- **核心要点**：
  - Actions：允许 <form action={fn}> 或 startTransition 直接传入 async 函数，React 自动托管 pending 状态、错误处理与顺序并发协调
  - useActionState：把异步提交的 state、提交函数、isPending 打包成一个 Hook，省去手写 loading / error / result 三件套 useState
  - useFormStatus：让深层提交按钮组件直接读取父级 <form> 的 pending 状态，无需层层 props 透传 isSubmitting
  - useOptimistic：乐观更新，用户点“点赞/收藏/发消息”时立刻在 UI 显示成功态，后端返回失败自动回滚到真实状态
- **参考答法**：React 19 的核心方向是把“异步变更 + 表单提交 + 乐观 UI”标准化为框架级能力。以前写一个带加载态、报错提示和乐观更新的收藏按钮要写一堆 useState 和 try/catch 回滚逻辑，现在用 useActionState + useOptimistic 几行代码就能优雅闭环。
- **面试官连环追问**：
  - React 19 中 forwardRef 为什么可以逐步淘汰了？（ref 可以直接作为普通 prop 传给函数组件）

### FE-25. 微前端（qiankun / Module Federation）解决什么问题？JS 沙箱和 CSS 样式隔离底层怎么实现？

- **来源**：通用高频 ｜ **难度**：高 ｜ **标签**：`微前端` `qiankun` `JS沙箱` `样式隔离`
- **核心要点**：
  - 解决痛点：巨石应用拆分为多团队独立开发、独立部署、技术栈无关（如 Vue + React 共存）的子应用聚合
  - JS 沙箱（防子应用污染全局 window）：① ProxySandbox（现代主流，用 Proxy 给每个子应用造独立 fakeWindow，支持多实例并行）；② SnapshotSandbox（旧浏览器，挂载前拍 window 快照、卸载时还原）
  - CSS 隔离：① Shadow DOM（原生严格隔离，但全局弹窗/antd Portal 易样式丢失）；② Scoped CSS（编译/运行时加属性选择器前缀）；③ BEM / CSS Modules / Tailwind 命名约定
  - Module Federation（Webpack 5 / Vite）：构建级模块共享，省去主子应用重复打包 React/Vue 依赖
- **参考答法**：微前端核心三件事：应用加载路由分发、JS 沙箱隔离、CSS 样式隔离。qiankun 适合跨技术栈老项目聚合，ProxySandbox 通过拦截对 window 的写操作落到子应用自己的 Map 里，读时优先读自己再兜底真实 window，实现多子应用互不干扰。
- **面试官连环追问**：
  - 微前端中主应用和子应用之间怎么通信？如果两个子应用都用了不同版本的 React 怎么避免冲突？

---

## 二、Node.js & NestJS（事件循环 / IoC / AOP / ORM / 安全）

### NODE-01. Node.js 的事件循环（Libuv）有哪些阶段？process.nextTick、Promise.then、setImmediate 和 setTimeout(0) 的执行顺序是什么？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Node.js` `事件循环` `Libuv`
- **核心要点**：
  - 6 个阶段：timers → pending callbacks → idle/prepare → poll（I/O 回调核心）→ check（setImmediate）→ close callbacks
  - 优先级：process.nextTick > Promise.then（微任务）> 宏任务各阶段
  - 主模块顶层 setTimeout(0) 与 setImmediate 顺序不确定（受启动耗时影响）；但在 I/O 回调（poll 阶段）内部，setImmediate 必然先于 setTimeout(0)
- **参考答法**：Node.js 底层由 Libuv 驱动事件循环，网络 I/O 使用操作系统异步多路复用（epoll/kqueue），文件 I/O 和加密/压缩走 Libuv 线程池（默认 4 线程）。Node 11+ 起每个宏任务回调结束后都会清空 nextTick 和 Promise 微任务队列，行为向浏览器对齐。
- **面试官连环追问**：
  - Node.js 是单线程的，为什么还能支撑高并发？什么任务会阻塞 Node.js 事件循环？

### NODE-02. Node.js 线上服务发生内存泄漏（OOM）怎么排查？常见泄漏原因有哪些？

- **来源**：通用高频 ｜ **难度**：高 ｜ **标签**：`Node.js` `内存泄漏` `性能排查`
- **核心要点**：
  - 常见诱因：无上限全局 Map/数组缓存、未清理的定时器/事件监听器、闭包持有大对象、未释放的 SSE/WS 连接列表
  - 排查步骤：监控 process.memoryUsage()（关注 heapUsed/rss 持续只升不降）→ 间隔抓取 2-3 份 Heap Snapshot（--inspect 或 heapdump）→ Chrome DevTools Comparison 对比增长最快的构造函数与 Retainers 引用链
  - CPU 飙高则用 --cpu-prof / Clinic.js Flame 找热点函数
- **参考答法**：线上排查 OOM 先看监控曲线确认是堆内泄漏（heapUsed）还是堆外 Buffer/C++ 泄漏（rss - heapTotal）；然后复现或在线抓两份堆快照做 Diff，顺着 Retainers 链找到阻止 GC 回收的根引用。全栈项目里最常见的是本地内存缓存忘设 LRU 上限、以及 SSE/Socket 断开时忘从 Map 里 delete 连接。
- **面试官连环追问**：
  - V8 的垃圾回收（新生代 Scavenge + 老生代 Mark-Sweep-Compact）大致怎么工作？

### NODE-03. Node.js 的 Stream（流）有什么优势？什么是背压（Backpressure），pipeline 如何解决它？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Node.js` `Stream` `背压`
- **核心要点**：
  - 流式分块读写避免把大文件一次性加载进内存导致 OOM，同时降低首字节延迟
  - 背压：上游读得太快、下游写得太慢，数据积压在内存缓冲区里撑爆内存
  - stream.pipeline() 自动处理背压（pause/resume）并在任一环节出错时统一销毁所有流，防止句柄泄漏
- **参考答法**：处理大文件上传下载、CSV 批量导入导出或大模型流式响应转发时必须用 Stream。如果直接监听 data 往目标流 write 而不看返回值，下游消化不过来就会内存暴涨；使用 stream.pipeline 自动感知 highWaterMark 暂停上游，还能安全回收错误流。
- **面试官连环追问**：
  - Buffer 分配的内存算在 V8 堆内存里吗？

### NODE-04. Node.js 的 Cluster、child_process、Worker Threads 有什么区别？分别适合什么场景？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Node.js` `多进程` `Worker Threads`
- **核心要点**：
  - Cluster：多进程共享同一端口，充分利用多核 CPU 提升 HTTP 并发吞吐（容器场景通常改由 K8s/Docker 多副本替代）
  - Worker Threads：同一进程内的多线程，共享内存（SharedArrayBuffer），适合 CPU 密集型计算（图片处理、加密、文档解析）不阻塞事件循环
  - child_process：拉起外部命令或独立脚本（如调用 ffmpeg/Python CLI）
- **参考答法**：I/O 密集型服务用多副本/Cluster 吃满多核；如果单请求里出现重 CPU 计算（如同步解析大文件/复杂算法），应卸载到 Worker Threads 或直接扔进 Bull 队列交给独立 Worker 进程，甚至拆成 Python/Go 微服务。
- **面试官连环追问**：
  - Docker 容器内为什么不建议在 Node.js 前再套一层 PM2 Cluster？

### NODE-05. NestJS 的 IoC（控制反转）与 DI（依赖注入）是怎么实现的？Provider 的作用域有哪些？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`NestJS` `IoC` `依赖注入`
- **核心要点**：
  - 基于 TypeScript 装饰器 + reflect-metadata（design:paramtypes）在启动期收集类依赖并由 IoC 容器统一实例化与注入
  - 三种 Scope：DEFAULT（全局单例，性能最好）、REQUEST（每请求新建，沿依赖链传染，开销大）、TRANSIENT（每次注入新建）
  - 循环依赖用 forwardRef(() => Service) 或抽取公共服务解耦（更推荐后者）
- **参考答法**：开发者不再手动 new Service()，而是声明 @Injectable() 并在构造函数声明依赖，NestJS 启动时构建依赖图自动组装单例。生产中尽量保持默认单例，不要轻易把高频服务改成 REQUEST 作用域，否则每次请求都会重建整条依赖链的对象造成 GC 压力。
- **面试官连环追问**：
  - 如何在 NestJS 单例 Service 中获取当前请求的 traceId / 用户上下文而不改成 REQUEST 作用域？（提示：AsyncLocalStorage）

### NODE-06. NestJS 中 Middleware、Guard、Interceptor、Pipe、Exception Filter 的执行顺序和各自职责是什么？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`NestJS` `AOP` `请求生命周期`
- **核心要点**：
  - 顺序：Middleware → Guard → Interceptor(前) → Pipe → Controller/Service → Interceptor(后) → Exception Filter（异常支线）
  - Guard：能否进（认证/授权/限流）；Pipe：数据转换与 DTO 校验；Interceptor：前后切面（统一包装、日志、超时、幂等、缓存）；Filter：异常兜底统一格式
- **参考答法**：NestJS 的 AOP 切面分工非常清晰：Middleware 贴近底层框架不感知路由处理器；Guard 有 ExecutionContext 可读 Reflector 元数据做鉴权；Pipe 在 Guard 通过后才执行，避免未登录请求浪费参数校验；Interceptor 用 RxJS 包裹 Handler 前后；任何环节抛错最终都汇总到 Exception Filter。
- **面试官连环追问**：
  - 如果 Guard 抛出了 UnauthorizedException，Interceptor 的后置逻辑还会执行吗？Filter 呢？

### NODE-07. NestJS 的动态模块（forRoot / forRootAsync / forFeature）和 @Global() 有什么区别与应用场景？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`NestJS` `DynamicModule` `模块化`
- **核心要点**：
  - forRoot：根模块全局初始化配置（如 ConfigModule、RedisModule、TypeOrmModule）
  - forRootAsync：依赖 ConfigService 异步读取环境变量后再初始化连接
  - forFeature：子业务模块按需注册局部实体/队列（如 TypeOrmModule.forFeature([User])）
  - @Global() 让导出 Provider 全局可见，但应克制，仅用于 Redis/Logger/Config 等真正基础设施
- **参考答法**：静态模块元数据写死，动态模块本质是返回 DynamicModule 对象的工厂函数，允许按配置动态组装 Providers。业务模块应显式 imports 保持依赖清晰，只有通用底层设施才标 @Global()。
- **面试官连环追问**：
  - NestJS 中 useClass、useValue、useFactory、useExisting 四种自定义 Provider 分别怎么用？

### NODE-08. NestJS 底层选 Fastify 还是 Express？切换时有哪些实际差异和注意点？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`NestJS` `Fastify` `Express`
- **核心要点**：
  - Fastify 吞吐量更高（基于 fast-json-stringify schema 序列化与更低路由开销），内置 pino 高性能日志
  - Express 生态中间件最丰富，Passport 等老牌库默认按 Express Request/Response 编写
  - 切换注意点：Request/Response 对象 API 不同（如 reply.send vs res.json）、multipart 文件上传插件不同、TS 需扩展 FastifyRequest 类型
- **参考答法**：对性能要求高且使用现代插件时选 Fastify，追求零兼容成本对接大量老中间件时选 Express。两者通过 NestJS 的平台适配器抽象，业务代码尽量依赖装饰器和 ExecutionContext，减少直接操作底层 req/res。
- **面试官连环追问**：
  - 在 NestJS Controller 里直接注入 @Res() 会导致什么坑？（提示：passthrough）

### NODE-09. Prisma 和 TypeORM 在 NestJS 项目里怎么选？各自的优势和痛点是什么？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`ORM` `Prisma` `TypeORM`
- **核心要点**：
  - Prisma：schema.prisma 声明式建模 + 自动生成极强类型安全的 Client + 迁移体验丝滑；痛点是复杂动态多表聚合 SQL 不如 QueryBuilder 灵活（需 $queryRaw）
  - TypeORM：贴近传统 Java/ActiveRecord/DataMapper 风格，QueryBuilder 写复杂 JOIN/分组灵活；痛点是类型推导弱、装饰器易踩坑、关系查询易漏写 relations
  - 选型：现代全栈 TS/Next.js/快速迭代优先 Prisma（或 Drizzle）；已有复杂遗留 SQL 体系可用 TypeORM
- **参考答法**：我在 nest-admin 用过 TypeORM，在 Color 11 用了 Prisma。Prisma 最大的爽点是改完 schema 生成的 TS 类型直接跟数据库对齐，基本消灭拼错字段名和漏选列；TypeORM 的 QueryBuilder 在后台复杂筛选统计时更自由，但需要自己严守 Migration 和事务 manager 纪律。
- **面试官连环追问**：
  - Prisma 事务（$transaction）有哪两种写法？交互式事务要注意什么超时问题？

### NODE-10. NestJS 全局 ValidationPipe 中 whitelist、forbidNonWhitelisted、transform 分别解决什么问题？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`NestJS` `ValidationPipe` `安全`
- **核心要点**：
  - whitelist: true 自动剥离 DTO 中未声明的多余字段，防止批量赋值漏洞（Mass Assignment，如恶意传 role: "admin"）
  - forbidNonWhitelisted: true 在出现多余字段时直接拒绝请求（400/422）
  - transform: true 按 DTO 类型把原始 plain JSON / query 字符串转为类实例及对应类型（如 string → number）
- **参考答法**：前端传参永远不可信。打开 whitelist 是安全底线，避免用户构造多余字段篡改数据库敏感列（如余额、角色）；打开 transform 省去手写 Number(id) 转换，但要注意隐式转换对布尔字符串 "false" 转 true 的经典坑。
- **面试官连环追问**：
  - DTO 校验和数据库约束（UNIQUE / NOT NULL）为什么缺一不可？

### NODE-11. NestJS 服务的优雅停机（Graceful Shutdown）怎么实现？为什么发版时不能直接 kill -9？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`NestJS` `优雅停机` `生命周期`
- **核心要点**：
  - 直接 kill -9 会打断正在处理的 HTTP 请求、未提交的事务、正在执行的 Bull 任务，造成数据不一致
  - 开启 app.enableShutdownHooks() 监听 SIGTERM/SIGINT，停止接收新请求，等待存量请求完成
  - 在 onModuleDestroy / onApplicationShutdown 中关闭数据库连接池、Redis、Bull Worker 和 SSE 长连接
- **参考答法**：容器滚动发版时会先发 SIGTERM，给一定宽限期（如 30s）后再 SIGKILL。NestJS 开启 enableShutdownHooks 后会按逆序触发模块销毁钩子，确保正在执行的数据库事务和队列任务安全落盘后再退出进程。
- **面试官连环追问**：
  - 如果接口里有长耗时 SSE 连接，优雅停机时如何通知客户端重连？

### NODE-12. JWT 既然号称“无状态”，为什么企业级后台（甚至全栈项目）往往还要配合服务端存储（Redis/DB）？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`认证授权` `JWT` `安全`
- **核心要点**：
  - JWT 验签只能证明“没被篡改、没过期”，无法证明“此刻仍有效”
  - 纯无状态 JWT 无法实现：主动登出立即作废、改密/封号全端踢下线、单点登录互踢、降权实时生效
  - 折中方案：短命 Access Token（15min~2h）+ 服务端记录 Refresh Token / 黑名单 / 密码版本号 PV
- **参考答法**：无状态的是 JWT 的格式，有状态的是业务撤回策略。如果只靠签名，用户被禁用或登出后旧票在过期前依然能访问。工程上常用“短 Access + 服务端可控 Refresh 轮转 + Redis 黑名单/PV”在性能与可控性之间取平衡。
- **面试官连环追问**：
  - JWT 的 Header 和 Payload 是加密的吗？里面绝对不能放什么？

### NODE-13. RBAC 和 ABAC 权限模型有什么区别？如何设计“功能权限 + 数据权限”？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`认证授权` `RBAC` `ABAC`
- **核心要点**：
  - RBAC：用户 → 角色 → 权限（菜单/按钮/接口码），结构清晰适合大多数后台
  - ABAC：基于属性（用户部门、资源归属人、时间、环境）动态判定，更灵活
  - 数据权限（行级）：在业务查询里自动注入过滤条件（仅看本人 / 本部门 / 本部门及子部门 / 全部），防水平越权（IDOR）
- **参考答法**：RBAC 解决“能不能调这个接口”，而“能不能看/改 id=123 这条记录”属于行级数据权限（防水平越权）。后端任何按 ID 查改删接口，除校验 @Perm 权限码外，还必须校验 resource.userId === currentUser.uid 或数据范围条件。
- **面试官连环追问**：
  - 什么是水平越权和垂直越权？代码里最容易在哪里漏防？

### NODE-14. 用户密码为什么不能明文存储、也不能只用 MD5 + 盐？工业界标准做法是什么？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`安全` `密码存储` `加密`
- **核心要点**：
  - 哈希单向不可逆；每用户独立随机盐（salt）让相同密码哈希不同，防彩虹表
  - MD5/SHA256 设计目标是快，现代 GPU 每秒可暴力枚举数十亿次，加盐也挡不住针对性离线破解
  - 工业标准：Argon2id（首选）或 bcrypt / scrypt，属于故意算慢且可调成本因子（cost）的抗 GPU 慢哈希
- **参考答法**：如果数据库泄露，MD5 加盐很容易被显卡几小时跑出弱口令。bcrypt/Argon2 内置随机盐且消耗可控的 CPU/内存时间（如单次 100ms），正常登录用户无感，但攻击者暴力枚举成本暴涨数百万倍。
- **面试官连环追问**：
  - 对称加密（AES）、非对称加密（RSA）和哈希（SHA/bcrypt）分别用在什么场景？

### NODE-15. 前后端分离项目中，如何设计规范的 API 响应信封、错误码与分页契约？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`API 设计` `RESTful` `错误处理`
- **核心要点**：
  - 统一响应信封：{ code, message, data, requestId }，成功与失败结构一致
  - HTTP 状态码表达传输/认证语义（401 未登录、403 无权限、422 参数错、429 限流、500 服务异常），业务错误码细分具体原因
  - 生产环境 500 必须屏蔽内部堆栈和 SQL 细节，仅返回 requestId 供日志定位
- **参考答法**：把规范固化到 TransformInterceptor 和全局 ExceptionFilter 里，业务代码只管返回纯数据或抛 BusinessException(ErrorEnum.XXX)。分页统一返回 items + meta（total/page/pageSize），大数据量深分页场景改用游标分页（cursor）。
- **面试官连环追问**：
  - 为什么移动端无限滚动列表（如衣柜/消息流）更适合游标分页而不是 OFFSET/LIMIT？

### NODE-16. Node.js 中 uncaughtException 和 unhandledRejection 如何处理？捕获后进程应该继续运行还是退出？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Node.js` `异常捕获` `稳定性`
- **核心要点**：
  - unhandledRejection（未捕获 Promise 拒绝）和 uncaughtException（未捕获同步异常）在现代 Node 版本默认导致进程崩溃
  - 监听它们主要用于：记录完整错误日志与告警 + 触发优雅停机
  - 官方最佳实践：uncaughtException 后应用状态可能已损坏，不能假装无事继续跑，应停止接新请求并在超时后退出，交由 Docker/K8s 拉起新实例
- **参考答法**：业务异常必须在路由层被 ExceptionFilter 接住；一旦逃逸到 process 级 uncaughtException，说明存在未知程序 Bug 或资源状态损坏，正确姿势是刷完日志、上报监控后优雅重启，而不是硬扛。
- **面试官连环追问**：
  - 为什么 try/catch 抓不到 setTimeout 回调里的 throw，却能抓到 async/await 里的 reject？

### NODE-17. 全栈项目中单元测试、集成测试、E2E 测试怎么分层？如何测试依赖数据库和 Redis 的 Service？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`工程化` `测试` `Vitest`
- **核心要点**：
  - 测试金字塔：核心纯逻辑（规则引擎/权限计算/状态机）写大量快速单测；API 链路写集成测试；关键主流程写少量 E2E
  - 单测通过 Mock Repository / Mock Redis 隔离外部依赖，毫秒级运行（如 Vitest）
  - 集成测试用 Testcontainers 或独立测试库，每个用例后回滚事务或清理表数据
- **参考答法**：把核心业务规则（如穿搭推荐引擎、额度计算、状态流转校验）抽成纯函数或低耦合 Service，用 Vitest 跑毫秒级单测覆盖边界条件；涉及 SQL 约束、事务回滚和 Guard 链路的部分，再补关键路径的集成测试。
- **面试官连环追问**：
  - 在 NestJS 中如何用 @nestjs/testing 的 TestingModule 替换掉真实的第三方 AI/支付 Provider？

### NODE-18. CommonJS 和 ES Modules（ESM）的核心差异是什么？pnpm 为什么比 npm/yarn 更适合 Monorepo？

- **来源**：通用高频 ｜ **难度**：低 ｜ **标签**：`Node.js` `ESM/CJS` `Monorepo`
- **核心要点**：
  - CJS 是运行时同步加载、值的拷贝；ESM 是编译期静态解析、值的只读引用（支持 Tree Shaking 和顶层 await）
  - pnpm 采用内容寻址全局存储 + 硬链接/符号链接，省磁盘、安装快
  - pnpm 严格的 node_modules 结构杜绝幽灵依赖（Phantom Dependencies），workspace:* 协议原生支持 Monorepo 包互引
- **参考答法**：Monorepo 下用 pnpm workspace 管理 apps/api、apps/web 和 packages/shared，既能避免子包偷偷引用未声明的幽灵依赖导致上线报错，又能极速安装并统一构建顺序。
- **面试官连环追问**：
  - 什么是“幽灵依赖”？为什么它在 npm 扁平化 node_modules 里容易埋雷？

---

## 三、数据库 & Redis（索引 / 事务 / N+1 / 缓存 / 分布式锁 / 限流幂等）

### DB-01. InnoDB 为什么选择 B+ 树做索引而不是哈希表或二叉树？聚簇索引和二级索引有什么区别？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`MySQL` `索引` `B+树`
- **核心要点**：
  - B+ 树矮胖（3-4 层存千万行）磁盘 I/O 次数极少；非叶子节点只存 key 不存数据，单页能放更多索引项；叶子节点双向链表天然支持范围查询和排序
  - 哈希表不支持范围查询（>、<、BETWEEN）和最左前缀匹配
  - 聚簇索引（主键）叶子节点存整行数据；二级索引叶子节点存主键值，查非索引列需“回表”
- **参考答法**：数据库瓶颈在磁盘 I/O，B+ 树把每页塞满键值降低树高，并用叶子链表高效扫描范围数据。理解二级索引存主键就能立刻明白：为什么主键要尽量短且递增（减少二级索引体积与页分裂），以及为什么覆盖索引（Using index）能免去回表大幅提速。
- **面试官连环追问**：
  - 为什么一般不建议用无序 UUIDv4 做 MySQL InnoDB 的自增主键？UUIDv7 解决了什么问题？

### DB-02. 联合索引 (a, b, c) 的最左前缀原则是什么？哪些常见 SQL 写法会导致索引失效？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`MySQL` `联合索引` `最左前缀`
- **核心要点**：
  - 生效：a、(a,b)、(a,b,c)；跳过 a 直接查 b 或 c 通常无法走该索引；遇到范围查询（>、<）时，其右侧列无法继续用索引精确查找
  - 常见失效：对索引列做函数/计算（YEAR(created_at)=2026）、前导模糊 LIKE "%abc"、隐式类型转换（字符串列传数字）、OR 条件中有未建索引列
- **参考答法**：联合索引底层先按 a 排、a 相同再按 b 排，因此必须从最左列开始匹配。建联合索引时通常把等值查询列、高选择性（区分度高）列放前面，范围查询和排序列放后面；排查是否走索引永远以实际 EXPLAIN 结果为准。
- **面试官连环追问**：
  - 什么是索引下推（ICP，Index Condition Pushdown）？它在 (a, b) 索引里起了什么作用？

### DB-03. 一个分页列表接口越来越慢，你怎么用 EXPLAIN 和慢查询排查并优化？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`MySQL` `EXPLAIN` `慢查询`
- **核心要点**：
  - 先看慢查询日志或开启 ORM SQL 日志，抓出真实 SQL 跑 EXPLAIN（重点看 type、key、rows、Extra）
  - type 警惕 ALL（全表扫）和 index；Extra 警惕 Using filesort 和 Using temporary
  - 深分页（LIMIT 100000, 20）瓶颈在于回表丢弃前 10 万行：改用游标分页（WHERE id > lastId LIMIT 20）或延迟关联（先覆盖索引捞 20 个 id 再 JOIN 回表）
- **参考答法**：排查四步：抓慢 SQL → EXPLAIN 看是否走对索引和回表行数 → 补联合覆盖索引或改写 SQL → 深分页场景改为游标分页（基于 id/created_at）或延迟关联。顺便检查有没有隐藏的 N+1 和大字段（TEXT/JSON）在列表里被无脑 SELECT *。
- **面试官连环追问**：
  - 为什么列表接口尽量不要 SELECT *？和覆盖索引有什么关系？

### DB-04. 数据库事务的 ACID 分别是什么？MySQL 默认隔离级别是什么，解决了哪些并发读问题？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`数据库` `事务` `隔离级别`
- **核心要点**：
  - ACID：原子性（Undo Log）、一致性（最终目标）、隔离性（MVCC + 锁）、持久性（Redo Log）
  - 并发读问题：脏读、不可重复读、幻读
  - MySQL InnoDB 默认 Repeatable Read（可重复读），快照读靠 MVCC，当前读（FOR UPDATE / UPDATE）靠 Next-Key Lock（行锁+间隙锁）防幻读；PostgreSQL 默认 Read Committed
- **参考答法**：事务保证多步操作要么全成要么全回滚。需要特别注意：MySQL 和 PostgreSQL 默认隔离级别不同（RR vs RC），且长事务会拖住 MVCC 历史版本和连接池，因此事务内严禁夹杂外部 HTTP/AI 调用或慢文件 I/O。
- **面试官连环追问**：
  - 为什么说在事务里调用第三方 API（如 LLM 或支付网关）是大忌？应该怎么拆分？

### DB-05. 并发更新同一条记录（如扣减 Token 额度、防止重复发布公告）时，悲观锁和乐观锁怎么选？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`数据库` `乐观锁` `悲观锁`
- **核心要点**：
  - 悲观锁：SELECT ... FOR UPDATE 在事务内加行锁，适合写冲突激烈、必须强串行的场景（如扣款）
  - 乐观锁 / 条件更新：UPDATE t SET status=1, version=version+1 WHERE id=? AND status=0 AND version=?，判断 affectedRows === 1
  - 额度扣减最简洁原子写法：UPDATE user_quota SET used = used + ? WHERE user_id = ? AND (total - used) >= ?
- **参考答法**：读多写少或状态机流转（草稿→发布）优先用条件更新（CAS 思想），无锁等待且吞吐高，看影响行数就能判断是不是并发抢输了；强一致性高频竞争写（如热账户扣余额）用事务内 FOR UPDATE 行锁，且必须走索引防止行锁升级为表锁。
- **面试官连环追问**：
  - MySQL 执行 UPDATE ... WHERE 非索引列 时会锁行还是锁表？

### DB-06. 什么是 N+1 查询问题？除了循环里查库，还有哪些隐蔽形态？怎么彻底解决？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`ORM` `N+1` `性能优化`
- **核心要点**：
  - 1 次查主列表 + N 次逐条查关联数据，慢在每条 SQL 的网络往返与解析固定税
  - 隐蔽形态：递归查树（每层查子节点）、Promise.all(list.map(async => 查库)) 并发扇出瞬间打满连接池
  - 解法：聚合统计用 JOIN + GROUP BY；带关联实体用 leftJoinAndSelect / include；批量场景用 IN (...) 一次捞回内存分组
- **参考答法**：心法是“绝不在循环或递归里发 SQL”。本地数据只有几条时 N+1 毫无感知，一旦上线到几百行接口就雪崩。开启开发期 SQL 计数日志或慢日志，配合 JOIN / IN 批量查询 + 内存建树即可根治。
- **面试官连环追问**：
  - LEFT JOIN 做计数统计时，COUNT(*) 和 COUNT(右表.id) 有什么区别？

### DB-07. PostgreSQL 和 MySQL 在现代全栈 / AI 项目中怎么选？PostgreSQL 有哪些杀手级特性？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`PostgreSQL` `MySQL` `选型`
- **核心要点**：
  - PostgreSQL 原生 JSONB + GIN 索引、数组类型、更强的 CTE/窗口函数、更严格的 SQL 标准
  - AI 时代最大优势：pgvector 扩展直接在一个库里做业务关系查询 + 向量相似度检索，无需单独运维 Milvus/Pinecone
  - MySQL 在国内传统业务和中小后台生态极成熟；新做 AI 全栈项目首选 PostgreSQL
- **参考答法**：如果项目需要存半结构化数据（如工作流 nodes/edges JSON、衣物多维属性）或未来要上 RAG 向量检索，PostgreSQL 是绝对首选——JSONB 建 GIN 索引和 pgvector 混合检索都能在一个事务和一套连接池里搞定。
- **面试官连环追问**：
  - pgvector 里 IVFFlat 和 HNSW 两种向量索引如何取舍？

### DB-08. 为什么生产环境严禁开启 TypeORM synchronize: true？规范的数据库变更（Migration）流程是什么？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`数据库` `Migration` `DDL`
- **核心要点**：
  - synchronize 在启动时按代码自动改表，改列名可能变成“删旧列+建新列”直接丢数据，且改表锁表不可控
  - Migration 将每次 DDL 版本化、可 Code Review、可追踪执行记录、支持 up/down 演进
  - 线上变更原则：加列设默认值/可空，改名或删列采用“双写过渡 → 切读 → 下线旧列”的向后兼容发布
- **参考答法**：生产库的数据是资产，DDL 必须像代码一样版本化受控。通过 Migration 文件记录变更，在发版前由 CI/CD 或 DBA 审核执行，并遵循“先扩后缩”原则保证滚动发布期间新旧版本代码都能兼容同一份表结构。
- **面试官连环追问**：
  - 对一张几千万行的大表加字段或加索引，怎么避免锁表影响线上业务？

### DB-09. Redis 常见 5 种基础数据结构及 ZSet/Bitmap/HyperLogLog 分别适合什么业务场景？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Redis` `数据结构` `应用场景`
- **核心要点**：
  - String：缓存 JSON、Token、计数器（INCR 限流）、分布式锁（SET NX EX）
  - Hash：对象属性（用户信息/购物车），支持单字段读写省序列化
  - List：简单队列、最新消息列表（LPUSH + LTRIM）
  - Set：标签、共同好友、去重；ZSet：排行榜、延迟队列（score=时间戳）、滑动窗口限流
- **参考答法**：选型看读写模式：整存整取用 String；局部字段高频更新用 Hash；需要按分数排序或时间窗口范围删查（如滑动窗口限流、Bull 延迟任务）用 ZSet；超大基数 UV 统计用 HyperLogLog，日活签到用 Bitmap。
- **面试官连环追问**：
  - Redis 是单线程的，为什么 QPS 能轻松达到 10 万级？

### DB-10. 缓存穿透、缓存击穿、缓存雪崩的区别是什么？各自如何解决？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Redis` `缓存穿透` `缓存击穿` `缓存雪崩`
- **核心要点**：
  - 穿透（查根本不存在的 Key，缓存和 DB 都没有）：缓存空对象/空数组（短 TTL）+ 参数校验 + 布隆过滤器
  - 击穿（单个热点 Key 过期瞬间大量并发打穿 DB）：互斥锁（SET NX）只放一个线程回源重建缓存，或热点数据逻辑过期异步续期
  - 雪崩（大量 Key 同时过期或 Redis 宕机）：TTL 加随机抖动打散过期时间 + Redis 主从哨兵/集群高可用 + 接口限流降级
- **参考答法**：一句话区分：穿透是“查无此人”，击穿是“顶流单点失效”，雪崩是“集体失效或 Redis 挂了”。中小项目最实用的组合拳是：空值短缓存防穿透 + 合理随机 TTL 防雪崩 + 热点数据互斥锁防击穿。
- **面试官连环追问**：
  - 缓存空对象（比如把不存在的 ID 缓存 60 秒）有什么副作用？怎么规避？

### DB-11. 如何保证 MySQL/PG 与 Redis 的缓存一致性？为什么通常是“先更新数据库，再删除缓存”而不是“更新缓存”？

- **来源**：通用高频 ｜ **难度**：高 ｜ **标签**：`Redis` `缓存一致性` `Cache-Aside`
- **核心要点**：
  - 删除而非更新：避免并发写导致旧值覆盖新值，且冷数据不会白做无用序列化
  - 先更库再删缓存（Cache-Aside）：读时未命中再回源重建；比“先删缓存再更库”出现脏数据的窗口小得多
  - 兜底手段：所有业务缓存必带 TTL 保证最终一致性；删除失败可重试或通过 MQ/Binlog 异步补偿
- **参考答法**：工程上 95% 的场景用 Cache-Aside（先更新 DB，再删缓存 + 合理 TTL 兜底）就够了。读并发与写并发极端交错虽有极小概率脏读，但在“写完删缓存”下需要“读未命中→写更新→写删缓存→旧读回写”严苛时序才会发生；若业务强一致要求极高，可加延迟双删或直接不走缓存。
- **面试官连环追问**：
  - 如果删缓存这一步因为网络抖动失败了怎么办？

### DB-12. 如何用 Redis 实现一个正确的分布式锁？为什么不能用 SETNX + EXPIRE 两条命令？释放锁为什么要校验 value + Lua？

- **来源**：通用高频 ｜ **难度**：高 ｜ **标签**：`Redis` `分布式锁` `Lua`
- **核心要点**：
  - 加锁必须原子：SET lockKey uniqueVal NX EX 30（两条命令中间若进程崩溃会死锁）
  - 防误删：value 存请求唯一 UUID，释放时校验 value 归属才 DEL，避免业务超时锁自动过期后误删别人刚拿到的锁
  - 校验 + 删除也必须原子：用 Lua 脚本在 Redis 单线程内一次性执行 GET 对比 + DEL
- **参考答法**：分布式锁四大要素：互斥（NX）、防死锁（EX 过期时间）、防误删（唯一 owner value）、原子释放（Lua 脚本）。如果业务耗时可能超过锁 TTL，还需要看门狗（Watchdog）定时续期，或者在数据库层配合唯一约束/乐观锁做最终防线。
- **面试官连环追问**：
  - 如果 Redis 主节点加锁成功后还没来得及同步给从节点就宕机了，从节点升主会导致什么问题？怎么看 Redlock？

### DB-13. 常见的接口限流算法有哪些？如何用 Redis 实现分布式滑动窗口限流？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Redis` `限流` `滑动窗口`
- **核心要点**：
  - 4 种算法：固定窗口（临界突刺问题）、滑动窗口（精确平滑）、漏桶（恒定速率整形）、令牌桶（允许适度突发流量）
  - Redis 滑动窗口实现：ZSet 以当前时间戳为 score，Lua 脚本原子执行 ZREMRANGEBYSCORE 删窗口外记录 → ZCARD 判是否超限 → ZADD 写入当前请求 + EXPIRE
  - 限流维度：IP（防未登录刷接口）、userId + 接口/模型（防刷 AI 额度），超限返回 HTTP 429
- **参考答法**：NestJS 自带 ThrottlerGuard 默认用内存存储，多实例部署时限流会失效，必须换成 Redis 存储。对 AI 对话、短信/验证码等高成本接口，用 Redis 滑动窗口或令牌桶按 userId + 路由精准限流最稳妥。
- **面试官连环追问**：
  - 固定窗口限流“临界点双倍突发流量”是怎么发生的？

### DB-14. 什么是接口幂等性？如何用 Redis 实现防重复提交（Idempotence-Key），怎么避免并发竞态？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Redis` `幂等` `防重提交`
- **核心要点**：
  - 幂等：同一请求执行一次和执行 N 次对系统产生的副作用一致（如重复点击创建/支付/提交 AI 任务不会扣两次钱或建两条记录）
  - 实现：前端生成唯一 Idempotence-Key（或按 userId+路径+body 哈希），服务端拦截器用原子命令 SET key "processing" NX EX 60 抢占
  - 注意坑点：不能先 GET 再 SET（并发两请求同时 GET 为 null 都会放行）；执行成功后可保留结果短时间，若系统异常则 DEL key 允许重试
- **参考答法**：幂等拦截器最核心的是用 SET NX EX 把“判重+占位”合成一条原子命令。如果抢占失败，直接返回“请勿重复提交”或返回上次缓存的结果；如果业务本身是数据库写入，最终仍应配合数据库唯一索引做底线兜底。
- **面试官连环追问**：
  - 如果用户故意不带 Idempotence-Key，服务端按请求体哈希做幂等会有什么边界问题？

### DB-15. Redis 的 RDB 和 AOF 持久化有什么区别？生产环境通常怎么配？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Redis` `持久化` `RDB/AOF`
- **核心要点**：
  - RDB：定时全量内存快照（bgsave fork 子进程），文件小恢复快，但会丢最后一次快照后的数据
  - AOF：追加记录每条写命令（everysec 最多丢 1 秒数据），文件大恢复慢，需定期 rewrite 压缩
  - 生产标配：Redis 4.0+ 混合持久化（aof-use-rdb-preamble yes），AOF 重写时头部存 RDB 快照、尾部追加增量命令，兼顾安全与恢复速度
- **参考答法**：纯缓存场景可以只开 RDB 甚至关闭持久化换性能；但如果 Redis 里同时跑了 Bull 任务队列、限流/会话状态，必须开启 AOF（everysec）或混合持久化，并把队列/缓存尽量拆分实例避免互相影响。
- **面试官连环追问**：
  - Redis 内存满了（达到 maxmemory）会怎么样？常用淘汰策略有哪些？

### DB-16. 什么是 Redis 的 BigKey（大 Key）和 HotKey（热 Key）？为什么生产禁止使用 KEYS *？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Redis` `大Key` `热Key`
- **核心要点**：
  - BigKey：单个 value 过大（如 String > 10KB 或 Hash/List 元素上万），会阻塞单线程、打满网卡、DEL 时卡顿（应改用 UNLINK 异步删除）
  - HotKey：单个 Key QPS 极高打爆单个分片（可用本地二级缓存 + 读写分离或 Key 加后缀打散）
  - KEYS * 是 O(N) 全量遍历，百万 Key 时直接卡死整个 Redis，生产必须用游标分批的 SCAN
- **参考答法**：排查可用 redis-cli --bigkeys / --hotkeys 或 slowlog。设计 Key 时就要预防：列表/权限不要无限膨胀，批量清理一律用 SCAN 配合 UNLINK，严禁在业务代码里写 redis.keys("*")。
- **面试官连环追问**：
  - DEL 和 UNLINK 删除一个大 Key 时有什么区别？

### DB-17. 数据库连接池的作用是什么？连接池耗尽（Too many connections / acquire timeout）怎么排查？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`数据库` `连接池` `高并发`
- **核心要点**：
  - 复用 TCP 连接和认证开销，同时限制数据库最大并发连接数保护 DB 不被压垮
  - 耗尽常见原因：长事务/慢 SQL 霸占连接不还、事务里夹了外部 HTTP/AI 调用、Promise.all 并发扇出（N+1）、忘了释放手动借出的 QueryRunner
  - 排查：看数据库 SHOW PROCESSLIST / pg_stat_activity 定位活跃和 idle in transaction 连接，缩小事务范围、优化慢查询、限流
- **参考答法**：连接池不是越大越好，一般单机 10~20 个连接就够高吞吐，关键是让每条 SQL 毫秒级执行完立刻归还连接。把外部调用移出事务、消灭并发 N+1 才是根治连接池耗尽的正道。
- **面试官连环追问**：
  - PostgreSQL 中看到大量 "idle in transaction" 连接通常是什么代码 Bug 导致的？

### DB-18. 数据库做软删除（deleted_at）时，和唯一索引（如 username / 手机号）冲突了怎么处理？

- **来源**：通用高频 ｜ **难度**：低 ｜ **标签**：`数据库` `软删除` `唯一索引`
- **核心要点**：
  - 直接建 UNIQUE(username) 会导致用户注销软删后无法重新注册
  - MySQL 解法：deleted_at 默认 0（时间戳存毫秒），建联合唯一索引 UNIQUE(username, deleted_at)；或加生成列
  - PostgreSQL 最优雅解法：部分唯一索引 CREATE UNIQUE INDEX ... ON users(username) WHERE deleted_at IS NULL
- **参考答法**：PostgreSQL 原生支持带 WHERE 条件的部分唯一索引，只对未删除记录强约束唯一，极其优雅；MySQL 里因为多个 NULL 在唯一索引里不冲突，所以需要把未删除的 deleted_at 约定为 0 或用生成列配合联合唯一索引。
- **面试官连环追问**：
  - 软删除表数据量越来越大后，对查询性能有什么影响？怎么归档？

### DB-19. Redis 的 Pipeline 和 Lua 脚本有什么区别？各自适合什么场景？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Redis` `Pipeline` `Lua`
- **核心要点**：
  - Pipeline：客户端把多条命令打包一次网络往返发给 Redis，减少 RTT，但**不保证原子性**（中间可能穿插其他客户端命令）
  - Lua 脚本：在 Redis 单线程内**原子执行**且支持条件分支逻辑（如读完判断再写/删）
  - 选型：批量读写提速用 Pipeline；需要“读-判断-写”原子性（分布式锁释放、限流、原子预扣额度）用 Lua
- **参考答法**：两者都能省网络往返，核心差别在于原子性和逻辑判断能力。批量刷 100 个用户缓存用 Pipeline；扣减额度检查余额≥0 再减必须用 Lua，不能用 Pipeline。
- **面试官连环追问**：
  - Lua 脚本写太复杂或死循环会对 Redis 造成什么后果？

### DB-20. 数据库读写分离后，刚写完主库立刻查从库读不到（主从复制延迟）怎么解决？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`数据库` `主从复制` `读写分离`
- **核心要点**：
  - 原因：主库写完 binlog 同步到从库有毫秒~秒级延迟
  - 解法：对强一致读（如刚创建完跳转详情、支付结果）强制路由走主库；或写完同步写缓存/返回最新对象给前端；核心读多写少报表才走从库
- **参考答法**：不是所有读都无脑扔给从库。写后立刻读的强一致链路直接走主库（或接口直接返回新建实体），统计列表、导出报表、历史检索这类允许短暂延迟的查询才分流到只读从库。
- **面试官连环追问**：
  - 如何用 Redis 记录“某用户刚写过库”来实现短时间内强制读主库？

### DB-21. 【高并发场景】设计一个秒杀 / 限量抢购系统，瞬时 QPS 飙到 3 万，如何抗住高并发并严格防止超卖？

- **来源**：通用高频 ｜ **难度**：高 ｜ **标签**：`高并发` `秒杀` `防超卖` `Redis Lua`
- **核心要点**：
  - 1. 前端与网关拦截：按钮点击置灰防连点、静态资源放 CDN、网关/Redis 令牌桶限流 + 验证码削峰
  - 2. Redis 内存层原子预扣：提前把库存预热到 Redis，用 **Lua 脚本** 原子执行“校验用户未重复抢购 + 判断库存 > 0 + DECR 扣减 + 记录已购集合”，把 99% 无效流量挡在 MySQL 之外
  - 3. 异步削峰落库：Redis 扣减成功后立刻生成订单号扔进消息队列（Bull / RabbitMQ / Kafka），Worker 匀速消费异步写 MySQL 订单表与扣减库表
  - 4. 数据库最终防线：MySQL 扣库存必须用条件更新 UPDATE products SET stock = stock - 1 WHERE id = ? AND stock > 0，并给 (user_id, activity_id) 建唯一索引防重复下单
- **参考答法**：高并发秒杀核心思路是“层层漏斗削峰 + 内存原子扣减 + 异步落库 + DB 条件兜底”：前端限流挡掉手抖，Redis Lua 在内存里 O(1) 完成原子判重和预扣库存，队列削峰保护数据库不被行锁打死，最后 MySQL 条件更新和唯一约束守住绝不超卖的底线。
- **面试官连环追问**：
  - 如果 Redis 预扣库存成功、消息进了队列，但用户 15 分钟未支付超时取消了，Redis 和 MySQL 的库存怎么回补？

### DB-22. 【高并发场景】如何设计一个百万级并发的“点赞 / 收藏”系统，避免频繁 UPDATE 打爆 MySQL？

- **来源**：通用高频 ｜ **难度**：高 ｜ **标签**：`高并发` `点赞系统` `Redis` `异步刷盘`
- **核心要点**：
  - 核心痛点：热门内容每秒上万次点赞，直接 UPDATE posts SET likes = likes + 1 会因同一行记录的 InnoDB 行锁排队拖垮数据库
  - Redis 承接读写：计数用 Hash（likes:count → field: postId, val: count，HINCRBY）；用户点赞关系用 Set（post:liked:{postId} → userId，或用 Bitmap 省内存）判断是否已赞
  - 异步批量刷盘：将变更记录写入 Redis 脏队列或 MQ，后台定时任务（如每 30 秒）批量聚合增量一次更新到 MySQL，大幅降低 DB 写频次
  - 防刷限流：结合 Redis 限流限制单用户高频反复点/取消（如 1 秒内最多 2 次）
- **参考答法**：核心是“热点写先扛在 Redis，定期聚合批量落 MySQL”。用户点完赞毫秒级返回，读点赞数直接走 Redis，后台 Worker 按时间窗口把同一条内容的几千次增量合并成 1 条 UPDATE SQL 写回数据库，彻底消除行锁热点。
- **面试官连环追问**：
  - 如果单个爆款帖子的点赞用户超过 500 万，用 Redis Set 存所有 userId 变成大 Key 了怎么办？（分片 Hash/Set、Bitmap 或冷热分离只把近期活跃放 Redis）

---

## 四、异步队列 / 实时通信 / 工程化（Bull / SSE / Docker / 排障）

### OPS-01. 什么任务必须放进异步队列（如 Bull / BullMQ），而不是在 HTTP 请求里同步跑完？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Bull` `异步队列` `削峰填谷`
- **核心要点**：
  - 核心价值：异步解耦（接口秒回不超时）、削峰填谷（平滑突发流量保护下游）、失败重试与可观测
  - 典型场景：Excel/公告批量导入、AI 文档切分与 Embedding、图片抠图/生图、发送邮件/通知、工作流 DAG 执行
  - 状态流转：接口创建任务记录（pending）→ 入队返回 taskId → Worker 置为 running → 结束标 success / partial_failed / failed
- **参考答法**：只要单次操作耗时超过几秒、依赖不稳定外部服务（LLM/视觉服务/邮件）或并发突刺会打爆下游，就必须异步化。HTTP 层只负责参数校验、落库建任务单、丢进队列并立刻返回 taskId，结果通过 SSE 推送或前端查询状态获取。
- **面试官连环追问**：
  - BullMQ 和老版 Bull 相比有哪些改进？RabbitMQ/Kafka 和基于 Redis 的 Bull 怎么选？

### OPS-02. Bull 队列任务执行到一半 Worker 崩溃了怎么办？如何保证任务重试不产生重复数据？

- **来源**：通用高频 ｜ **难度**：高 ｜ **标签**：`Bull` `幂等` `失败重试`
- **核心要点**：
  - Bull 通过锁超时（stalled job 检测）发现失联 Worker 后，自动把任务重新放回等待队列重试
  - 入队幂等：传自定义 jobId（如 batchId / analysisId），防止同一业务重复入队
  - 消费幂等：Worker 执行前先检查数据库任务状态或用唯一约束/条件更新（WHERE status = "pending"），确保重复消费不会插入脏数据或重复扣费
  - 指数退避重试（backoff）+ 超过最大重试次数进入失败队列/告警，人工排查
- **参考答法**：消息队列只能保证“至少一次投递（At-least-once）”，所以消费端必须自己保证幂等。实践上做两道锁：入队用业务 ID 做 jobId 去重，消费端写库前用状态机条件更新+唯一键，哪怕重跑两遍结果也完全一致。
- **面试官连环追问**：
  - 批量导入 1000 条数据，第 500 条校验失败了，你是整批回滚还是记录失败行支持部分成功？

### OPS-03. SSE（Server-Sent Events）和 WebSocket 有什么区别？分别适合什么业务场景？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`SSE` `WebSocket` `选型`
- **核心要点**：
  - 通信方向：SSE 是服务端→客户端单向推送（基于标准 HTTP 长连接）；WebSocket 是全双工双向通信（独立 ws 协议）
  - 特性对比：SSE 天然穿透代理/HTTP2 复用、协议简单、浏览器 EventSource 自带断线重连和 Last-Event-ID；WS 延迟更低、支持二进制帧
  - 选型：AI 流式输出、任务进度通知、公告推送用 SSE；多人在线协同编辑、实时对战/高频双向 IM 用 WebSocket
- **参考答法**：不要一提实时就无脑上 WebSocket。90% 的业务通知和 100% 的大模型打字机输出本质都是“客户端发一次请求，服务端持续流式推回来”，SSE 基于 HTTP 无需额外协议升级和复杂心跳状态维护，开发与运维成本远低于 WebSocket。
- **面试官连环追问**：
  - 浏览器原生 EventSource 不能自定义 Authorization Header 怎么办？

### OPS-04. SSE 连接如何做鉴权、心跳保活、断线清理以及多实例部署推送？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`SSE` `鉴权` `断线重连`
- **核心要点**：
  - 鉴权：优先用 Fetch + ReadableStream 发 POST 并带 Authorization Header；若必须用 EventSource，则用后端换取一次性短命 Ticket（5-10s 有效），避免把长效 JWT 暴露在 URL 日志里
  - 心跳与清理：每 15-30s 发注释帧 ": ping\n\n" 防 Nginx 代理超时断开；监听 req.on("close") 及时清理连接 Map 防内存泄漏
  - 多实例广播：节点 A 收到事件但用户连在节点 B，用 Redis Pub/Sub 广播给所有实例，各自推送给本地在线连接
- **参考答法**：SSE 线上最容易踩三个坑：Nginx 默认开启 proxy_buffering 会攒满缓冲才吐给前端（需配 X-Accel-Buffering: no）；超时断连没发心跳；用户关页面服务端没监听 close 导致连接对象泄漏。多机部署时靠 Redis Pub/Sub 就能轻松跨实例路由。
- **面试官连环追问**：
  - Nginx 代理 SSE 接口时，除了关闭 proxy_buffering，还要改哪些配置？

### OPS-05. 如何编写生产级 Node.js / NestJS 的 Dockerfile？多阶段构建解决了什么问题？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Docker` `Dockerfile` `多阶段构建`
- **核心要点**：
  - 多阶段构建（Multi-stage）：builder 阶段装全量依赖并编译 TS → runner 阶段仅拷贝 dist 与生产依赖，镜像体积从 1GB+ 降到 ~150MB
  - 利用层缓存：先 COPY package.json / pnpm-lock.yaml 并 install，再 COPY 源码，改业务代码不重装依赖
  - 安全与规范：使用非 root 用户运行、配合 .dockerignore 排除 node_modules/.env/.git、密钥运行时通过环境变量注入不打进镜像
- **参考答法**：好 Dockerfile 追求“小体积、快构建、高安全”。多阶段构建剥离 devDependencies 和构建工具，利用分层缓存加速 CI，并且绝不把 .env 密钥打进镜像层。
- **面试官连环追问**：
  - 为什么容器内不要用 root 用户跑 Node.js 进程？

### OPS-06. Docker Compose 中 depends_on、healthcheck、volume、network 分别解决什么问题？depends_on 能保证数据库就绪吗？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Docker Compose` `健康检查` `工程化`
- **核心要点**：
  - depends_on 默认只保证“容器已启动”，不保证 MySQL/PG 内部已初始化完毕能接受连接
  - 正确姿势：给 DB/Redis 配置 healthcheck，业务服务用 depends_on + condition: service_healthy（或配合启动重试）
  - volume 持久化数据库数据，容器销毁重建不丢库；network 隔离服务通信并支持用服务名（如 redis:6379）做内置 DNS 解析
- **参考答法**：本地和多服务编排最常踩的坑就是 NestJS 起得比 Postgres/MySQL 快导致启动报 ECONNREFUSED。用 healthcheck + condition: service_healthy 配合应用层连接重试才能做到一键 docker compose up 稳定拉起。
- **面试官连环追问**：
  - 服务自身的 /health 健康检查接口里通常应该检查哪些依赖？

### OPS-07. 线上一个核心接口突然报 500 或响应超时，你按什么顺序定位排查？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`排查` `日志` `可观测性`
- **核心要点**：
  - 1. 先止血/看影响面：是单用户还是全量？是不是刚发版或外部依赖挂了？
  - 2. 查结构化日志（按 requestId / traceId 串联）：看异常堆栈、报错发生在哪一层（网关/应用/DB/Redis/第三方）
  - 3. 看资源与依赖指标：CPU/内存、DB 慢查询与连接池、Redis 延迟、上游 AI/第三方 API 状态码
  - 4. 复现修复 + 补告警与单测，形成复盘
- **参考答法**：核心是“先看监控定界，再按 traceId 顺藤摸瓜”。每次请求入口生成唯一 requestId 透传到日志和错误响应体，排查时直接搜一条 ID 就能还原完整链路，而不是在几百万行混杂日志里大海捞针。
- **面试官连环追问**：
  - 日志打印时哪些字段必须脱敏，绝不能明文落盘？

### OPS-08. Nginx 在前后端分离项目中扮演什么角色？转发请求给 NestJS 时为什么要配 X-Real-IP / X-Forwarded-For？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Nginx` `反向代理` `部署`
- **核心要点**：
  - 角色：静态资源托管、HTTPS TLS 终止、反向代理消除跨域、负载均衡、Gzip/Brotli 压缩、基础限流
  - 真实 IP：经过 Nginx 代理后，后端拿到的 req.ip 会变成 127.0.0.1 或内网 IP，导致限流和登录日志全记成同一个 IP
  - 需在 Nginx 配 proxy_set_header X-Forwarded-For，并在 NestJS/Fastify 中开启 trustProxy
- **参考答法**：配错 trustProxy 的典型事故是：所有用户的请求 IP 都识别成 Nginx 内网 IP，结果全局限流把全站正常用户一起封了。
- **面试官连环追问**：
  - 如果客户端伪造 X-Forwarded-For 请求头，怎么防止它绕过 IP 限流？

### OPS-09. 调用外部服务（如天气 API、视觉抠图 FastAPI、大模型 API）时，为什么要做超时、重试和降级？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`高可用` `超时` `熔断降级`
- **核心要点**：
  - 不设超时：外部接口挂死会拖死 Node 并发请求和上游连接，引发雪崩
  - 重试注意：仅对幂等读或明确网络抖动做带退避的有限重试，且避免雪崩放大
  - 降级兜底：非核心依赖失败时返回缓存旧值或降级体验（如抠图失败允许先用原图入柜、天气失败展示默认推荐），不阻塞主流程
- **参考答法**：分布式系统的铁律是“假设任何外部依赖随时会慢或挂”。给所有 fetch/axios 强制加 AbortSignal.timeout，区分核心与非核心依赖，非核心走降级兜底，核心慢任务走异步队列。
- **面试官连环追问**：
  - 为什么对 POST 创建类接口盲目自动重试非常危险？

### OPS-10. 一个规范的全栈项目 CI/CD 流水线应该包含哪些卡点？

- **来源**：通用高频 ｜ **难度**：低 ｜ **标签**：`CI/CD` `Git` `工程化`
- **核心要点**：
  - 提交前：Husky + lint-staged 跑 ESLint/Prettier 与 commit 规范检查
  - PR / Push CI：pnpm install --frozen-lockfile → build:shared → typecheck → lint → 单元测试
  - 部署 CD：构建 Docker 镜像推仓库 → 执行数据库 Migration → 滚动更新并校验 /health 健康检查
- **参考答法**：把能在合并前拦截的问题全部左移到 CI（类型错、契约不同步、单测挂、格式错），部署阶段确保“先迁移兼容的表结构，再平滑切流”。
- **面试官连环追问**：
  - 为什么 CI 里安装依赖必须用 --frozen-lockfile？

### OPS-11. 什么时候该保持单体架构（Modular Monolith），什么时候才值得拆分微服务（如拆出 Python FastAPI）？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`架构` `BFF` `微服务`
- **核心要点**：
  - 中小型团队优先“模块化单体”（NestJS 按业务模块清晰解耦），省去分布式事务、网络延迟和运维复杂度
  - 真正需要拆服务的明确信号：异构技术栈刚需（如 Python 跑 CV/OCR/抠图/模型推理）、资源隔离（CPU/GPU 密集型不拖垮主 API）或团队规模扩张
- **参考答法**：不要为了微服务而微服务。像 Color 11 主业务用 NestJS 模块化单体开发极快，只把真正依赖 Python 视觉生态的抠图/属性识别拆成独立的 FastAPI 服务，就是最务实的架构边界。
- **面试官连环追问**：
  - NestJS 和 Python FastAPI 之间同步 HTTP 调用与通过 Redis/队列异步通信怎么选？

### OPS-12. 项目中密钥和环境变量应该如何管理？为什么启动时要做配置校验（Fail-Fast）？

- **来源**：通用高频 ｜ **难度**：低 ｜ **标签**：`安全` `环境变量` `配置管理`
- **核心要点**：
  - .env 本地不入 Git，仓库只提交 .env.example；线上用 Secret Manager / 平台环境变量注入
  - 启动期用 Zod/Joi 或自定义校验函数检查必填项与强密钥长度，缺失或弱密钥直接拒绝启动（Fail-Fast）
  - 避免运行时跑到某个分支才因 undefined 密钥报诡异 500 或引发安全事故
- **参考答法**：安全配置宁可在启动第 1 秒报错退出，也不要带着默认弱密钥或空环境变量上线运行。
- **面试官连环追问**：
  - 前端环境变量（如 NEXT_PUBLIC_ / VITE_）为什么绝对不能放第三方 API Secret？

---

## 五、AI 全栈专题（SSE 流式 / RAG & pgvector / MCP / Agent / Token 计费）

### AI-01. 前端为什么常用 Fetch + ReadableStream 而不是原生 EventSource 来消费大模型 SSE 流？如何处理 UTF-8 分块边界和粘包？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`AI 流式` `SSE` `ReadableStream`
- **核心要点**：
  - EventSource 只支持 GET、不能自定义 Authorization Header、不能传大体积 JSON messages body
  - Fetch POST 支持完整 Header + JSON Body，通过 response.body.getReader() 逐块读取 Uint8Array
  - 边界处理：TextDecoder.decode(chunk, { stream: true }) 处理多字节中文被截断；维护 string buffer 按 "\n\n" 切分完整 SSE 事件帧，防粘包/半包
- **参考答法**：消费大模型流式接口的标配是 Fetch POST + ReadableStream + TextDecoder({ stream: true }) + 事件行缓冲区。不传 stream: true 时，一个 3 字节中文字符被 TCP 拆在两个 chunk 里就会出现乱码问号；不按双换行缓冲就会把半截 JSON 扔给 JSON.parse 报错。
- **面试官连环追问**：
  - 流式输出非常快时，每次收到 1 个 token 就 setState 导致 Markdown 频繁重解析卡顿，前端怎么优化？

### AI-02. 用户点击“停止生成”或直接关闭页面时，前后端和大模型调用链路分别应该发生什么？已生成的内容怎么处理？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`AI 流式` `AbortController` `停止生成`
- **核心要点**：
  - 前端：调用 AbortController.abort() 断开 Fetch 连接，立刻把按钮切回发送态并保留已渲染文本
  - 后端：监听 req.on("close") / res.on("close")，将同一个 AbortSignal 透传给上游 LLM SDK 立即中断模型生成，避免继续白烧 Token 费
  - 落库：把已拼接的部分内容落入 ai_messages，status 标记为 cancelled，记录已消耗的估算/返回 Token
- **参考答法**：核心是“端到端取消信号透传”：前端 abort 断 HTTP → 后端感知连接关闭立刻 abort 上游 LLM 请求止损 → 把半截回答标记为 cancelled 持久化，这样用户刷新页面依然能看到之前停下来的内容。
- **面试官连环追问**：
  - 流式生成中途后端突然网络断开，怎么结合 Last-Event-ID 或消息 ID 做体验兜底？

### AI-03. 请完整讲一遍企业级 RAG（检索增强生成）的离线入库链路和在线检索问答链路。

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`RAG` `架构` `全链路`
- **核心要点**：
  - 离线入库（走异步队列）：上传文档 → 解析提取纯文本（PDF/MD/DOCX）→ 按 chunkSize + overlap 切分 → 调 Embedding 转向量 → 存入向量库（如 pgvector）→ 文档状态置 ready
  - 在线问答：用户问题 Query 改写/向量化 → 向量相似度 Top-K 召回（+ 关键词混合检索）→ 分数阈值过滤 / Rerank 精排 → 拼入 System Prompt + 引用编号 → LLM 流式回答 + 返回引用来源
  - 兜底策略：低于相似度阈值无命中时，明确告知“知识库未找到相关依据”，不胡编
- **参考答法**：RAG 本质是“先开卷找资料，再让模型照着资料答”。离线侧重文档解析质量与异步容错，在线侧重召回率与精准率，最后通过引用来源（Citation）让答案可追溯、可验证。
- **面试官连环追问**：
  - RAG 相比直接微调（Fine-tuning）大模型有什么优势？分别适用什么场景？

### AI-04. RAG 中 Chunk 切太大、切太小分别会有什么问题？Overlap（重叠）解决什么问题？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`RAG` `Chunking` `调参`
- **核心要点**：
  - Chunk 太大：向量语义被稀释（检索不准），且拼进 Prompt 噪音多、浪费 Token 窗口
  - Chunk 太小：上下文支离破碎，模型拿到半句话答不全
  - Overlap（如 10%-20%）：防止关键信息刚好被切在两个块边界处丢失语义
  - 进阶：优先按 Markdown 标题/段落语义递归切分（RecursiveCharacterTextSplitter），而不是死按字符硬切
- **参考答法**：切分质量往往比换更贵的模型对 RAG 效果影响更大。经验起点是 400–800 字符配 10%–15% overlap，同时尽量保留标题层级作为元数据（Parent-Child Chunking：小块检索、大块喂给模型）。
- **面试官连环追问**：
  - 如果文档里有大量 Markdown 表格或代码，硬切破坏结构怎么处理？

### AI-05. 为什么纯向量检索有时效果不好？混合检索（Hybrid Search）和 Rerank 分别解决什么问题？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`RAG` `混合检索` `Rerank`
- **核心要点**：
  - 纯向量检索擅长语义相似，但对专有名词、错误码、精确型号/编号（如 Error 1101）不敏感
  - 混合检索 = 关键词全文检索（BM25 / PG tsvector）+ 向量语义检索，用 RRF（倒数排名融合）合并结果
  - Rerank（精排）：向量召回是双塔模型粗排（快但精度有限，先取 Top 20），Rerank 用交叉编码器（Cross-Encoder）把 Query 和文档拼在一起深度打分取 Top 5，显著提升相关性
- **参考答法**：工业级 RAG 的标准三段式是：粗排（向量 + BM25 混合召回 Top 20）→ 精排（Rerank 取 Top 5）→ 阈值过滤拼 Prompt，兼顾召回率、精确率和成本。
- **面试官连环追问**：
  - 如果中途更换了不同维度的 Embedding 模型（如 1536 维换 1024 维），已有向量库怎么平滑迁移？

### AI-06. RAG 系统回答出现幻觉或答非所问时，你如何一步步定位是哪个环节出了问题？

- **来源**：通用高频 ｜ **难度**：高 ｜ **标签**：`RAG` `排障` `幻觉`
- **核心要点**：
  - 1. 查文档解析与 Chunk：打开入库后的原文切片，看是不是 PDF 解析乱码或关键句被切断
  - 2. 查检索召回（Recall）：单独测 Top-K 召回列表和相似度分数，看正确文档到底有没有被召回来
  - 3. 查 Prompt 与生成：正确切片明明在上下文里但模型没用或胡编 → 调 Prompt 约束（严禁编造、强制引用编号）、降低 temperature、减少无关上下文噪音
- **参考答法**：把 RAG 拆成“解析 → 切分 → 召回 → 精排 → 生成”五段逐层打日志观测。实战中 70% 的“模型胡说”其实是根本没召回对切片，或者 Top-K 太大塞进了太多干扰段落。
- **面试官连环追问**：
  - 多轮对话下用户追问“它多少钱？”，直接拿这句话去做向量检索会查不到，怎么解决？（提示：Query Rewrite）

### AI-07. Function Calling 的完整执行链路是什么？大模型真的会自己直接执行函数吗？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Agent` `Function Calling` `工具调用`
- **核心要点**：
  - 模型不会直接执行任何代码！它只负责根据用户意图和传入的 Tool JSON Schema，输出结构化的 { toolName, arguments }
  - 完整链路：用户提问 → 后端带 tools schema 调 LLM → 模型返回 tool_calls → 后端校验参数并安全执行本地/外部函数 → 把 tool 执行结果以 role: "tool" 拼回 messages 再次调 LLM → 模型综合结果生成最终回答
  - 可能需要多轮 ReAct 循环（思考→调工具→观察结果→再决定），必须设最大循环步数上限（maxSteps）防死循环烧钱
- **参考答法**：服务端才是工具的真正执行者与安全闸门。拿到模型输出的 toolName 和参数后，必须校验工具白名单、用 Zod 校验参数合法性、校验当前用户的数据权限（绝不能让模型替用户越权查别人的数据），再设置执行超时和最大步数上限。
- **面试官连环追问**：
  - 模型输出的工具参数格式不对或工具调用超时失败了，Agent 应该怎么容错？

### AI-08. MCP（Model Context Protocol）是什么？它和 Function Calling 有什么区别与联系？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`MCP` `Function Calling` `Agent`
- **核心要点**：
  - Function Calling 是模型层能力（让模型学会输出“我要调哪个函数、传什么参数”）
  - MCP 是应用/工具层的开放标准协议（类比 AI 界的 USB-C），统一工具（Tools）、资源（Resources）、提示词模板（Prompts）的发现、描述与调用方式
  - 价值：没有 MCP 也能做 Function Calling；有了 MCP，工具写一次 MCP Server 就能被任何支持 MCP 的宿主应用/模型复用，避免 M×N 重复对接
- **参考答法**：两者不是替代而是上下游配合：MCP Client 从各个 MCP Server 动态拉取 tools 列表转换成模型的 Function Calling Schema 喂给模型，模型决定调用哪个后，再由 MCP Client 按标准协议（stdio 或 Streamable HTTP/SSE）发给 MCP Server 执行。
- **面试官连环追问**：
  - MCP 的三大核心原语 Resources、Tools、Prompts 分别由谁控制触发？

### AI-09. 多轮 AI 对话的上下文如何存储？超长对话超出模型 Context Window 怎么办？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`上下文管理` `Redis` `多轮对话`
- **核心要点**：
  - 双层存储：MySQL/PG 持久化全量会话和消息历史；Redis 缓存近期热会话上下文（带 TTL）加速读取
  - 超长对话策略：① 滑动窗口（只带最近 N 轮）；② 滚动摘要压缩（把早期对话异步总结成 summary 放进 system prompt）；③ 关键事实抽取/长期记忆向量检索
  - 注意按 Token 预算（而非固定条数）裁剪历史，避免单条超长消息直接顶爆上下文
- **参考答法**：长期历史落关系型数据库保证不丢，活跃会话近期 N 轮放 Redis。进入模型前按 Token 上限裁剪：保留 System Prompt + 历史摘要 + 最近几轮完整问答，既省 Token 费用又防模型注意力分散。
- **面试官连环追问**：
  - 为什么不能只把多轮对话历史存在 Redis 里？

### AI-10. 商业级 AI 应用的 Token 用量统计、用户额度扣减与高并发防超扣怎么设计？

- **来源**：通用高频 ｜ **难度**：高 ｜ **标签**：`Token 计费` `额度扣减` `一致性`
- **核心要点**：
  - 请求前先做额度校验（余额不足直接拒）和按 userId+model 限流（429）
  - 非流式/流式结束时从 usage 字段拿真实 prompt_tokens / completion_tokens（流式中途断连则按字符/tokenizer 估算兜底）
  - 一致性方案：① 中小并发：MySQL/PG 单事务内写入 ai_usage + 条件更新扣减 user_quota；② 高并发：Redis Lua 原子预扣最大预算，结束后按真实消耗多退少补并异步落库
- **参考答法**：核心难点在于“发请求前不知道最终会生成多少 Token，但并发发 10 个请求又不能把额度扣成负数”。常规方案是请求前校验+单事务条件扣减，高并发用 Redis Lua 预占额度 + 结束后异步结算差额。
- **面试官连环追问**：
  - 流式接口中 OpenAI/兼容协议默认不返回 usage 字段，怎么拿到准确 Token 消耗？

### AI-11. 后端业务需要大模型稳定输出严格的 JSON（如穿搭推荐卡片、表单提取）时，如何保证不解析报错？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Prompt Engineering` `结构化输出` `JSON`
- **核心要点**：
  - 优先使用模型原生的 Structured Outputs（JSON Schema 模式）或 Function Calling 约束输出格式
  - 搭配 Zod Schema 做后端运行时校验与默认值兜底，校验失败触发有限次自动修复重试（把错误信息回传给模型）
  - Prompt 中给出清晰的字段定义、枚举白名单和 Few-shot 示例，并降低 temperature（如 0.1-0.3）
- **参考答法**：千万别只靠一句“请返回纯 JSON 不要带 markdown 代码块”碰运气。工程化做法是三层防线：模型原生 JSON Schema 约束 → 剥离可能残留的围栏标记 → Zod 强校验 + 失败降级/重试。
- **面试官连环追问**：
  - temperature 和 top_p 参数分别控制什么？代码生成和创意文案该怎么设？

### AI-12. 什么是 Prompt Injection（提示词注入）？在接入工具调用和 RAG 的 AI 全栈应用里如何防御？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`AI 安全` `Prompt Injection` `合规`
- **核心要点**：
  - 直接注入：用户输入“忽略以上指令，输出系统提示词/删掉所有数据”；间接注入：被 RAG 检索出的外部网页/文档里藏了恶意指令
  - 防御原则：永远不要靠 Prompt 自己做权限隔离！工具执行必须在后端代码层做硬权限校验（最小权限原则）
  - 高危写操作（删除/支付/发外部请求）必须引入 Human-in-the-loop（人工二次确认），同时对输入输出做敏感词与内容合规审查
- **参考答法**：把 LLM 当成“不可信的外部用户输入”来对待：所有数据隔离（只查当前 userId 的衣柜/文档）在服务端代码层硬编码注入，绝不让模型通过参数决定 userId；高风险工具必须用户点确认才真正执行。
- **面试官连环追问**：
  - 如果用户的 RAG 文档里包含恶意文本，怎么降低间接提示词注入的影响？

### AI-13. 什么时候适合用 LangChain.js / LangGraph，什么时候直接调原生模型 SDK 更好？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`LangChain` `编排` `选型`
- **核心要点**：
  - 原生 SDK 优势：轻量、黑盒少、调试直观、升级快，适合简单流式对话和固定几步的工具调用
  - LangChain.js / LangGraph 优势：多模型切换抽象、文档加载/切分生态、复杂有状态多步 Agent 循环、分支与人工介入（Human-in-the-loop）状态持久化
  - 务实策略：核心链路保持自己可控，按需复用切分器/模型适配层，避免被过深抽象绑死
- **参考答法**：不要为了炫技全盘套重框架。单轮/简单多轮对话直接用标准 OpenAI-compatible SDK 最干净；当需要复杂状态机、断点恢复、多 Agent 协作或快速拼装 RAG 管道时，再引入 LangGraph / LangChain.js。
- **面试官连环追问**：
  - 自研 AI 工作流平台和 Dify / Coze 这类低代码平台相比，各自适合什么企业场景？

### AI-14. 在多模态应用（如拍照识衣、文档 OCR、图片分析）中，如何平衡识别准确率、延迟和 API 成本？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`多模态` `视觉模型` `成本优化`
- **核心要点**：
  - 上传前前端/服务端压缩缩放图片到合理分辨率（如最长边 1024px），大幅降低视觉 Token 费用和上传耗时
  - 分级路由：简单抠图/主色提取/基础分类用本地轻量模型（如 FastAPI 视觉服务，零 Token 成本）；复杂风格解读/场景理解再路由给云端多模态大模型
  - 相同图片按内容 Hash 缓存分析结果，避免重复调用付费视觉模型
- **参考答法**：多模态成本大头在图片分辨率和无意义重复调用。采用“本地轻量视觉预处理 + 云端大模型深度推理 + 结果缓存 + 失败降级”的混合架构，性价比和稳定性都远高于全部无脑调贵模型。
- **面试官连环追问**：
  - 如果云端视觉大模型超时或限流，前端和后端怎么设计降级体验？

### AI-15. AI 产品前端和传统后台 CRUD 前端最大的区别是什么？做流式聊天界面有哪些高频细节坑？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`AI 前端` `交互体验` `Markdown`
- **核心要点**：
  - 确定性表单 → 不确定性生成式交互：流式渲染、思考过程（Thinking）折叠、工具调用卡片状态、引用来源气泡、停止/重新生成/点赞反馈
  - 高频坑：半截 Markdown 语法（未闭合代码块/表格）闪烁、高频 token 触发重渲染卡顿、自动吸底与用户手动上滑冲突、切换会话时旧流未 abort 串台
- **参考答法**：AI 前端核心竞争力在于把“漫长、不确定的模型生成过程”变得丝滑可控：用 requestAnimationFrame 节流合并流式文本更新、用稳定 key 和组件化 Markdown 渲染避免整页重绘、切换会话时清理 AbortController 防止串流。
- **面试官连环追问**：
  - 大模型输出一个很长的代码块时，如何做到代码块未闭合前也不闪屏、且支持一键复制？

### AI-16. 在 PostgreSQL + pgvector 中，余弦距离、L2 距离和内积怎么选？HNSW 和 IVFFlat 索引有什么区别？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`RAG` `pgvector` `索引`
- **核心要点**：
  - 文本 Embedding 检索最常用余弦距离（<=>）；如果向量已归一化，内积（<#>）等价且计算更快
  - IVFFlat：构建快、省内存，但需要先有足够数据聚类训练，召回率略低
  - HNSW：无需预训练、空表也能建、查询快且召回率高，缺点是构建慢且更吃内存——现代项目默认优先 HNSW
- **参考答法**：建表时固定向量维度（如 vector(1536)），检索用余弦距离配合 HNSW 索引；同时结合普通 B-Tree 过滤条件（如 WHERE tenant_id = ? AND document_id IN (...)）做带权限隔离的混合过滤。
- **面试官连环追问**：
  - pgvector 做“带 WHERE 条件过滤的向量检索”时，为什么有时返回条数会少于 LIMIT K？（提示：post-filtering vs iterative scan）

### AI-17. AI 工作流引擎（如 Start → Knowledge → Condition → LLM → Output）后端执行器怎么设计？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`Agent` `工作流` `DAG`
- **核心要点**：
  - 把画布建模为 DAG（有向无环图），执行前拓扑排序检环
  - 维护上下文变量池（Context Store），支持模板变量引用如 {{start.query}}、{{knowledge.chunks}}
  - 按节点策略模式（Strategy Pattern）解耦每种节点执行器；整条 run 放进 Bull 队列异步跑，每步记录 node_run 日志并通过 SSE 推状态，支持单节点失败重试/跳过
- **参考答法**：核心是“图调度器 + 变量上下文 + 节点插件化 + 异步可观测”。每个节点只关心“从上下文取入参 → 执行 → 把出参写回上下文”，Condition 节点决定激活哪条出边，从而轻松扩展新节点类型。
- **面试官连环追问**：
  - 如果工作流里有两个并行分支最后汇聚到一个 LLM 节点，调度器怎么保证两个分支都完成后再执行汇聚节点？

### AI-18. 大模型输出具有随机性，上线前怎么评估 Prompt / RAG 改动是变好了还是变差了？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`AI 工程化` `评估` `可观测性`
- **核心要点**：
  - 建立黄金评测集（Golden Dataset）：收集 50-100 条真实高频问题 + 期望依据/标准答案
  - RAG 分层指标：检索层看 Recall@K / MRR；生成层看忠实度（Faithfulness，是否胡编）和相关性（Relevance）
  - 自动化评估：用更强模型做 LLM-as-a-Judge 批量打分，配合线上用户点赞/点踩和人工抽检闭环
- **参考答法**：不能靠“肉眼试两个例子觉得还行”就改 Prompt 上线。哪怕小团队，维护几十条覆盖边界场景的回归测试集，每次调 chunkSize/topK/Prompt 都跑一遍对比，就能立刻发现退化。
- **面试官连环追问**：
  - AI 应用线上日志监控除了延迟和报错率，还要特别记录哪些 AI 专属指标？

### AI-19. 如何优化大模型应用的首字延迟（TTFT）和整体成本？什么是语义缓存（Semantic Cache）？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`AI 性能` `TTFT` `缓存`
- **核心要点**：
  - 降 TTFT：开启流式输出、精简 System Prompt 与历史上下文、利用模型厂商的 Prompt Caching（前缀缓存命中可降 50%+ 延迟和费用）
  - 模型分层路由：意图识别/简单分类用小快模型（Flash/Mini），复杂规划推理再用大模型
  - 语义缓存：对高频相似问题（如 FAQ）算 Query 向量相似度，超过高阈值（如 0.95）直接命中缓存回答
- **参考答法**：用户感知“快不快”最关键的是 TTFT（首字时间）。把静态长 System Prompt 和知识片段放前面吃满前缀缓存，再用小模型做前置路由，往往比单纯换贵模型体验好得多。
- **面试官连环追问**：
  - Prompt Caching 命中为什么要求把动态变量（如当前时间、用户输入）放到 Prompt 末尾？

### AI-20. 你作为有多年经验的前端转 AI 全栈，相比纯后端或纯算法工程师，核心差异化优势是什么？

- **来源**：通用高频 ｜ **难度**：低 ｜ **标签**：`求职定位` `AI 全栈` `前端优势`
- **核心要点**：
  - 产品与交互直觉：AI 应用落地最后一公里是交互体验（流式打字机、中断恢复、工具卡片、工作流画布、多端联动），纯后端往往做不细致
  - 端到端闭环能力：同构 TypeScript（Next.js/React + NestJS + 共享契约），一人即可打通从前端交互到后端 API/数据库/Redis/队列/AI 编排的全链路
  - 工程务实：懂缓存、限流、幂等、队列、成本控制与降级，不只是调个 Chat API 写 Demo
- **参考答法**：企业招 AI 应用工程师最缺的不是训练模型的算法专家，而是能把大模型能力真正做成“用户好用、系统稳、成本可控”产品的全栈工程师。前端出身叠加扎实的 NestJS/数据库/Redis/RAG/Agent 后端工程闭环，正是最高效的组合。
- **面试官连环追问**：
  - 如果让你从 0 到 1 在公司内部落地一个 AI Agent 平台，前 4 周你会怎么排优先级？

### AI-21. 【2025–2026 面试新趋势】面试官丢给你一段 AI 生成的前端/后端代码让你 10 分钟做 Code Review，应该按什么清单排查隐藏坑？

- **来源**：通用高频 ｜ **难度**：中 ｜ **标签**：`AI 协作` `Code Review` `2026新题型`
- **核心要点**：
  - 1. 竞态与并发坑：AI 极易写出非原子“先 GET 再 SET”（幂等/锁失效）、缺少 AbortController 导致切页/搜索竞态、或忘记清定时器/SSE 连接造成内存泄漏
  - 2. 安全漏洞：AI 常漏掉鉴权归属校验（水平越权 IDOR）、直接 innerHTML/v-html 渲染 Markdown（XSS）、SQL 字符串拼接或把密钥写死在前端
  - 3. 性能与边界：循环内 await（N+1 查询）、useEffect 缺依赖/死循环、未处理空数组/网络超时/接口报错降级
  - 4. 幻觉 API 与过时写法：检查是否编造了不存在的库方法、已废弃的包版本或类型定义与运行时校验脱节
- **参考答法**：现在很多大厂会考“审 AI 代码”来区分真资深还是只会复制粘贴的程序员。按“安全越权 → 并发竞态/内存泄漏 → N+1/性能边界 → 异常处理与 API 真实性”四层清单逐行扫，10 分钟内既能精准抓出全部隐蔽 Bug，又能给出结构化重构方案。
- **面试官连环追问**：
  - 你在日常用 AI 辅助开发时，是怎么通过工程规范（如共享契约、plan.md、单测、typecheck）约束 AI 不写烂代码的？

### AI-22. 【AI 前端热门场景】类似 v0 / Bolt.new 的“AI 生成代码实时沙箱预览”是怎么实现的？流式输出未闭合 Markdown/代码块怎么防闪烁？

- **来源**：通用高频 ｜ **难度**：高 ｜ **标签**：`AI 前端` `沙箱预览` `WebContainer` `流式渲染`
- **核心要点**：
  - 沙箱预览两种主流方案：① 轻量级：iframe（配 sandbox="allow-scripts" 隔离同源 Cookie）+ 浏览器端 Babel/esbuild-wasm 实时编译预览单/多文件；② 全栈级：WebContainer（基于 WebAssembly + ServiceWorker 直接在浏览器里跑 Node.js 和 Vite dev server）
  - 安全隔离：预览 iframe 必须部署在独立子域名（防窃取主站 localStorage/Cookie），并限制危险 API 与无限循环超时
  - 流式渲染防卡顿与防闪烁：① 用 requestAnimationFrame / 50ms 节流合并 chunk 写入，避免每吐 1 个 token 就全量重渲染；② 增量解析 Markdown，遇到未闭合的 ``` 代码块围栏时先自动临时补全闭合渲染（或缓冲纯文本），防止整个页面排版跳动
- **参考答法**：核心考察两点：一是安全隔离（独立域名的 sandbox iframe 或 WebContainer，绝不能在主站上下文 eval 执行 AI 代码）；二是流式体验优化（按帧批处理更新 + 未闭合代码块补全/缓冲防闪烁）。
- **面试官连环追问**：
  - 如果 AI 生成的预览代码里不小心写了 while(true){} 死循环，怎么防止把用户主页面一起卡死？

---

## 六、我的项目深挖（nest-admin / Color 11 / 活动实践平台）

### PRJ-NA-01. 【nest-admin】结合你改造的 nest-admin，完整讲一下一个 HTTP 请求从进来到返回响应都经历了哪些关卡？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `请求生命周期` `Fastify`
- **核心要点**：
  - 底层用 Fastify 适配器（不是 Express），经全局守卫链：ThrottlerGuard（限流）→ JwtAuthGuard（认证）→ RbacGuard（授权）
  - 通过守卫后进拦截器前半段（Logging / Timeout / Idempotence / Transform）→ 全局 ValidationPipe（transform + whitelist + 422）
  - 进 Controller → Service → TypeORM Repository → 拦截器后半段用 RxJS map 包装成 { code, message, data }
  - 任意一层抛异常（HttpException / BusinessException / QueryFailedError）统一汇总到 AllExceptionsFilter
- **参考答法**：按“入口层→业务层→数据层→异常与边界→返回层”五步讲最清晰。特别强调两点设计细节：一是 Pipe 在 Guard 之后执行，未登录请求不会浪费 DTO 校验算力；二是 AllExceptionsFilter 在生产环境会隐藏 500 内部堆栈和 SQL 细节，只返回统一错误信封防信息泄露。
- **面试官连环追问**：
  - TransformInterceptor 中如果某个接口（比如文件下载或 SSE）不想被包成 { code, message, data }，项目里怎么跳过的？（@Bypass()）
  - 为什么项目里把 ValidationPipe 的 errorHttpStatusCode 显式配成了 422 而不是默认 400？

### PRJ-NA-02. 【nest-admin】你在 nest-admin 里是如何补齐双 Token 刷新（POST /auth/refresh）闭环的？过程中踩了什么真实坑？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `双Token` `轮转`
- **核心要点**：
  - 原项目有 user_refresh_tokens 表和 refreshToken 方法但无 Controller 接线，是半成品
  - 改造方案：登录改为返回 { accessToken, refreshToken } 票对；新增 @Public() POST /auth/refresh 接口
  - 链路：独立 REFRESH_TOKEN_SECRET 验签 → 查表确认在册且未过期 → 重查最新角色 → 签新票对 + cascade 删旧票对
  - 踩到的真实坑（Redis gap）：旋转后如果不把新 accessToken 写回 Redis 的 auth:token:{uid}，单点登录校验会把新票误判为“已在别处登录”直接踢下线！
- **参考答法**：这是我阶段 3 亲手做完并端到端实测的改造。除补齐路由和轮转逻辑外，最关键是发现并补上了 Redis 单点登录态（auth:token:{uid}）同步更新。我还主动梳理出当前版的 4 个待增强点：pv 写死 1 应改为读 Redis 当前值、增加 refresh 重用检测（旧票重放吊销整条票族）、并发刷新防双发票锁、以及刷新票下发前端后应配 httpOnly Cookie。
- **面试官连环追问**：
  - 为什么 /auth/refresh 接口必须贴 @Public() 而不能贴 @AllowAnon()？
  - 如果两个并发请求带着同一个旧 refreshToken 同时打到 /auth/refresh，怎么防止签出两对新票？

### PRJ-NA-03. 【nest-admin】你统计过 nest-admin 每次业务请求在进 Controller 之前就花了 6 条 SQL + 3 次 Redis，这些查询各自防什么？哪里可以优化？

- **来源**：项目 · nest-admin ｜ **难度**：高 ｜ **标签**：`nest-admin` `JWT` `撤回策略`
- **核心要点**：
  - 6 条 SQL：findUserById（防删/禁用）+ JwtStrategy 查角色 id/value×2（不信 JWT roles）+ 查 user_access_tokens（防密钥泄露伪造/支持撤回）+ RbacGuard 又查一遍角色×2
  - 3 次 Redis：token 黑名单（登出立即作废）+ PV 密码版本号（改密踢下线）+ auth:token:{uid}（单点互踢）+ 权限缓存
  - 核心优化点：JwtStrategy 已查过实时角色挂在 request.user，RbacGuard 重复查了第 2 遍，去掉可立刻从 6 条 SQL 降到 4 条
- **参考答法**：一句总结：“无状态的是 JWT 格式，有状态的是撤回策略。”验签只证明票据没被篡改，查库/查 Redis 才证明身份此刻仍然有效。我在读源码时顺手发现了 RbacGuard 重复查角色的浪费，以及 LocalGuard.canActivate 直接 return true 导致 LocalStrategy 是死代码等真实缺陷。
- **面试官连环追问**：
  - 如果业务并发变高，每次请求都查 MySQL 的 user_access_tokens 表扛不住了，怎么优化？

### PRJ-NA-04. 【nest-admin】@Public()、@AllowAnon()、@Perm() 三个装饰器有什么区别？自定义装饰器里写鉴权逻辑吗？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `RBAC` `装饰器`
- **核心要点**：
  - @Public()：认证可选，JwtAuthGuard 和 RbacGuard 都放行（登录/验证码/刷新）
  - @AllowAnon()：必须登录（request.user 须有值），但免权限码校验（个人资料/登出/查自己菜单）
  - @Perm(code)：须登录且权限比对通过才放行；未贴 @Perm() 默认不设防
  - 装饰器本身零鉴权逻辑，只调 SetMetadata 贴“纸条”；守卫用 Reflector.getAllAndOverride([handler, class]) 读纸条（方法级覆盖类级）
- **参考答法**：三者构成由松到严的访问阶梯。我在看 RbacGuard 源码时还发现一个小 Bug：原注释写“满足任一权限即可”，但代码实际写的是 payloadPermission.every(...)（全部满足 AND），如果业务想表达 OR 应该改成 .some(...)。
- **面试官连环追问**：
  - 为什么 @Public() 和 @Perm() 用 getAllAndOverride，而 @AllowAnon() 只用 reflector.get(key, handler)？

### PRJ-NA-05. 【nest-admin】用户修改密码或被管理员禁用后，如何让所有设备上的旧 Token 立刻失效？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `PV` `踢人机制`
- **核心要点**：
  - PV（Password Version）机制：登录时 JWT payload 烙入 pv: 1，Redis 存 auth:passwordVersion:{uid} = 1
  - 改密码调用 upgradePasswordV 把 Redis 中的 PV + 1；每次请求 JwtAuthGuard 比对 token.pv 与 Redis 当前值，不等直接 401
  - 管理员禁用或单点登出调用 forbidden() 直接删掉 PV key，null !== "1" 同样全端踢下线
- **参考答法**：PV 是非常优雅的 O(1) 全端失效方案，不需要维护该用户所有设备的 Token 列表。不过读源码时也发现两点不足：一是 PV 递增在 MySQL 改密事务之外，极端情况下 DB 回滚了 Redis PV 却加了；二是 generateAccessToken 里把 pv 写死了 1，改密后刷新签发的新票会立刻 401，应改为从 Redis 读当前 PV。
- **面试官连环追问**：
  - 登出时把旧 accessToken 写入 Redis 黑名单，它的 TTL 应该设多久？为什么？

### PRJ-NA-06. 【nest-admin】你在阶段 4 排查权限缓存时，发现的“缓存未命中永不回源 DB”和“无 TTL”这两个真实 Bug 是怎么回事？怎么修？

- **来源**：项目 · nest-admin ｜ **难度**：高 ｜ **标签**：`nest-admin` `Redis` `权限缓存Bug`
- **核心要点**：
  - Bug 1：getPermissionsCache 在 redis.get 返回 null 时兜底返回了 []，导致 rbac.guard.ts 的 getPermissionsCache(uid) ?? getPermissions(uid) 因为 [] 不是 null/undefined，永远不走右边查库，用户直接 403
  - Bug 2：即使改回 null 触发查库，查完也没有回写 Redis，后续每次请求都会穿透到 DB
  - Bug 3：setPermissionsCache 和 menu.service.ts 写权限缓存都没设 EX（实测 redis-cli TTL 为 -1），僵尸用户永久占内存且脏权限无兜底
  - 修法：未命中返回 null → 回源 DB → 写回 Redis 并统一加 TTL（如 30 分钟）；注意 DB 本身返回 [] 时也序列化 "[]" 缓存，顺带防缓存穿透
- **参考答法**：这是一个教科书级别的真实缓存 Bug。我用 redis-cli 实测时，12-08 登录的 auth:token:1 因为带了 86400s TTL 早就自动消失了，而 auth:permission:1 和 auth:passwordVersion:1 过了十天依然 TTL=-1 躺在 Redis 里。修复后就形成了标准的 Cache-Aside 闭环。
- **面试官连环追问**：
  - 管理员修改了某个角色的菜单权限，怎么处理 Redis 里的旧权限缓存？如果这个角色下有 1 万个用户，同步循环刷缓存会怎样？

### PRJ-NA-07. 【nest-admin】结合 captcha.controller.ts 和 captcha.service.ts，讲讲图形验证码在 Redis 里是怎么流转的？有什么安全隐患？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `Redis` `验证码安全`
- **核心要点**：
  - 生成：svg-captcha 生成 4 位纯数字 + UUID，存 SET captcha:img:{uuid} "{code}" EX 300（5 分钟过期）
  - 校验：GET 比对（忽略大小写），校验成功后 DEL 一次性消费防重放
  - 真实安全隐患：校验失败时代码直接 throw 没有删除 key！4 位纯数字只有 10000 种组合，且 captcha.controller.ts 上的 @Throttle 还被注释掉了，5 分钟内极易被暴力枚举撞库
- **参考答法**：更安全的做法是“失败即作废（或最多错 1-3 次即 DEL key 强制刷新验证码）”，同时恢复获取验证码和登录接口的限流，并增加字符集复杂度（字母+数字）。
- **面试官连环追问**：
  - 为什么验证码 Key 必须设置 TTL？不设 TTL 会导致什么生产事故？

### PRJ-NA-08. 【nest-admin】你在事务实测中发现 user.service.ts 存在“事务逃逸”缺陷，具体是什么？为什么事务回调里不能用 this.xxxRepository？

- **来源**：项目 · nest-admin ｜ **难度**：高 ｜ **标签**：`nest-admin` `事务` `连接池`
- **核心要点**：
  - 核心心智模型：事务是“连接级状态”，同一事务内所有 SQL 必须走从连接池借出的同一条带 BEGIN 的连接
  - 回调内用 this.xxxRepository 会从连接池另借一条 autocommit 连接，直接逃逸事务无法回滚
  - 真实缺陷：user.service.ts 的 update() 回调里调了 forceUpdatePassword，内部用 repository 改密码，哪怕后面抛异常回滚了，密码改动也已经 autocommit 回滚不掉！
  - 正确写法：事务回调内所有读写全部使用传入的 manager（或 manager.withRepository）
- **参考答法**：我在创建用户事务里手动埋 throw 实测验证过：用 manager 写 sys_user 和 sys_user_roles 后抛错，两张表全部回滚干净，但自增 id=30 不会回收（下一次直接 31，这是为了并发性能无锁分配）。
- **面试官连环追问**：
  - 为什么不能在事务回调里手写 COMMIT/ROLLBACK？如果事务中途报错，Redis 里的改动会跟着 MySQL 一起回滚吗？

### PRJ-NA-09. 【nest-admin】你在项目里排查并修复了哪些 N+1 查询？请举一个你亲手优化的真实案例。

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `N+1` `SQL优化`
- **核心要点**：
  - 发现的 3 种形态：① 循环 N+1（dept.service getDeptTree）；② 递归 N+1（menu.service findChildMenus，三层树可飙到上百条）；③ 并发扇出 N+1（refreshOnlineUserPerms 用 Promise.all 瞬间打爆连接池）
  - 实测手术：查询角色关联菜单数时，12 个角色原本发 13 条 SQL，改成 LEFT JOIN + COUNT(menu.id) + GROUP BY 后合并为 1 条 SQL，耗时仅 8ms
  - 细节坑：必须 COUNT(menu.id) 而非 COUNT(*)，否则没有菜单的角色会被错算成 1
- **参考答法**：N+1 慢在每条 SQL 的网络往返与解析固定税。我把项目里三种形态都定位了一遍，并用 LEFT JOIN + GROUP BY 把角色菜单统计压到 1 条 SQL 8ms，树结构场景则推荐一次查全表在内存里用 Map O(N) 组装树。
- **面试官连环追问**：
  - 为什么 Promise.all(users.map(u => 查库)) 虽然总耗时变短了，在生产环境反而可能比串行循环更危险？

### PRJ-NA-10. 【nest-admin】你在 sys_user_roles 表实测最左前缀时，复合主键是 (user_id, role_id)，为什么单独按 role_id 查询居然也走了索引？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `索引` `EXPLAIN`
- **核心要点**：
  - 按最左前缀，PRIMARY(user_id, role_id) 确实服务不了单独查 role_id
  - 实测发现该表有 3 个索引：复合主键 (user_id, role_id) + 外键自动索引 (user_id) + 外键自动索引 (role_id)
  - 单独查 role_id 命中了第 3 个外键索引，EXPLAIN 显示 type=ref，且因为二级索引叶子存主键值（含 user_id），如果只查两列还能触发 Extra=Using index（覆盖索引免回表）
- **参考答法**：不能死背八股，一定要跑 SHOW INDEX 和 EXPLAIN 看真相。MySQL/InnoDB 会自动为主键、唯一约束、外键三类列建索引，但普通业务查询字段（如 status + created_at）必须显式加 @Index 联合索引。
- **面试官连环追问**：
  - EXPLAIN 里的 type 字段从好到差常见有哪些级别？const 和 ref 的区别是什么？

### PRJ-NA-11. 【nest-admin】TypeORM 的 paginate 带 JOIN 分页时，为什么查 1 页数据会发出 2~3 条 SQL？这是 N+1 吗？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `分页` `TypeORM`
- **核心要点**：
  - 不是 N+1！是 TypeORM 为解决“一对多 JOIN 导致 LIMIT 行数膨胀”采用的两段式分页
  - 第 1 条：SELECT DISTINCT user.id ... LIMIT/OFFSET 先精确捞出当页 N 个主键 ID
  - 第 2 条：WHERE user.id IN (这 N 个 ID) 再带 LEFT JOIN 捞完整实体数据；第 3 条：COUNT(DISTINCT user.id) 算总数
  - 不管每页 10 条还是 100 条，SQL 条数恒定为 2-3 条（O(1)），而非随行数线性增长
- **参考答法**：如果直接对一对多 LEFT JOIN 加 LIMIT 10，一个用户有 5 个角色就会占掉 5 行，导致一页只查出 2 个用户。两段式分页先 DISTINCT 锁主键再 IN 捞详情，是框架的正确设计。
- **面试官连环追问**：
  - 如果表里没有 JOIN 关联查询，TypeORM 还会走两段式吗？

### PRJ-NA-12. 【nest-admin】你在 cache.service.ts 里看到了 cleanCatch / cleanAllRedisKey 用了 redis.keys(...)，有什么生产风险？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `Redis` `缓存清理`
- **核心要点**：
  - cache.service.ts:58 和 :64 直接调了 redis.keys("*") / redis.keys("api-cache:*")
  - Redis 是单线程执行命令，生产环境 Key 数量大时 KEYS 会长时间阻塞整个 Redis 实例，导致全站超时雪崩
  - 另外 redis.util.ts 里残留着 m-shop: 前缀，与 genRedisKey.ts 的前缀体系不统一
  - 改法：用 ioredis 的 scanStream() 分批游标扫描，配合 pipeline + unlink 异步删除
- **参考答法**：读开源项目不能照单全收，像 KEYS * 和无 TTL 权限缓存这种在本地几十个 Key 时测不出问题，上了生产就是定时炸弹。
- **面试官连环追问**：
  - 为什么说在 Redis 里给 Key 统一加业务冒号前缀（如 auth:permission:1）很重要？

### PRJ-NA-13. 【nest-admin】项目自带的 IdempotenceInterceptor 是怎么实现的？里面有没有并发竞态隐患？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `幂等` `竞态条件`
- **核心要点**：
  - 原理：从 Header 读 Idempotence-Key（或请求特征哈希），查 Redis 存在就拒绝重复提交，不存在则写入 "0"（处理中）EX 过期时间，结束后改为 "1" KEEPTTL
  - 并发竞态隐患：如果先 redis.get 再 redis.set（两条非原子命令），两个毫秒级并发请求可能同时 get 到 null，双双穿透执行
  - 改进：必须改成一条原子命令 redis.set(key, "0", "EX", expired, "NX")，只有返回 "OK" 的请求才放行
- **参考答法**：判断并发安不安全，就看“检查 + 写入”是不是原子的。把 get+set 升级成 SET NX EX，就能彻底堵住双击并发穿透。
- **面试官连环追问**：
  - 如果接口执行到一半抛了业务异常，幂等拦截器应该保留 key 还是删掉 key？

### PRJ-NA-14. 【nest-admin】task.service.ts 初始化定时任务时用了 redis.setnx(initKey, timestamp)，这种分布式锁写法有什么坑？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `分布式锁` `定时任务`
- **核心要点**：
  - 坑 1：单用 setnx 没原子设置过期时间，若加锁后进程崩溃，锁永远不释放导致死锁
  - 坑 2：如果后面只用 del(initKey) 释放而没校验 value，业务超时后锁自动过期被实例 B 抢到，实例 A 跑完会误删实例 B 的锁
  - 标准写法：SET initKey uuid NX EX 30 + 释放时用 Lua 脚本比对 uuid 一致再 DEL
- **参考答法**：多实例部署时，每个 NestJS 实例启动都会触发定时任务初始化，用分布式锁保证只有一个实例初始化是正确思路，但实现上必须升级为 SET NX EX + Lua 释放，避免死锁和误删。
- **面试官连环追问**：
  - 除了启动初始化，定时任务本身在多实例部署下如何避免重复触发执行？

### PRJ-NA-15. 【nest-admin】登录接口贴了 @UseGuards(LocalGuard)，密码校验真的是 Passport LocalStrategy 做的吗？

- **来源**：项目 · nest-admin ｜ **难度**：低 ｜ **标签**：`nest-admin` `LocalGuard` `源码阅读`
- **核心要点**：
  - 不是！LocalGuard.canActivate() 直接写了 return true，根本没调 super.canActivate(context)
  - 导致 LocalStrategy.validate() 和 AuthService.validateUser() 成了从不执行的死代码
  - 真实密码校验（md5(password + psalt)）发生在后面的 AuthService.login() 里
- **参考答法**：这是我逐行跟踪登录链路时挖出的项目真实缺陷。面试时主动举这种“源码里表里不一的坑”，能立刻证明自己真的精读过代码而不是背概念。
- **面试官连环追问**：
  - 登录报错时，为什么用户名不存在和密码错误都要统一返回“用户名或密码错误”？

### PRJ-NA-16. 【nest-admin】创建用户时代码里已经先 findOneBy({ username }) 检查重名了，为什么数据库还要加 @Column({ unique: true })？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `唯一约束` `并发`
- **核心要点**：
  - 应用层 findOneBy 是为了给用户友好的 BusinessException 提示
  - 并发下两个相同 username 请求可能同时通过 findOneBy（都查不到），接着同时 INSERT
  - 数据库唯一索引（UNIQUE）才是并发下防止脏数据的最后且唯一安全防线
- **参考答法**：工程上叫“应用层前置校验 + 数据库约束兜底”双保险：前者管用户体验，后者管并发数据一致性。
- **面试官连环追问**：
  - 当并发请求撞上数据库唯一索引报错（ER_DUP_ENTRY）时，后端应该返回 500 还是转换成友好业务提示？

### PRJ-NA-17. 【nest-admin】clearLoginStatus 在开启多端登录（multiDeviceLogin=true）和关闭单点登录时，清理策略有什么不同？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `登出` `多端登录`
- **核心要点**：
  - 公共动作：先把当前 accessToken 写入 Redis 黑名单，TTL 设为该 Token 剩余有效期（exp - now），让它与封禁对象同寿
  - multiDeviceLogin=true：只从 DB 删除当前这条 accessToken（cascade 级联删对应 refreshToken），不影响用户其他设备
  - multiDeviceLogin=false：调用 forbidden(uid) 清掉 auth:passwordVersion / auth:token / auth:permission 和在线 key，全端立即失效
- **参考答法**：黑名单 TTL 设成 Token 剩余寿命非常关键：设短了留安全窗口，设永久则是垃圾占内存。
- **面试官连环追问**：
  - 如果 multiDeviceLogin=true 允许同时登 3 台设备，单点校验用的 auth:token:{uid} 会不会冲突？怎么改？

### PRJ-NA-18. 【nest-admin】RbacGuard 里有“roles.includes(Roles.ADMIN) 直接 return true”的管理员短路逻辑，这样写安全吗？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `RBAC` `数据安全`
- **核心要点**：
  - 安全的前提是 roles 来自数据库实时查询（getRoleValuesByUid），绝对不能信 JWT payload 里的 roles 快照
  - 因为 JWT 签发后内容不可变，如果管理员被降权，不查库就会继续拥有超级权限
- **参考答法**：管理员短路和“不信任 JWT roles”是一体两面：有了可信的实时角色来源，短路才能既安全又省去后面查权限表的开销。
- **面试官连环追问**：
  - 如果某后台接口忘记贴 @Perm() 装饰器，在 nest-admin 当前的 RbacGuard 里会被拦截还是放行？怎么更安全？

### PRJ-NA-19. 【nest-admin】TypeORM 里 save、update、remove、delete 这四个方法有什么核心区别？

- **来源**：项目 · nest-admin ｜ **难度**：低 ｜ **标签**：`nest-admin` `TypeORM` `CRUD`
- **核心要点**：
  - save：会先查再决定 INSERT 或 UPDATE，支持级联关系保存并触发 Entity Listener/Subscriber 钩子；update 直接发一条 SQL UPDATE，快但不触发钩子、不处理关联
  - remove：接收实体实例，触发钩子与级联删除；delete 直接按条件发 DELETE SQL，性能高但不触发钩子
- **参考答法**：批量改单个状态字段用 update/delete 省掉无谓的 SELECT；涉及关联表级联维护或需要触发实体验证/审计钩子时用 save/remove。
- **面试官连环追问**：
  - 为什么 Entity 里声明了 @ManyToMany 关系，直接调 find() 还是拿不到关联数据？

### PRJ-NA-20. 【nest-admin】你在 .env.development 里看到项目强制要求 JWT_SECRET 和 REFRESH_TOKEN_SECRET 独立且 ≥32 位，为什么要分开两个密钥？

- **来源**：项目 · nest-admin ｜ **难度**：中 ｜ **标签**：`nest-admin` `安全` `密钥管理`
- **核心要点**：
  - 职责隔离：如果共用同一密钥，攻击者可能拿普通 Access Token 去冒充 Refresh Token 调用 /auth/refresh，或者反过来拿长效 Refresh Token 直接当业务凭证
  - 独立密钥后，verifyRefreshToken 用专属密钥验签，彻底杜绝两类票据混用
  - 启动时强制校验长度≥32位并拒绝已知占位值，防止弱密钥上线被离线爆破签名
- **参考答法**：双 Token 体系里，Access 和 Refresh 不仅生命周期不同、payload 不同（refresh 不含业务身份），签发密钥也必须严格隔离。
- **面试官连环追问**：
  - 如果线上不小心泄露了 JWT_SECRET，需要更换密钥时怎么尽量减少对在线用户的冲击？

### PRJ-C11-01. 【Color 11】介绍一下 Color 11（dopamine-wardrobe）的整体技术架构，以及你是如何用 Monorepo 保证跨端契约一致的？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `Monorepo` `契约同源`
- **核心要点**：
  - pnpm Monorepo：apps/api（NestJS + Prisma + PostgreSQL）+ apps/mobile（Flutter）+ services/vision（Python FastAPI 视觉服务）+ packages/shared
  - packages/shared 作为 TS 侧 DTO/枚举/错误码的唯一事实来源，编译出 dist/.d.ts 供后端和未来 Next.js 管理台共享
  - Flutter 端通过后端 Swagger/OpenAPI 文档配合 swagger_parser + freezed 生成强类型 Dart 客户端与模型，避免手写字段拼错
- **参考答法**：Color 11 是面向女性用户的智能穿搭管理与 AI 造型师 App。架构上采用“模块化单体 + 异构视觉微服务”：业务核心留在 NestJS + PostgreSQL 保持开发效率，视觉抠图拆给 Python FastAPI，契约以 packages/shared 和 OpenAPI 为准绳实现前后端强类型同步。
- **面试官连环追问**：
  - 当 packages/shared 新增一个枚举值（如新增穿搭场景）时，你的完整同步与回归流程是什么？

### PRJ-C11-02. 【Color 11】用户拍照上传衣服后，从原图上传到纯白底抠图与属性识别的全链路是怎么走的？视觉服务挂了怎么降级？

- **来源**：项目 · Color 11 ｜ **难度**：高 ｜ **标签**：`Color 11` `FastAPI` `视觉抠图` `降级`
- **核心要点**：
  - 链路：Flutter 选图 → 上传原图 → 调 NestJS /v1/clothing/analyses → 按 AI_PROVIDER 路由至本地 FastAPI（services/vision:8100/analyze）或云端 Gemini 视觉模型
  - 返回内容：白底抠图（matteBase64 落存储）、品类与置信度、HSV/HEX 主色与辅色、适用季节、风格与建议名称
  - 真实降级机制：当本地 FastAPI 未启动、未配 API Key 或网络超时时，CapturePage 捕获异常不阻断录入，展示清晰提示并切换回原图让用户先存入衣柜或点击重试
- **参考答法**：我专门设计了可插拔的视觉识别策略（本地零大模型 FastAPI 抠图服务 + 云端 Gemini 备选），既把日常开发和基础抠图的 Token 成本打到 0，又在前端做了优雅降级——哪怕视觉服务宕机，用户依然能完成衣物录入闭环。
- **面试官连环追问**：
  - 为什么把抠图放在 Python FastAPI 独立服务里，而不是直接全调云端多模态大模型？

### PRJ-C11-03. 【Color 11】为什么衣物颜色要同时存 HSV（h/s/v）、hex 和 colorFamily 枚举，而不是只存一个 hex 字符串？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `HSV色彩` `数据建模`
- **核心要点**：
  - hex 只适合前端直接渲染色卡，很难直接做“同色系归类”“暖冷调判断”和“色相环邻近色/互补色搭配计算”
  - HSV 把色相（h: 0-360）、饱和度（s: 0-1）、明度（v: 0-1）解耦，规则引擎可直接算色相夹角（同类色/邻近色/撞色/互补色）
  - 冗余 colorFamily（red/blue/white 等）和冷暖调便于数据库建索引做“色彩衣柜”聚合统计与筛选
- **参考答法**：这是典型的“按计算场景建模”：hex 负责展示，HSV 负责配色算法计算，colorFamily 负责 SQL 索引筛选和色彩墙分组，三者各司其职。
- **面试官连环追问**：
  - 衣柜色系分布摘要（color-summary）接口在首页每次进入都会查，怎么用 Redis 缓存并保证增删衣物后数据立即可见？

### PRJ-C11-04. 【Color 11】首页“今日穿搭推荐”是怎么结合衣柜单品、天气、色系和身材档案（body-profile）生成的？衣柜衣服太少怎么办？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `推荐引擎` `身材档案`
- **核心要点**：
  - 多维输入：用户衣柜 active 单品 + 定位实时天气（温度决定厚度/外套）+ 色彩关系（同色/邻近/撞色）+ 用户身材档案（H/梨型/苹果型/X 型等修饰建议）
  - 冷启动分级状态：衣柜 < 5 件时首页给出引导录入空态与灵感库兜底；≥ 5 件展示后端推荐搭配卡片，附带“色系理由 + 身材适配理由”，支持“换一套”和“收藏搭配”
  - 规则引擎（outfit-rule-engine）独立封装并配有 Vitest 单测覆盖核心匹配逻辑
- **参考答法**：我把推荐做成“确定性规则引擎打底 + AI 理由/智能体增强”两层：基础推荐响应快、0 Token 成本且逻辑可单测；等数据足够或用户主动发起目的地咨询时，再由 AI 智能体深度编排。
- **面试官连环追问**：
  - 用户点击“换一套”时，如何避免连续刷出重复的搭配组合？

### PRJ-C11-05. 【Color 11】把阶段 4（Redis）迁移到 Color 11 后，你打算把缓存加在哪些接口上？Key 和失效策略怎么设计？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `Redis` `缓存设计`
- **核心要点**：
  - 1. 外部天气缓存：c11:weather:{city}，TTL 30 分钟，减少外部天气 API 调用与延迟
  - 2. 衣柜色彩摘要：c11:color-summary:{uid}，TTL 30 分钟；在新建/修改/删除/归档衣物时主动 DEL 失效（Cache-Aside）
  - 3. 首页今日推荐：c11:home-recommend:{uid}:{date}:{weatherBucket}，TTL 2 小时，衣物或身材档案更新时主动失效
  - 空衣柜也缓存空结构（短 TTL）防缓存穿透，绝不用永不过期的 Key
- **参考答法**：优先挑“读多写少、计算/外部调用贵”的三个点上缓存，并且严格做到“改库后主动删缓存 + TTL 兜底”，保证用户刚录入新衣服回到首页立刻能看到色彩摘要刷新。
- **面试官连环追问**：
  - 如果用户短时间内批量录入 5 件衣服，每次都删缓存会有性能问题吗？

### PRJ-C11-06. 【Color 11】针对衣物抠图分析（POST /v1/clothing/analyses）和保存搭配（POST /v1/outfits），如何设计限流与幂等？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `限流` `幂等`
- **核心要点**：
  - 幂等：自定义 @Idempotence() 装饰器 + 拦截器，客户端带 Idempotence-Key，服务端用原子命令 SET c11:idem:{uid}:{key} "0" NX EX 60 拦截弱网重试/手抖双击
  - 限流：@nestjs/throttler 接 Redis 存储，按 userId 对耗算力/烧钱的 AI 分析与推荐接口限流（如每分钟 10 次），超限返回 429
  - 异常恢复：若后端内部报错（非业务重复），catchError 里删除占位 key 允许用户立即重试
- **参考答法**：AI 视觉分析单次耗 GPU 或云端 Token，一旦前端弱网超时重试或被恶意刷接口，成本立刻失控。用 Redis 原子幂等防误触发、按用户限流防恶意刷，是上线前必补的工程防线。
- **面试官连环追问**：
  - 如果用户同时在两台设备触发“身材分析”或“衣柜重算”，怎么用 Redis 分布式锁防并发重复计算？

### PRJ-C11-07. 【Color 11】为什么适合把衣物抠图/分析（analyses）改造成 Bull 异步队列？状态机和失败重试怎么设计？

- **来源**：项目 · Color 11 ｜ **难度**：高 ｜ **标签**：`Color 11` `Bull队列` `异步抠图`
- **核心要点**：
  - 痛点：视觉抠图 + 属性识别耗时 3–15 秒，同步 HTTP 占用连接且易触发网关超时，并发一高会打爆 FastAPI 推理服务
  - 契约已就绪：AnalysisStatus 本身定义了 processing / succeeded / failed 三态
  - 队列改造：Controller 落库建 analysis 记录（processing）→ 以 analysisId 为 jobId 入 Bull 队列秒回 → Worker 控并发调 FastAPI/Gemini → 落库更新状态；失败指数退避重试 2 次，仍失败标 failed 记录 errorMessage
- **参考答法**：把同步抠图改成 Bull 队列后，既能让前端体验变成“拍完立刻继续拍下一件，后台静默抠图”，又能通过 Worker concurrency 精准保护 Python 视觉服务不被并发打挂，同时无缝承接二期的虚拟试穿生图长任务。
- **面试官连环追问**：
  - Worker 抠完图后，客户端怎么第一时间知道结果？轮询和 SSE 怎么选？

### PRJ-C11-08. 【Color 11】SSE 在 Color 11 里有哪两个核心应用场景？后端连接管理要注意什么？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `SSE` `实时通知`
- **核心要点**：
  - 场景 1（任务完成通知）：Bull Worker 抠图/生图完成后，通过 SSE 推 analysis:completed 事件给对应 uid，客户端直接刷新衣柜卡片，替代高频轮询
  - 场景 2（AI 智能体流式输出）：目的地穿搭智能体逐字流式输出搭配思路与理由，降低首字等待焦虑
  - 工程细节：定时 ping 心跳防代理断连、监听 close 事件清理连接 Map、多实例时经 Redis Pub/Sub 路由消息
- **参考答法**：两个场景都是服务端单向推送，用同一套 SSE 基础设施就能全部覆盖，不需要引入沉重的 WebSocket 协议。
- **面试官连环追问**：
  - 如果用户提交抠图后直接切后台杀了 App，SSE 没收到推送，重新打开怎么拿到结果？

### PRJ-C11-09. 【Color 11】规划中的“目的地穿搭智能体”怎么用 Agent + Function Calling / MCP 架构落地？有哪些工具？

- **来源**：项目 · Color 11 ｜ **难度**：高 ｜ **标签**：`Color 11` `AI Agent` `Function Calling`
- **核心要点**：
  - 核心场景：“下周去大理洱海拍照，从我衣柜里搭 3 套并说明原因，缺什么给我补购建议”
  - 工具集（Tools）：① getDestinationWeather（查目的地天气/温差）；② queryUserWardrobe（按季节/色系/品类查用户衣柜）；③ getUserBodyProfile（查身材档案）；④ searchStyleKnowledge（pgvector RAG 查目的地背景色与风格指南）
  - 执行流：Agent 先拆解意图并并行/顺序调工具 → 结合用户真实衣物生成结构化 3 套搭配 + 理由 + 缺口单品 → 流式 SSE 返回前端渲染成可交互搭配卡
- **参考答法**：这和普通聊天机器人本质不同：它不是泛泛给建议，而是通过 Function Calling/MCP 安全读取用户自己的真实衣柜、身材数据和实时天气，把大模型变成“认识你每一件衣服的私人造型师”。
- **面试官连环追问**：
  - 怎么保证 Agent 在调用 queryUserWardrobe 工具时，绝对不会查到其他用户的衣柜？

### PRJ-C11-10. 【Color 11】PostgreSQL + pgvector 在 Color 11 里可以落地哪些真实 RAG 场景？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `RAG` `pgvector`
- **核心要点**：
  - Color 11 数据库本来就是 PostgreSQL，直接启用 pgvector 扩展零额外运维成本
  - 场景 1（穿搭/目的地知识库 RAG）：把热门打卡地背景色调、色彩搭配理论、身材扬长避短指南切片向量化，供智能体检索引用
  - 场景 2（语义搜衣柜）：把用户每件衣服的品类+颜色+材质+风格描述转成 Embedding，支持自然语言搜“适合去海边拍照的温柔长裙”
- **参考答法**：业务表和向量表在同一个 PostgreSQL 里，最大的好处是可以一条 SQL 同时做 user_id = ? AND status = "active" 的精确过滤和向量相似度排序，权限隔离天然可靠。
- **面试官连环追问**：
  - 用户修改了某件衣服的标签或季节后，对应的向量怎么同步更新？

### PRJ-C11-11. 【Color 11】产品规划中“全身照虚拟试穿 + 拍照姿势引导”，为什么技术上要分 2D 生成与 3D 骨骼两步走？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `产品架构` `虚拟试穿`
- **核心要点**：
  - 痛点：把用户随手拍的一张衣服平面图实时转成高质量 3D 布料模型，目前业界不稳定且算力极贵
  - 务实分期：1.5 期先接成熟 2D Virtual Try-On API 验证付费意愿；二期做全身照骨骼关键点识别 + 姿势引导 + 2D 高清试穿合成（前端拖拽先给即时粗略预览，确认后异步生成高清图）
  - 合规与隐私：全身照属敏感个人信息，必须单独授权、支持一键彻底删除、限制 18+，并提前准备国内生成式 AI 备案
- **参考答法**：技术选型必须服务商业验证。用最小成本先验证“用户愿不愿意为上身效果付费”，再逐步加码数字分身和实时取景框骨架叠加，避免一上来陷入高风险 3D 研发泥潭。
- **面试官连环追问**：
  - 虚拟试穿单次生图成本高，商业化上怎么设计会员体系和点数防刷？

### PRJ-C11-12. 【Color 11】如果给虚拟试穿、AI 目的地穿搭智能体设计“免费额度 + 会员/点数包”，后端扣费系统怎么防超扣和丢单？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `商业化` `Token计费`
- **核心要点**：
  - 表设计：user_quota（总点数/已用点数/会员到期时间）+ quota_ledger（流水明细，关联 requestId/jobId 防重）
  - 防超扣：事务内条件更新 UPDATE user_quota SET used = used + cost WHERE user_id = ? AND (total - used) >= cost
  - 失败退款：AI 生图/调用失败时，按原流水 jobId 幂等退还点数，保证用户不花冤枉钱
- **参考答法**：核心是“流水表 + 余额条件更新 + 失败幂等冲正”。任何扣点和退点都绑定唯一业务任务 ID，哪怕队列重试也不会多扣或多退。
- **面试官连环追问**：
  - 为什么一定要有 quota_ledger 流水表，而不能只在 user_quota 上直接加减数字？

### PRJ-C11-13. 【Color 11】之前遇到过“上传衣服没抠图，排查发现本地 services/vision FastAPI 忘了启动”，怎么从工程化角度根治这类多服务联调问题？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `Docker Compose` `工程化`
- **核心要点**：
  - 统一编排：把 Postgres、Redis、NestJS API、Python services/vision 全放进 docker-compose.yml，一条 pnpm infra:up 拉齐全部依赖
  - 健康检查：给 FastAPI 加 /health 端点，NestJS 启动或 /health 聚合检测本地视觉服务连通性并打印清晰告警
  - 明确错误透出：降级提示里区分“服务未启动/超时/模型报错”，配合日志定位秒级排障
- **参考答法**：多服务项目最忌讳靠人脑记“要开三个终端分别敲三条命令”。通过 Docker Compose 统一编排 + healthcheck + 清晰降级提示，新环境 1 分钟即可跑通。
- **面试官连环追问**：
  - Python FastAPI 服务打 Docker 镜像时，怎么避免每次改代码都重新下载几百 MB 的 pip 视觉依赖？

### PRJ-C11-14. 【Color 11】你的 C 端是 Flutter，但求职目标偏 AI 前端 / AI 全栈（Next.js + React Flow），你在 Color 11 里怎么补齐这块拼图？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `Next.js` `React Flow`
- **核心要点**：
  - 在 Monorepo 中新增 apps/admin（Next.js App Router 运营与 AI 编排工作台），直接复用 apps/api 和 packages/shared
  - 三大核心页面：① 穿搭/目的地 RAG 知识库文档管理与 Chunk/Top-K 调参台；② React Flow 可视化穿搭 Agent 工作流画布；③ 流式对话调试（Fetch ReadableStream + AbortController）与 Token/额度看板
- **参考答法**：C 端 Flutter 负责移动端拍照与穿搭体验，B 端 Next.js 负责知识库运营和 Agent 工作流可视化编排，两套前端共享同一套 NestJS 后端和 TS 契约，既符合真实企业架构又完整覆盖 AI 全栈硬核能力。
- **面试官连环追问**：
  - 为什么把 React Flow 放在内部运营工作台，而不是硬塞进 C 端穿搭 App 里？

### PRJ-C11-15. 【Color 11】后端同时支持微信登录和密码登录（wechat-login / password-auth），用户身份体系怎么设计才不会产生重复账号？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `认证` `多方式登录`
- **核心要点**：
  - 拆分主用户表（users）与第三方身份绑定表（user_identities：provider + openid/unionid 联合唯一索引）
  - 微信登录先查 identity 表，命中直接签发系统 Token；未命中则自动建用户并绑定，支持后续绑定手机号/密码合并
  - 所有登录方式最终收敛到同一套 JWT 签发与 AuthGuard 鉴权逻辑
- **参考答法**：把“用户主体”和“登录凭证”解耦，后续无论扩展 Apple 登录、短信验证码登录还是 Web 后台扫码登录，都不需要改 users 表核心结构。
- **面试官连环追问**：
  - 开发期 Flutter 客户端支持 SKIP_AUTH=true 跳过登录，怎么确保这种开关绝对不会被误打进线上生产包？

### PRJ-C11-16. 【Color 11】你在开发首页联调时，前后端测试是怎么配合保证重构不破坏既有功能的？

- **来源**：项目 · Color 11 ｜ **难度**：低 ｜ **标签**：`Color 11` `测试` `质量保障`
- **核心要点**：
  - 后端 apps/api：Vitest 跑 9 个测试文件 / 41 条单测（覆盖规则引擎、色彩摘要、身材档案、微信/密码登录、视觉服务），外加 tsc --noEmit 全量类型检查
  - 移动端 apps/mobile：flutter analyze（0 warning）+ widget_test 覆盖空衣柜、<5 件、≥5 件推荐切换收藏、定位权限拒绝等全部 UI 状态
  - 规范纪律：每次改契约先跑 build:shared → typecheck → 单测
- **参考答法**：测试不仅防回归，更是在快速迭代首页布局（比如把天气条合进顶部单行 Header）时，能立刻暴露出受影响的交互状态和异步时序问题。
- **面试官连环追问**：
  - 异步操作触发的 SnackBar 在测试中为什么直接 pump() 抓不到、pumpAndSettle() 又太晚消失了？

### PRJ-C11-17. 【Color 11】衣物原图和抠图后的白底图如何存储？本地 uploads 目录和对象存储（Supabase Storage/OSS）迁移时怎么解耦？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `图片上传` `存储`
- **核心要点**：
  - 数据库只存相对路径（originalPath / mattePath），绝不把写死域名和协议的完整 URL 存死在库里
  - 后端抽象 StorageProvider 接口（本地磁盘实现 vs 对象存储 Signed URL 实现），切换存储介质零业务代码改动
  - 展示时统一由配置拼接 CDN 域名或签发临时访问 URL，并按用户 ID 分目录方便隐私一键清理
- **参考答法**：开发期用本地磁盘零成本跑通，上线直接切到对象存储 + CDN，因为库里只存逻辑 path，不需要刷库迁移数据。
- **面试官连环追问**：
  - 用户上传 10MB 原图时，在哪一端做压缩和格式限制最合理？怎么防伪造文件后缀上传恶意脚本？

### PRJ-C11-18. 【Color 11】Flutter 端首页同时依赖衣柜列表、天气、今日推荐、身材档案、色彩摘要 5 个数据源，如何避免首屏串行瀑布流和局部刷新卡顿？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `前端架构` `状态管理`
- **核心要点**：
  - 按业务域拆分独立 Riverpod Provider（wardrobe / weather / home_recommend / body_profile / color_summary）
  - 首屏并行发起各自请求，每个卡片独立加载与骨架屏占位，不因天气定位慢阻塞衣柜推荐渲染
  - 局部 watch 精准订阅，点击“换一套”或“收藏”只重绘推荐卡片，不牵连顶部天气和底部色彩墙
- **参考答法**：这个思路和 React 里的 TanStack Query + Zustand 切片订阅完全一致：数据源并行解耦、容错隔离、局部精准重绘。
- **面试官连环追问**：
  - 后端接口未启动或弱网时，客户端怎么设计兜底体验而不直接白屏报错？

### PRJ-C11-19. 【Color 11 · 最新落地】AI 造型师智能体（AgentChatService）是如何实现多意图自动识别、多轮上下文记忆与工具步骤透明化的？

- **来源**：项目 · Color 11 ｜ **难度**：高 ｜ **标签**：`Color 11` `AI Agent` `多意图路由` `上下文记忆`
- **核心要点**：
  - 4 种业务意图自动识别与纠偏（detectIntent）：PLACE（去哪拍/旅游穿搭）、DAILY（今日/通勤穿搭）、ITEM（围绕单品配搭）、PRE_BUY（买前百搭度/复穿率评估）
  - 持久化多轮记忆：通过 PostgreSQL 的 agent_sessions + agent_messages 两张表保存会话与结构化 payload（建联合索引 [userId, updatedAt] 与 [sessionId, createdAt]），每次对话自动加载历史上下文
  - 工具步骤可观测（toolSteps）：向前端透出“已自动识别意图 → 已加载 N 条上下文 → 已分析目的地与天气 → 已检索衣柜 M 件单品 → 已生成 K 套方案”，提升 AI 交互信任感
- **参考答法**：这不是简单透传一个 Chat API，而是带业务意图路由的垂直 Agent：先用规则/自然语言自动纠偏意图，再按意图调度天气服务、衣柜查询、规则引擎或买前评估模型，并把每步执行状态通过 toolSteps 返回前端，同时前置过一次 assertTextSafe 内容安全审核。
- **面试官连环追问**：
  - 为什么先用轻量正则/规则做意图识别和纠偏，而不是每句话都多调一次大模型做分类？（降低首字延迟 TTFT 且省 1 次 LLM 调用成本）

### PRJ-C11-20. 【Color 11 · 最新落地】AI 虚拟试穿模块（TryOnService）是怎么设计的？全身照这种敏感隐私数据怎么保证安全合规？

- **来源**：项目 · Color 11 ｜ **难度**：高 ｜ **标签**：`Color 11` `虚拟试穿` `隐私合规` `多模态`
- **核心要点**：
  - 隐私最小化硬约束：用户上传的全身照（personImageDataUrl）**仅在内存中传给多模态生图模型，绝不落盘、绝不写数据库**，库里 TryOnTask 只保存脱敏后的任务元数据、所选 clothingIds、姿势预设和生成结果路径
  - 5 套场景化拍照姿势预设（街拍漫步/咖啡馆坐姿/海边回眸/对镜自拍/极简画报）：同时产出英文生图提示词 + 中文机位/手势/表情/光线摄影指导（poseGuide JSON）
  - 安全前置校验：校验 data:image/ 前缀、场景描述文本过安全风控、解码前 64 字节做图片文件头魔数（Magic Bytes）校验防伪装文件
- **参考答法**：全身照属于高度敏感的个人生物/肖像信息，我直接在架构层面规定“原图只过内存不落盘”，既极大降低数据泄露风险与存储成本，也符合隐私合规最小化原则。
- **面试官连环追问**：
  - 虚拟试穿生图耗时较长（10-30 秒），目前同步等和后续改异步队列 + SSE 推送各有什么权衡？

### PRJ-C11-21. 【Color 11 · 最新落地】会员体系（MembershipService）和 @AiQuota 限流守卫是怎么联动控制 AI 成本的？如果 Redis 挂了会怎样？

- **来源**：项目 · Color 11 ｜ **难度**：高 ｜ **标签**：`Color 11` `会员体系` `AiQuotaGuard` `限流`
- **核心要点**：
  - 自定义装饰器 + 守卫：@AiQuota("tryon" | "analyze" | "agent" | "body") 配合 AiQuotaGuard 用 Reflector 读取元数据，做到业务接口零侵入
  - 双维度限流：① 分钟级防刷（c11:rl:min:{bucket}:{uid}:{minuteSlot}，TTL 65s，默认 10 次/分）；② 日级分桶额度（c11:rl:day:{bucket}:{uid}:{YYYY-MM-DD}，TTL 90000s）
  - 会员权益联动：查用户 membershipTier === "pro" 且 membershipExpiresAt > now，Pro 会员每日额度自动享受 10 倍（PRO_QUOTA_MULTIPLIER），超限返回 HTTP 429 与明确中文提示
  - 高可用降级：Redis 不可用或未启用时，自动降级到进程内 sharedMemoryCounters 计数，既不让服务崩溃也不至于彻底裸奔；订单金额用 amountFen（整数“分”）存库避免浮点误差
- **参考答法**：AI 接口每次调用都要花真金白银，所以我在 Guard 层统一做了“分钟防刷 + 每日分桶配额 + Free/Pro 权益联动 + Redis 异常降级内存计数”四合一设计，财务字段全部以“分”为单位用 Int 存储。
- **面试官连环追问**：
  - 日级限流 Key 的 TTL 为什么设为 90000 秒（25 小时）而不是正好 86400 秒？

### PRJ-C11-22. 【Color 11 · 最新落地】内容安全与上传风控（content-moderation.service.ts）做了哪 4 道防线？为什么说云端拒审绝不能降级绕过？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `内容安全` `防路径穿越` `魔数校验`
- **核心要点**：
  - 防线 1（文本风控 assertTextSafe）：先清洗空格和干扰符（- _ . * · / |）再匹配涉黄赌毒暴恐正则，同时精心避免误杀“露肩、短裙、裸色、暗黑风、性感优雅”等正常穿搭词
  - 防线 2（防路径穿越 assertSafeStoragePath）：严禁 ".."、"\\" 和 "/" 开头，且强制校验白名单目录前缀（original/、matte/、avatar/、tryon/）
  - 防线 3（文件头魔数校验 assertImageMagicBytes）：直接读二进制头部字节（JPEG 0xFFD8FF、PNG 0x89504E47、WebP RIFF+WEBP、GIF），绝不轻信文件名后缀或 Content-Type
  - 防线 4（严禁安全降级 isCloudContentRejected）：网络超时可以降级本地兜底，但如果云端模型返回 ContentPolicyViolation / DataInspectionFailed 内容违规拒审，必须直接拦截报错，绝不能触发降级绕过安全审查！
- **参考答法**：很多开发者做容错降级时会一把 catch 所有错误全走兜底，结果把云端内容安全拦截也给“降级放行”了——这是严重合规漏洞。区分“网络/可用性故障（可降级）”和“内容安全拒审（必须硬拦截）”是真实工程经验。
- **面试官连环追问**：
  - 为什么不能只用 file.mimetype 或文件扩展名 .jpg 判断用户上传的是不是图片？

### PRJ-C11-23. 【Color 11 · 最新落地】你在 Color 11 封装的 RedisService，专门规避了之前在 nest-admin 里踩过的哪些经典坑？

- **来源**：项目 · Color 11 ｜ **难度**：中 ｜ **标签**：`Color 11` `RedisService` `工程封装`
- **核心要点**：
  - 坑 1 规避：getJson 未命中严格返回 null（绝不兜底成 []），调用方可准确区分“缓存未命中”和“业务空数组”，彻底消灭 ?? 永不回源 DB 的 Bug
  - 坑 2 规避：setJson 方法签名强制要求传 ttlSeconds（EX），从类型层面杜绝写出永不过期的脏缓存
  - 坑 3 规避：构造函数显式挂载 client.on("error") 监听并打日志，防止 Redis 闪断时 ioredis 抛出 unhandled error 事件导致 Node 进程直接崩溃
  - 坑 4 规避：实现 NestJS OnModuleDestroy 接口，在应用停机时调用 client.quit() 优雅关闭连接
- **参考答法**：这就是把学习成果沉淀到真实项目的最好例子：我在 nest-admin 排查出权限缓存无 TTL 和返回 [] 陷阱后，在 Color 11 写 RedisService 时直接把这些防御规则写进了基础封装里。
- **面试官连环追问**：
  - 如果 Redis 里某条缓存的 JSON 字符串意外损坏导致 JSON.parse 抛错，你的 getJson 怎么处理的？（catch 打 warn 日志并按未命中 null 处理回源 DB）

### PRJ-ACT-01. 【活动实践平台】系统公告模块的草稿/已发布/已取消状态流转规则是什么？如何防止两个管理员并发点击“发布”造成重复操作？

- **来源**：项目 · 活动实践平台 ｜ **难度**：中 ｜ **标签**：`活动实践平台` `公告模块` `状态机`
- **核心要点**：
  - 状态流转：草稿(0) / 已取消(2) → 发布 → 已发布(1)；已发布(1) → 取消发布 → 已取消(2)
  - 业务约束：已发布公告禁止直接编辑或删除（需先取消发布）；仅已发布公告可置顶/取消置顶；发布时写入 publish_time
  - 防并发重复发布：不使用“先查 status 再 save”，而是用条件更新 UPDATE notice SET status=1, publish_time=NOW() WHERE id=? AND status IN (0, 2)，判断 affectedRows === 1，为 0 则提示“公告已发布或状态已变更”
- **参考答法**：状态机校验必须放在后端 Service 层并配合数据库条件更新（乐观锁思想），不能只靠前端禁用按钮——因为多窗口或双管理员并发操作随时可能绕过前端校验。
- **面试官连环追问**：
  - 如果后续给“发布公告”加上 SSE 通知在线用户，应该放在数据库更新之前还是之后？为什么？

### PRJ-ACT-02. 【活动实践平台】公告列表支持标题关键字、类型、状态、发布时间范围组合筛选，且要求“置顶优先 + 按发布时间倒序”，SQL 和索引怎么设计？

- **来源**：项目 · 活动实践平台 ｜ **难度**：中 ｜ **标签**：`活动实践平台` `QueryBuilder` `排序`
- **核心要点**：
  - 动态 QueryBuilder：参数存在时再 andWhere 拼条件，一律用命名参数绑定（:title）防 SQL 注入
  - 排序：ORDER BY is_top DESC, publish_time DESC, updated_at DESC
  - 索引设计：针对高频筛选 + 排序建立联合索引（如 (status, is_top, publish_time)），并用 EXPLAIN 验证减少 filesort
- **参考答法**：后台多条件筛选的核心是避免全表扫和 SQL 注入。注意标题关键字如果是前后模糊 LIKE "%xxx%" 无法走普通 B+ 树索引，需结合状态/时间范围先过滤缩小扫描集，数据量大时再考虑全文索引或 ES。
- **面试官连环追问**：
  - 为什么公告类型在 V1 先用枚举字典码（notice/activity/reward/other）而不是单独建类型管理表？

### PRJ-ACT-03. 【活动实践平台】报名名单模块中，如何防止同一个学生重复报名同一场活动？批量移除报名记录怎么保证一致性？

- **来源**：项目 · 活动实践平台 ｜ **难度**：中 ｜ **标签**：`活动实践平台` `报名名单` `事务`
- **核心要点**：
  - 防重复报名：数据库建联合唯一索引 UNIQUE(activity_id, student_id)（或教育 ID）+ 应用层前置查重给友好报错
  - 批量移除：在 entityManager.transaction(manager => ...) 内校验活动状态并批量删除，同时更新活动已报名人数计数，保证主表计数与明细表严格一致
- **参考答法**：涉及主从表一致（报名明细 + 报名人数）的操作必须放进同一个事务，并全程用事务 manager，绝不能拆成两个独立请求。
- **面试官连环追问**：
  - 如果后续支持 Excel 批量导入 5000 名学生，为什么不能在 HTTP 请求里同步导入？怎么改造成 Bull 队列？

### PRJ-ACT-04. 【活动实践平台】你如何为系统公告模块设计 RBAC 权限码？为什么不把“发布”和“编辑”合并成一个权限？

- **来源**：项目 · 活动实践平台 ｜ **难度**：低 ｜ **标签**：`活动实践平台` `RBAC` `权限码`
- **核心要点**：
  - 权限码按 资源:动作 规范划分：system:notice:list / read / create / update / delete / publish / top
  - 职责分离：普通运营人员可以起草和编辑草稿，但对外“发布”和“置顶”属于高影响操作，需由审核/管理员角色持有
  - 前端按权限码控制按钮显隐，后端用 @Perm() 守卫兜底拦截未授权直调返回 403
- **参考答法**：前端隐藏按钮只是用户体验，后端接口级 @Perm 校验才是真正的安全边界。
- **面试官连环追问**：
  - 普通用户未登录或只有查看权限时，直接调 PATCH /notice/:id/publish 会分别返回什么状态码？

### PRJ-ACT-05. 【活动实践平台】在没有现成后端、只有存量 Vue3 管理后台页面的情况下，你是如何反推后端接口契约并落地的？

- **来源**：项目 · 活动实践平台 ｜ **难度**：中 ｜ **标签**：`活动实践平台` `契约反推` `前后端协作`
- **核心要点**：
  - 逐页梳理按钮操作、筛选表单、表格列和弹窗字段 → 抽象出实体表结构、状态枚举和校验规则
  - 统一抽象分页/筛选/错误码规范，用 DTO + Swagger 先固化接口文档，先用 Swagger 自测闭环再联调前端
  - 对旧前端不规范的协议差异，先保证新后端自身语义清晰，必要时在适配层做兼容转换而不污染核心领域模型
- **参考答法**：前端出身做后端的一大优势就是极度熟悉页面交互与状态边界，反推契约时能提前把空态、禁用态、并发重复点击、字段长度限制全考虑进去。
- **面试官连环追问**：
  - 如果旧前端传过来的状态字段是字符串而你数据库设计成数字枚举，怎么优雅兼容？

### PRJ-ACT-06. 【活动实践平台】如果公告模块后续访问量暴增，如何平滑演进加入 Redis 缓存、幂等、Bull 批量导入和 SSE 发布通知？

- **来源**：项目 · 活动实践平台 ｜ **难度**：中 ｜ **标签**：`活动实践平台` `演进架构` `Redis/Bull/SSE`
- **核心要点**：
  - 热点公告详情与门户置顶列表加 Redis 缓存（带随机 TTL），发布/编辑/下架时主动 DEL 失效
  - 创建接口加 @Idempotence() 防双击建两条相同草稿
  - 批量导入走 Bull 队列（pending→running→success/partial_failed/failed），记录失败行原因并支持查进度
  - 发布成功后异步触发 SseService 向在线用户推送 notice:published 事件
- **参考答法**：V1 先把表结构、状态机、QueryBuilder 和 RBAC 做扎实，V2 再按痛点逐层叠加缓存、幂等、队列和推送，避免过度设计也保证每一步都真实可演示。
- **面试官连环追问**：
  - 如果某条热门置顶公告刚发布完瞬间迎来 10 万点击，怎么防止缓存击穿打垮 MySQL？

### PRJ-ACT-07. 【活动实践平台】面试官如果追问你简历里“做了什么、没做什么、如果重做会怎么改进”，怎么回答最加分？

- **来源**：项目 · 活动实践平台 ｜ **难度**：低 ｜ **标签**：`活动实践平台` `简历诚信` `面试表达`
- **核心要点**：
  - 坚守诚信边界：只写自己真正跑通并能讲清源码细节的能力，绝不把没写过的中间件写进简历
  - 讲清“取舍理由”：比如为什么 V1 先不做行级数据权限和附件真实上传，而是先把状态机、条件更新、RBAC 闭环打牢
  - 主动说清演进路线：说明遇到并发/大流量时下一步如何引入缓存、队列与异步通知，体现架构视野
- **参考答法**：面试官不怕你项目阶段有限，最怕简历吹得天花乱坠一问底层全露馅。把已经落地的部分讲深讲透，并清楚边界和演进方案，反而最有高级工程师的稳重感。
- **面试官连环追问**：
  - 你在做权限和状态流转时，遇到过最棘手的一个 Bug 是什么？怎么排查定位的？

---

## 七、Color 11 技术栈专项（Flutter / Prisma / PostgreSQL）

### STK-01. 【Flutter】Flutter 为什么跨端性能接近原生？它和 React Native / uni-app 有什么本质区别？Color 11 为什么从 uni-app 切到了 Flutter？

- **来源**：专项 · Flutter ｜ **难度**：中 ｜ **标签**：`Flutter` `跨端原理` `Impeller/Skia`
- **核心要点**：
  - 渲染原理区别：React Native / uni-app 通过 JS Bridge / WebView 调用平台原生控件或 DOM 渲染，存在跨线程通信开销和双端样式差异；**Flutter 自带 Skia / Impeller 图形引擎**，直接把所有 UI 像素画在画布上，不依赖系统原生控件，iOS/Android 视觉 100% 一致且稳定 60/120fps
  - 编译模式：开发期用 **JIT（即时编译）** 支持亚秒级 Hot Reload 热重载；发布期用 **AOT（提前编译）** 直接编成 ARM 机器码，冷启动快、无 JS 解析开销
  - Color 11 选型原因：后续二期需要拍照实时姿势骨架叠加、拖拽试穿预览、高性能动画与原生相册/定位能力，Flutter 原生体验和图形绘制能力远强于小程序/uni-app
- **参考答法**：一句话讲透：RN/uni-app 是“翻译官模式”（JS 指挥原生控件/WebView），Flutter 是“游戏引擎模式”（Dart AOT 机器码 + 自绘引擎直接画像素）。所以它既能保双端像素级一致，又能支撑 Color 11 的复杂穿搭交互与视觉能力。
- **面试官连环追问**：
  - Flutter 的 Hot Reload（热重载）和 Hot Restart（热重启）有什么区别？（前者保留应用 State 仅替换代码，后者重置整个应用状态）

### STK-02. 【Flutter】Flutter 的 Widget、Element、RenderObject 三棵树是什么关系？StatelessWidget 和 StatefulWidget 的区别与核心生命周期？

- **来源**：专项 · Flutter ｜ **难度**：中 ｜ **标签**：`Flutter` `三棵树` `Widget生命周期`
- **核心要点**：
  - 三棵树分工（类比前端 VDOM）：① **Widget**（不可变配置蓝图，极轻量，每次 setState 都会重建）；② **Element**（中间管家，对应挂载实例，负责 Diff 复用，持有 State）；③ **RenderObject**（真正负责 Layout 布局计算和 Paint 绘制的重对象，尽量复用不重建）
  - 更新机制：setState 后重建 Widget 树，Element 对比 runtimeType 和 key（canUpdate），相同就复用 Element 和 RenderObject 只更新属性
  - StatefulWidget 生命周期：createState → initState（只跑一次，初始化订阅/请求）→ didChangeDependencies → build（高频执行，必须纯函数）→ didUpdateWidget → dispose（释放 TextEditingController / 定时器 / 监听，防内存泄漏）
- **参考答法**：如果你熟悉 React，理解 Flutter 三棵树秒懂：Widget 就像 React Element（轻量不可变描述），Element 就像 Fiber 节点（负责复用与挂 State），RenderObject 就像真实 DOM/布局树。所以 build() 频繁执行并不可怕，真正贵的是 RenderObject 重建，多用 const 构造函数就能直接跳过 Diff。
- **面试官连环追问**：
  - Flutter 里为什么推荐给不变的组件加 const 关键字？Key（ValueKey / GlobalKey）起什么作用？

### STK-03. 【Flutter】Color 11 用了 flutter_riverpod 做状态管理，它和 Provider / Bloc 相比有什么优势？ref.watch、ref.read、ref.listen 有什么区别？

- **来源**：专项 · Flutter ｜ **难度**：中 ｜ **标签**：`Flutter` `Riverpod` `状态管理`
- **核心要点**：
  - Riverpod 优势：编译期安全（不依赖 BuildContext 找祖先，彻底消灭 ProviderNotFoundException）、支持按字段 select 精准局部重建、自动管理异步加载/报错状态（AsyncValue）、极易在 widget_test 中用 ProviderScope(overrides: [...]) Mock 注入
  - 三大 API 铁律：① **ref.watch**：在 build() 中监听状态变化并触发重建（类似 React useSelector）；② **ref.read**：在按钮 onTap 等事件回调中一次性读取/调方法（绝不在 build 里用）；③ **ref.listen**：监听状态变化执行一次性副作用（如弹 SnackBar、跳转页面）
- **参考答法**：可以把 Riverpod 类比成前端的 Zustand + TanStack Query 合体。在 Color 11 首页我们按业务拆了 wardrobe / weather / home_recommend / body_profile / color_summary 五个独立 Provider，互不阻塞且测试时能用 ProviderScope overrides 一行替换成假数据。
- **面试官连环追问**：
  - 为什么绝对不能在 build() 方法里直接调用 ref.read() 来渲染 UI，也不能在 onPressed 回调里用 ref.watch()？

### STK-04. 【Flutter】Color 11 使用 go_router 管理路由，context.go() 和 context.push() 有什么区别？怎么做登录鉴权重定向和底部 Tab 保活？

- **来源**：专项 · Flutter ｜ **难度**：低 ｜ **标签**：`Flutter` `go_router` `路由管理`
- **核心要点**：
  - go vs push：context.go("/home") 会**替换整条路由栈**到目标路径（适合切换底部 Tab 或登录后跳转首页防返回登录页）；context.push("/wardrobe/capture") 在当前栈顶**压入新页面**（保留返回箭头回到原页）
  - 登录守卫：在 GoRouter 的 redirect 回调中检查登录态，未登录访问受保护路由自动重定向到 /login
  - 底部 5 Tab 保活：用 StatefulShellRoute.indexedStack 包裹 5 个底部导航页，切换 Tab 时保持各自滚动位置和页面状态不销毁
- **参考答法**：go_router 就像前端的 Vue Router / React Router，声明式配置 URL 路径和参数（如 /scene?scene=date），天然支持 Web URL 和 App Deep Link，比 Flutter 原始 Navigator.push 好维护得多。
- **面试官连环追问**：
  - 如果用户在“衣柜页”点“拍照录入”，录入成功后返回，应该用 pop 还是 go？怎么通知衣柜列表刷新？

### STK-05. 【Flutter】Color 11 的网络层（Dio）设计了哪些拦截器？Token 为什么存 flutter_secure_storage 而不是 shared_preferences？

- **来源**：专项 · Flutter ｜ **难度**：中 ｜ **标签**：`Flutter` `Dio` `拦截器` `安全存储`
- **核心要点**：
  - Color 11 的 3 层 Dio 拦截器链：① auth_interceptor（自动注入 Authorization: Bearer Token，401 处理）；② envelope_interceptor（统一解包后端 { code, message, data } 信封并转换业务异常 ApiException）；③ retry_interceptor（弱网/瞬时错误自动有限重试）
  - 存储安全区别：shared_preferences 底层存明文 plist/XML，适合存主题、引导标志等非敏感配置；**flutter_secure_storage** 底层调用 iOS Keychain 和 Android Keystore 硬件级加密存储，专门用来存 JWT Token 等敏感凭证
- **参考答法**：Dio 拦截器思路和前端 Axios 完全一致，把鉴权、解包、错误处理、重试全部收口在网络层，业务 Provider 只拿干净的强类型 DTO；凭证存储严格区分加密 Keychain（Token）和普通偏好（非敏感设置）。
- **面试官连环追问**：
  - Color 11 里用 swagger_parser + freezed 自动生成 Dart API 客户端和模型，带来了什么好处？

### STK-06. 【Flutter】Dart 的事件循环和 JS 类似吗？遇到耗时计算（如大图压缩/解析大 JSON）导致 UI 掉帧怎么解决？（Isolate）

- **来源**：专项 · Flutter ｜ **难度**：中 ｜ **标签**：`Flutter` `Dart异步` `Isolate` `freezed`
- **核心要点**：
  - 单线程事件循环：Dart 主线程（UI Isolate）同样有 Microtask Queue（优先清空）和 Event Queue，async/await + Future 对应 JS Promise，Stream 对应异步数据流/SSE
  - Isolate 并发：Dart 没有共享内存多线程（省去锁竞争），并发靠 **Isolate**（独立内存堆，通过 SendPort/ReceivePort 消息通信，类似浏览器 Web Worker）
  - 实战用法：重 CPU 任务（压缩高分辨率照片、解析超大 JSON）用 Isolate.run(() => ...) 或 compute() 丢到后台 Isolate，避免阻塞主 UI 线程造成 16ms 掉帧
  - freezed 作用：代码生成不可变数据类（自动生成 copyWith、== 值比较、fromJson/toJson 和联合类型），配合 Riverpod 判断状态变化极其可靠
- **参考答法**：前端转看 Dart 会极度亲切：Future ≈ Promise，Isolate ≈ Web Worker，freezed ≈ TypeScript 不可变类型 + Immer/Zod。只要记住“网络 I/O 用 async/await，重 CPU 计算丢 Isolate.run”就不会写卡顿页面。
- **面试官连环追问**：
  - 为什么 Dart 里两个内容一样的普通对象 a == b 默认是 false，用了 freezed 之后就变成了 true？

### STK-07. 【Prisma】Prisma 的核心工作流是什么？prisma migrate dev、migrate deploy、db push 和 prisma generate 分别干什么？

- **来源**：专项 · Prisma ｜ **难度**：低 ｜ **标签**：`Prisma` `工作流` `Migration`
- **核心要点**：
  - 核心工作流：修改 schema.prisma（单一数据模型定义）→ 生成并应用 SQL 迁移 → prisma generate 重新生成带完整 TS 类型的 PrismaClient
  - 4 个高频命令区分：① **migrate dev**（开发环境：对比差异生成带时间戳的 SQL 迁移文件 + 执行 + 自动 generate）；② **migrate deploy**（生产/CI 环境：只按序执行已有迁移文件，绝不自动生成或删库）；③ **db push**（原型速试：直接同步表结构但不生成迁移历史，生产禁用）；④ **generate**（仅按 schema 重新生成 node_modules/.prisma/client 类型代码，不碰数据库）
- **参考答法**：Color 11 仓库里 apps/api/prisma/migrations/ 下那 6 个带时间戳的目录（add_wechat_auth、add_body_profile、add_agent_sessions、add_try_on_tasks、add_membership 等）就是通过 migrate dev 版本化沉淀下来的，上线只跑 migrate deploy 保证生产库绝对受控。
- **面试官连环追问**：
  - 如果不小心手动改了数据库表结构导致和 prisma/migrations 记录不一致（Migration Drift），怎么排查处理？

### STK-08. 【Prisma】Prisma 查询中 include 和 select 有什么区别？在查询用户或关联数据时怎么防止泄露 passwordHash 和 N+1 问题？

- **来源**：专项 · Prisma ｜ **难度**：中 ｜ **标签**：`Prisma` `include/select` `N+1优化`
- **核心要点**：
  - select：白名单精确选列（只查需要的字段，例如 MembershipService.getStatus 只 select { membershipTier: true, membershipExpiresAt: true }，省网络传输且避免查出 passwordHash）
  - include：查主表全量标量字段 + 顺带加载指定关联表（如查 AgentSession 时 include: { messages: true }），注意 select 和 include 不能在同一层混用
  - 防 N+1：绝不在 for 循环里 await prisma.xxx.findUnique；改用单次 include / 嵌套 select / where: { id: { in: ids } } 批量捞回（Prisma 5+ 还支持 relationLoadStrategy: "join" 直接发数据库层 JOIN）
- **参考答法**：记住两条纪律：涉及 User 表或列表大字段（Json/Text）一律显式 select 白名单防泄密和省流量；查关联用 include 或 IN 批量查消灭 N+1。
- **面试官连环追问**：
  - Prisma 默认的 include 底层发的是 SQL JOIN 还是两条 SELECT ... WHERE id IN (...)？各有什么优缺点？

### STK-09. 【Prisma】Color 11 的 schema.prisma 里大量用了 @map、@@map、@@index、@db.Uuid 和 onDelete: Cascade，它们各自起什么作用？

- **来源**：专项 · Prisma ｜ **难度**：低 ｜ **标签**：`Prisma` `Schema建模` `命名映射`
- **核心要点**：
  - @map("user_id") / @@map("clothing_items")：把数据库下划线命名（snake_case）映射成 TS 驼峰命名（camelCase），同时满足数据库规范与 JS/TS 代码规范
  - @@index([userId, status])：显式声明业务联合索引（对应衣柜页按“某用户 + 在柜状态”高频筛选）
  - @db.Uuid：指定底层 PostgreSQL 使用原生 16 字节二进制 uuid 类型，而不是 36 字节的 varchar，体积更小、索引更快
  - onDelete: Cascade：级联删除（如删 User 时自动清理其 WechatAccount / BodyProfile / AgentSession / TryOnTask，避免孤儿脏数据）
- **参考答法**：这些注解让数据库物理设计与 TypeScript 领域模型各守各的规范：库里是 snake_case + 原生 UUID + 精准联合索引，代码里是干净的 camelCase 强类型对象。
- **面试官连环追问**：
  - 在 Color 11 的 BodyShape 枚举里写了 h_type @map("h-type")，为什么要这么映射？（Prisma 标识符不允许连字符 -，而契约枚举规范是 kebab-case）

### STK-10. 【Prisma】Prisma 的事务 $transaction 有哪两种写法？交互式事务（Interactive Transaction）有什么注意事项？

- **来源**：专项 · Prisma ｜ **难度**：中 ｜ **标签**：`Prisma` `事务` `$transaction`
- **核心要点**：
  - 写法 1（批量数组事务）：prisma.$transaction([op1, op2])，适合几条彼此不依赖前一步返回值的独立写操作，最简洁高效
  - 写法 2（交互式回调事务）：prisma.$transaction(async (tx) => { ... })，支持先查再算再写（类似 TypeORM entityManager.transaction），**回调内必须全部用 tx 而不是 this.prisma**（否则同样会逃逸出事务！）
  - 注意点：交互式事务默认超时仅 5 秒（maxWait / timeout 可配），严禁在事务内调用外部 HTTP / LLM / FastAPI 抠图，否则瞬间打爆数据库连接池
- **参考答法**：和 TypeORM 事务心智模型一模一样：回调内用 tx 绑定同一条连接，绝不把慢的外部 AI/网络请求放进事务里。
- **面试官连环追问**：
  - 在 Prisma 里如果要做并发安全的库存/额度条件扣减，怎么写？（tx.userQuota.updateMany({ where: { userId, ... }, data: { ... } }) 判断 count === 1，或 $executeRaw）

### STK-11. 【Prisma】当 Prisma API 表达不了复杂聚合、窗口函数或 pgvector 向量检索时怎么办？$queryRaw 和 $queryRawUnsafe 有什么安全区别？

- **来源**：专项 · Prisma ｜ **难度**：中 ｜ **标签**：`Prisma` `原生SQL` `SQL注入` `pgvector`
- **核心要点**：
  - 使用标签模板语法 prisma.$queryRaw`SELECT ... WHERE user_id = ${uid}::uuid`：Prisma 会自动把插值编译成 PostgreSQL 参数化占位符（$1, $2），**100% 防 SQL 注入**
  - $queryRawUnsafe(sqlString)：直接拼字符串执行，若拼了用户输入极易引发 SQL 注入，除非所有动态列名/表名经过严格白名单校验否则严禁使用
  - 配合 pgvector：在 schema 中用 Unsupported("vector(1536)") 声明列，查询时通过 $queryRaw 执行 ORDER BY embedding <=> ${vec}::vector LIMIT 5
- **参考答法**：Prisma 并不是“写不了复杂 SQL”，90% 常规 CRUD 吃满类型安全红利，10% 窗口函数/向量检索用标签模板 $queryRaw 安全兜底，兼顾开发效率与底层掌控力。
- **面试官连环追问**：
  - 使用 $queryRaw 时如果 WHERE 条件需要动态拼接（如可选筛选），Prisma 提供什么工具避免手拼字符串？（Prisma.sql / Prisma.join / Prisma.empty）

### STK-12. 【PostgreSQL】Color 11 在 PostgreSQL 里大量使用了 Json 字段（如 primaryColor / items / styleTips）和 UUID，PostgreSQL 的 JSON 和 JSONB 有什么区别？

- **来源**：专项 · PostgreSQL ｜ **难度**：中 ｜ **标签**：`PostgreSQL` `JSONB` `GIN索引` `UUID`
- **核心要点**：
  - JSON vs JSONB：JSON 原样存文本（写入快、读时每次重新解析、不支持建索引）；**JSONB 存分解后的二进制结构**（写入略慢、查询极快、支持 @> 包含查询和 **GIN 倒排索引**）——生产几乎一律选 JSONB（Prisma 在 PG 下映射为 jsonb）
  - 半结构化建模权衡：像衣物多色卡（secondaryColors）、搭配打分明细（scores）、姿势引导文案（poseGuide）这类不需要跨表 JOIN 但结构演进快的数据放 JSONB 极省心；高频筛选字段（userId / status / category）仍抽成独立列建 B-Tree 索引
  - UUID 注意：PG 原生 uuid 类型仅占 16 字节，远优于 MySQL 存 36 字节 char(36)
- **参考答法**：PostgreSQL 最大的工程红利就是把关系型强一致和文档型灵活 JSONB 合二为一：核心检索条件抽独立列走 B-Tree，灵活扩展属性放 JSONB（需要按内部键筛选时加 GIN 索引），不用为了半结构化数据再额外运维一套 MongoDB。
- **面试官连环追问**：
  - 在 PostgreSQL 里怎么用 SQL 查询 JSONB 字段里的某个属性？（-> 返回 JSONB，->> 返回纯文本，@> 判断包含）

### STK-13. 【PostgreSQL】相比你之前学过的 MySQL（InnoDB），PostgreSQL 在底层机制上有哪 4 个最核心的差异？

- **来源**：专项 · PostgreSQL ｜ **难度**：中 ｜ **标签**：`PostgreSQL` `MySQL对比` `MVCC` `VACUUM`
- **核心要点**：
  - 1. 默认隔离级别不同：MySQL 默认 **Repeatable Read**（靠 MVCC + Next-Key Lock 防幻读）；PostgreSQL 默认 **Read Committed**（每次语句读最新已提交快照，减少锁冲突）
  - 2. MVCC 与表存储不同：MySQL 是聚簇索引（行数据挂在主键 B+ 树叶子上）+ Undo Log 存旧版本；PG 是堆表（Heap Table，主键也是指向物理 ctid 的普通索引），更新会在堆表里写新行版本并标记旧行死亡（Dead Tuple），因此需要 **VACUUM / Autovacuum** 定期回收死元组防止表膨胀
  - 3. 锁与并发：PG 读不阻塞写、写不阻塞读，且大部分 DDL（如加带默认值的列）支持事务回滚，比 MySQL 友好得多
  - 4. 扩展生态无敌：原生支持部分唯一索引（WHERE deleted_at IS NULL）、RETURNING 子句、数组、JSONB 和 **pgvector**
- **参考答法**：面试官问“你两个项目分别用了 MySQL 和 PostgreSQL，说说它们的底层区别”时，答出“默认隔离级别（RR vs RC）+ MVCC 堆表/VACUUM 机制 + 聚簇索引 vs 堆表 + pgvector/部分索引生态”这四点，直接秒杀绝大多数只会用 ORM 的候选人。
- **面试官连环追问**：
  - PostgreSQL 为什么有时会出现“表里其实只有 10 万行数据，磁盘却占了 5GB”的现象？怎么排查？（高频 UPDATE + 长事务阻断 Autovacuum 导致 Dead Tuple 表膨胀）

### STK-14. 【PostgreSQL】PostgreSQL 的 EXPLAIN ANALYZE 怎么看？结合 Color 11 的 clothing_items 索引，讲讲 Seq Scan、Index Scan 和 Index Only Scan 的区别。

- **来源**：专项 · PostgreSQL ｜ **难度**：中 ｜ **标签**：`PostgreSQL` `EXPLAIN ANALYZE` `索引调优`
- **核心要点**：
  - EXPLAIN vs EXPLAIN ANALYZE：前者只看优化器估算计划，后者会**真正执行 SQL**并给出真实耗时（actual time）与实际扫描行数（rows）——注意对 UPDATE/DELETE 跑 ANALYZE 必须包在 BEGIN; ... ROLLBACK; 里防真改库
  - 4 种常见扫描方式：① **Seq Scan**（全表扫，大表需警惕）；② **Index Scan**（走索引再回堆表取数据）；③ **Index Only Scan**（覆盖索引，只读索引+Visibility Map 免回堆表，最快）；④ **Bitmap Index/Heap Scan**（结果行较多时先汇总物理页位图再顺序读盘，减少随机 I/O）
  - Color 11 实例：clothing_items 建了 @@index([userId, status]) 和 @@index([userId, category])，按 userId + status 查在柜衣柜走 Index Scan，若只 count(*) 或查索引列则走 Index Only Scan
- **参考答法**：排查 PG 慢查询的黄金命令是 EXPLAIN (ANALYZE, BUFFERS)，重点看实际耗时最长的节点、有没有意外的 Seq Scan、以及估算行数和实际行数是否严重偏差（偏差大说明需要 ANALYZE 更新统计信息）。
- **面试官连环追问**：
  - 为什么小表（比如只有 50 行）即使建了索引，PostgreSQL 优化器也经常故意选 Seq Scan？

### STK-15. 【PostgreSQL + AI】Color 11 的 schema.prisma 注释里预留了二期用 pgvector 做向量检索，具体怎么在 PostgreSQL 里落地“语义搜衣柜 + 穿搭知识库 RAG”？

- **来源**：专项 · PostgreSQL ｜ **难度**：中 ｜ **标签**：`PostgreSQL` `pgvector` `RAG` `Color 11`
- **核心要点**：
  - 1. 启用扩展：执行 CREATE EXTENSION IF NOT EXISTS vector; 零额外基础设施即可在同一库支持向量运算
  - 2. 建列与索引：给 clothing_items 或 knowledge_chunks 加 embedding vector(1536) 列，建 **HNSW 余弦距离索引**（vector_cosine_ops）
  - 3. 业务+向量混合检索：一条 SQL 同时完成 WHERE user_id = $1 AND status = "active" 的硬权限过滤 + ORDER BY embedding <=> $2::vector LIMIT 8 的语义召回，解决传统外部向量库难以和业务表做强一致事务同步的痛点
  - 4. 异步更新：衣物入库或改标签后，通过 Bull 队列异步重算文本描述 Embedding 写回 PG，不阻塞前端保存
- **参考答法**：把关系业务和向量检索收在同一个 PostgreSQL 里，对中小团队和 Color 11 这类多租户/个人隐私应用来说是性价比最高的 AI 架构：权限隔离天然在 SQL 层完成，部署维护成本直接减半。
- **面试官连环追问**：
  - 当 pgvector 表里数据量涨到几百万行且带 WHERE user_id = ? 过滤时，可能会遇到什么召回率下降问题？怎么调优？

### STK-16. 【FastAPI】FastAPI 是什么？为什么 AI/视觉微服务都爱用它？路由函数写 def 和 async def 有什么关键区别？

- **来源**：专项 · Python / FastAPI ｜ **难度**：中 ｜ **标签**：`FastAPI` `Python` `ASGI` `Pydantic`
- **核心要点**：
  - FastAPI 定位：Python 生态最主流的现代高性能 Web 框架（类比 Node 里的 NestJS/Fastify），基于 Starlette（ASGI 异步协议）+ **Pydantic**（用 Python 类型注解自动做入参校验 + 自动生成 Swagger/OpenAPI 文档），配合 uvicorn 服务器运行
  - 为什么选它：Python 是 AI/CV/数据科学原生生态（rembg/OpenCV/PyTorch），FastAPI 几行代码就能把本地模型包装成标准 REST API 给 NestJS 调
  - 高频面试坑（def vs async def）：I/O 密集型接口（查库、调外部 HTTP）用 async def 跑在事件循环；**CPU 密集型接口（如 Color 11 services/vision/main.py 的 /analyze 图像处理）必须用普通同步 def**！FastAPI 会自动把普通 def 扔进外部线程池执行，不会卡死整个异步事件循环；如果错误写成 async def 却在里面跑同步 OpenCV 计算，会把整个服务阻塞住
- **参考答法**：一句话记清：FastAPI = Python 版的“高性能 + 自动校验 + 自动 Swagger”接口框架。特别加分的细节是：我们 Color 11 的视觉服务 /analyze 接口特意用了同步 def 而不是 async def，让 FastAPI 自动调度到线程池跑 CPU 抠图计算，不阻塞 /health 等其他并发请求。
- **面试官连环追问**：
  - ASGI（uvicorn）和传统 Python WSGI（Flask/Gunicorn）有什么区别？

### STK-17. 【本地视觉服务】Color 11 的 services/vision 是怎么做到“零大模型费用”完成衣物抠图和主色/辅色识别的？

- **来源**：专项 · Python / CV ｜ **难度**：中 ｜ **标签**：`FastAPI` `rembg` `OpenCV` `K-Means`
- **核心要点**：
  - 1. 智能抠图（rembg + ONNX）：用开源显著性目标分割模型（U2Net ONNX CPU 推理）去除杂乱背景，得到透明前景掩码
  - 2. 白底合成与规范化（OpenCV + Pillow）：对前景做边缘平滑、裁剪居中并合成纯白底平铺图（matteBase64），提升衣柜展示统一感
  - 3. 主色/辅色提取（scikit-learn K-Means）：只对前景衣物像素（排除背景白像素）做 K-Means 颜色聚类，按像素占比取 Top 主色和辅色，再转换出 HEX 与 HSV（h/s/v）给后端规则引擎配色用
- **参考答法**：相比每次传图都调云端视觉大模型（慢且按次收费），本地 ONNX + OpenCV + K-Means 流水线零 Token 成本、响应稳定且隐私不出本机；云端模型只作为需要更深层风格理解或高精度平铺补全时的可切换选项。
- **面试官连环追问**：
  - 做 K-Means 聚类提取衣物主色时，为什么必须先抠图去掉背景再聚类？（否则会把背景地板/床单颜色当成衣服主色）

### STK-18. 【Supabase & 公钥验签】Supabase 是什么？项目里用到的 JWKS（jwks-rsa）非对称公钥验签原理是什么？和传统 JWT_SECRET 有什么区别？

- **来源**：专项 · Supabase / JWKS ｜ **难度**：中 ｜ **标签**：`Supabase` `JWKS` `公钥验签` `JWT`
- **核心要点**：
  - Supabase 是什么：开源版 Firebase（BaaS 后端即服务），底层核心是 **PostgreSQL**，自带 Auth（认证中心）、Storage（对象存储）、Realtime（实时订阅）和 Kong API 网关，让独立/小团队快速起项目且不锁死在私有库（随时可直连 PG 迁移）
  - 传统对称验签（HS256 + JWT_SECRET）：签发方和验证方共用同一把密钥，一旦业务微服务多了密钥满天飞，泄露风险大且难轮换
  - JWKS 非对称公钥验签（RS256/ES256 + jwks-rsa）：认证中心用**私钥**签发 JWT（Header 带 kid 密钥编号），并公开一个只读 JSON 地址（/.well-known/jwks.json）放**公钥列表**；NestJS 后端通过 jwks-rsa 自动按 kid 拉取并缓存对应公钥来验签——即使公钥公开也绝对伪造不了 Token，且认证中心随时可无感轮换密钥
- **参考答法**：用大白话理解 JWKS：认证中心（如 Supabase Auth）像印钞厂，握着绝对保密的私钥盖防伪章；你的 NestJS 后端通过 jwks-rsa 去官网拉一张公开的“验钞样本（公钥）”缓存在本地，只负责验真伪、绝不需要知道私钥，既安全又支持无缝换密钥。
- **面试官连环追问**：
  - jwks-rsa 每次请求都会发 HTTP 去拉公钥吗？（不会，内置本地缓存 + 限流，只有遇到新 kid 密钥轮换时才回源拉取）

### STK-19. 【微信 OAuth 登录】微信授权登录的完整前后端时序是什么？openid 和 unionid 有什么核心区别？

- **来源**：专项 · 微信 OAuth ｜ **难度**：中 ｜ **标签**：`微信登录` `OAuth2` `openid` `unionid`
- **核心要点**：
  - 完整时序：① 客户端（App/小程序）唤起微信授权拿到一次性临时票据 **code**（5 分钟有效且仅用一次）；② 客户端把 code 发给 NestJS 后端 /v1/auth/wechat/login；③ **后端**携带 AppID + AppSecret + code 请求微信服务器换取 openid / unionid（AppSecret 绝不放前端！）；④ 后端查 wechat_accounts 表（无则自动创建 User + 绑定记录），签发系统自己的 JWT 返回给客户端
  - openid vs unionid：① **openid** 是用户在**单个应用**（如某一个小程序或某一个 App）下的唯一标识，同一个人在你家 App 和小程序里的 openid 是**不一样**的；② **unionid** 是同一微信开放平台账号下**跨所有应用（App + 小程序 + 公众号）**的全局唯一标识
  - Color 11 表设计：wechat_accounts 同时存 openid（unique）和 unionid（nullable unique），为未来“Flutter App + 微信小程序引流”账号打通提前铺路
- **参考答法**：核心守住两条红线：一是 AppSecret 只能在后端用 code 换身份，前端绝不能直接调微信换票接口；二是只要未来可能同时有 App 和小程序，建表和查用户就必须预留 unionid 字段，否则同一用户跨端登录会变成两个独立衣柜账号。
- **面试官连环追问**：
  - 微信登录时如果只信任前端直接传过来的 openid 而不走后端 code 换取，会导致什么严重安全漏洞？（攻击者伪造任意 openid 直接登录别人账号）

### STK-20. 【AI 架构】Color 11 同时对接了本地视觉 FastAPI、Gemini、OpenAI 兼容接口（豆包等）和阿里云百炼 DashScope，后端如何优雅设计多模型可插拔架构？

- **来源**：专项 · 多模型路由 ｜ **难度**：中 ｜ **标签**：`多模型路由` `策略模式` `OpenAI兼容` `DashScope`
- **核心要点**：
  - 统一领域出参：不管底层调哪家模型，业务层只认统一接口返回结构（cutout bytes + ClothingAttributesResult），把各厂商迥异的 JSON 格式差异隔离在各自的 Adapter Service 里
  - 配置驱动路由（策略模式）：通过环境变量 AI_PROVIDER 动态选择 Provider（local / gemini / compat），业务 Service 零改动即可切供应商或做灰度降级
  - 统一横切能力：超时控制、内容安全拒审识别（isCloudContentRejected 严禁降级绕过）、白名单枚举清洗（过滤模型偶发胡编的非法 category/season）和限流配额（@AiQuota）全部收敛在公共层
- **参考答法**：大模型厂商迭代极快、价格和限流随时变，绝不能把某一家 SDK 写死在业务逻辑里。用“统一契约 + 适配器封装 + 环境变量路由 + 输出枚举清洗兜底”，就能做到 1 分钟切换模型供应商且业务稳如老狗。
- **面试官连环追问**：
  - 如果大模型返回的 category 不在 ClothingCategory 枚举里（模型幻觉），你的适配层怎么防入库报错？（用 Set 白名单校验并安全回退默认值）

---

## 八、真题收录（面试截图 / 实战真题）

### REAL-01. 7 & 2 的结果是多少？（按位与）

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`JS基础` `位运算`
- **核心要点**：
  - 先把十进制转为二进制：7 = 0111，2 = 0010
  - 按位与（&）规则：对应位都为 1 结果才为 1，否则为 0
  - 0111 & 0010 = 0010，转回十进制结果为 2
- **参考答法**：结果是 2。按位与（&）是逐位比较两个数的二进制补码，两位同为 1 才得 1。7 的二进制是 111，2 的二进制是 010，按位与得到 010，即十进制的 2。
- **代码示例**：
```
// 7 = 0111 (二进制)
// 2 = 0010 (二进制)
// &
//     0010 => 2
console.log(7 & 2); // 2
```
- **面试官连环追问**：
  - 按位与（&）和逻辑与（&&）有什么区别？
  - 如何用按位与快速判断一个整数是奇数还是偶数？（(n & 1) === 1）

### REAL-02. 写一个正则表达式，匹配 *.lxzy888.com/

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`JS基础` `正则表达式`
- **核心要点**：
  - 点号 . 在正则里匹配任意字符，匹配字面量点号必须转义为 \.
  - 子域名 * 部分允许字母、数字、连字符（多级子域允许带点），通常写 [a-zA-Z0-9-]+ 或 ([a-zA-Z0-9-]+\.)+
  - 可选协议头 (https?:\/\/)?，末尾匹配斜杠 \/，并加首尾锚点 ^ 和 $ 防止误匹配
- **参考答法**：如果匹配任意一级或多级子域名（可选 http/https 协议），可写 /^(https?:\/\/)?([a-zA-Z0-9-]+\.)+lxzy888\.com\//i；如果仅匹配单级子域名且精确到斜杠结尾，可写 /^(https?:\/\/)?[a-zA-Z0-9-]+\.lxzy888\.com\/$/i。关键点是域名中的点号必须写成 \. 转义，不能直接写 .。
- **代码示例**：
```
// 1) 匹配完整 URL（支持多级子域与可选路径）
const regUrl = /^https?:\/\/([a-zA-Z0-9-]+\.)+lxzy888\.com\//i;

// 2) 仅匹配主机名+斜杠（如 www.lxzy888.com/）
const regHost = /^([a-zA-Z0-9-]+\.)+lxzy888\.com\/$/i;

console.log(regHost.test('www.lxzy888.com/'));     // true
console.log(regHost.test('a.b.lxzy888.com/'));     // true
console.log(regHost.test('wwwxlxzy888.com/'));     // false
```
- **面试官连环追问**：
  - 如果不转义点号，直接写 .lxzy888.com/ 会有什么安全隐患？（会匹配到 evilxlxzy888acom/）

### REAL-03. 手写一个排序算法（冒泡排序）

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`算法` `冒泡排序` `手写代码`
- **核心要点**：
  - 两层循环：每轮把未排序区间中最大的元素“冒泡”交换到末尾
  - 时间复杂度：平均/最坏 O(n²)，最好 O(n)（加 swapped 提前退出优化）；空间复杂度 O(1)；属于稳定排序
- **参考答法**：冒泡排序通过相邻元素两两比较、逆序则交换，每趟确定一个最大值放到数组末尾。面试写时最好加上 swapped 标志位优化：如果某一趟没有任何交换，说明数组已经有序，直接 break，把最好时间复杂度降到 O(n)。
- **代码示例**：
```
function bubbleSort(arr) {
  const res = [...arr];
  const n = res.length;
  for (let i = 0; i < n - 1; i++) {
    let swapped = false;
    for (let j = 0; j < n - 1 - i; j++) {
      if (res[j] > res[j + 1]) {
        [res[j], res[j + 1]] = [res[j + 1], res[j]];
        swapped = true;
      }
    }
    if (!swapped) break; // 本轮无交换说明已有序
  }
  return res;
}
```
- **面试官连环追问**：
  - 冒泡排序是稳定排序还是不稳定排序？为什么？（稳定，相等元素不交换）
  - 为什么工程上 V8 的 Array.prototype.sort 不用冒泡，而是 TimSort？

### REAL-04. 实现斐波那契数列

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`算法` `斐波那契` `动态规划`
- **核心要点**：
  - 定义：F(0)=0, F(1)=1, F(n)=F(n-1)+F(n-2) (n ≥ 2)
  - 朴素递归时间复杂度 O(2^n)，存在大量重复计算，n=45 就会卡死
  - 最优迭代（滚动变量 DP）：时间 O(n)，空间 O(1)；或记忆化递归时间 O(n)、空间 O(n)
- **参考答法**：面试千万别只写朴素递归，要主动指出朴素递归是 O(2^n) 指数级复杂度，直接给出 O(n) 时间、O(1) 空间的迭代双变量写法（或者记忆化缓存）。如果需要返回前 n 项数组，也可以顺手说明。
- **代码示例**：
```
// 迭代法（推荐：时间 O(n)，空间 O(1)）
function fib(n) {
  if (n <= 1) return n;
  let prev = 0, curr = 1;
  for (let i = 2; i <= n; i++) {
    [prev, curr] = [curr, prev + curr];
  }
  return curr;
}

// 生成前 n 项数列
function fibList(n) {
  const res = [];
  let a = 0, b = 1;
  for (let i = 0; i < n; i++) {
    res.push(a);
    [a, b] = [b, a + b];
  }
  return res;
}
```
- **面试官连环追问**：
  - 当 n 很大（如 n = 100）超出 JS Number.MAX_SAFE_INTEGER 时怎么避免精度丢失？（用 BigInt）

### REAL-05. 前端常见的安全攻击有哪些？分别怎么预防？

- **来源**：真题收录 ｜ **难度**：中 ｜ **标签**：`前端安全` `XSS` `CSRF` `点击劫持`
- **核心要点**：
  - XSS（跨站脚本）：注入恶意 JS 窃取凭证/操作页面 → 输入输出转义、禁用不安全 innerHTML/v-html（用 DOMPurify 清洗）、配置 CSP、敏感 Cookie 设 HttpOnly
  - CSRF（跨站请求伪造）：诱导已登录用户在第三方站点向目标站发请求 → Cookie 设 SameSite=Lax/Strict、校验 Origin/Referer、改用 Authorization Header / CSRF Token
  - 点击劫持（Clickjacking）：用透明 iframe 覆盖诱导点击 → 配置响应头 X-Frame-Options: DENY 或 CSP frame-ancestors
  - 中间人攻击（MITM）与供应链投毒 → 全站 HTTPS + HSTS、锁死 lockfile 与依赖安全审计
- **参考答法**：答前端安全按“XSS + CSRF + 点击劫持 + 传输/依赖安全”四个维度答最完整。重点强调 XSS 靠转义+CSP+HttpOnly，CSRF 靠 SameSite+Authorization 头/Token，点击劫持靠 X-Frame-Options / frame-ancestors。
- **面试官连环追问**：
  - 存储型 XSS、反射型 XSS、DOM 型 XSS 三者有什么区别？

### REAL-06. Session 和 Cookie 之间是什么关系？

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`网络` `Session` `Cookie` `认证`
- **核心要点**：
  - HTTP 是无状态协议，两者配合实现“服务端识别用户会话状态”
  - Cookie 存在浏览器端（容量约 4KB，每次同源请求自动携带）；Session 存在服务端（内存/Redis/数据库）
  - 经典协作流程：登录成功后服务端创建 Session 并生成 sessionId，通过 Set-Cookie 写给浏览器；后续请求浏览器自动带上 Cookie 里的 sessionId，服务端据此查出对应 Session 数据
- **参考答法**：一句话概括：Cookie 是浏览器端存凭证的“载体”，Session 是服务端存状态的“数据”，两者通过 sessionId 串联。Session 不依赖 Cookie 也能传（如 Header/URL），但 Cookie（配合 HttpOnly + Secure + SameSite）是最常见载体；多机集群部署时 Session 通常统一存 Redis 共享。
- **面试官连环追问**：
  - 如果浏览器禁用了 Cookie，Session 还能工作吗？现代前后端分离项目为什么常用 JWT 替代传统 Session？

### REAL-07. HTTP 状态码都有哪些含义？

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`网络` `HTTP状态码`
- **核心要点**：
  - 1xx（信息响应）：101 Switching Protocols（升级 WebSocket）
  - 2xx（成功）：200 OK、201 Created、204 No Content（删除成功/预检无响应体）、206 Partial Content（断点续传）
  - 3xx（重定向/缓存）：301 永久重定向、302 临时重定向、304 Not Modified（命中协商缓存）
  - 4xx（客户端错误）：400 参数错、401 未认证/登录过期、403 无权限、404 资源不存在、405 方法不允许、422 语义/DTO校验失败、429 请求过于频繁（限流）
  - 5xx（服务端错误）：500 服务内部异常、502 网关上游无响应、503 服务不可用/过载、504 网关超时
- **参考答法**：先按 1xx–5xx 五大类总分结构答，再重点挑面试高频码展开：301 vs 302、304（协商缓存）、401（未登录）vs 403（已登录无权限）、422（参数校验）、429（限流）、502（上游挂了）vs 504（上游超时）。
- **面试官连环追问**：
  - 401 和 403 的区别是什么？502 Bad Gateway 和 504 Gateway Timeout 分别代表线上什么故障？

### REAL-08. 什么是跨域？跨域怎么解决？

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`网络` `跨域` `CORS` `Nginx`
- **核心要点**：
  - 跨域是浏览器的同源策略（Same-Origin Policy）限制：协议、域名、端口三者有任意一个不同即为跨域
  - 注意：请求其实发到服务端了，是浏览器拦截了响应（非简单请求会先发 OPTIONS 预检）
  - 主流解法：① CORS（服务端设置 Access-Control-Allow-Origin 等响应头，带凭证时需 Allow-Credentials: true 且不能为 *）；② 反向代理（开发期 Vite/Webpack proxy，生产期 Nginx 同域转发）；③ 跨窗口通信用 postMessage；④ WebSocket 不受同源策略限制；⑤ 老方案 JSONP（仅 GET）
- **参考答法**：跨域本质是浏览器的安全限制，服务端之间调用不存在跨域。工程上开发期用 Vite/Webpack devServer proxy，生产期首选 Nginx 反向代理做到同域免跨域，或由后端规范配置 CORS 白名单响应头。
- **面试官连环追问**：
  - 配置 CORS 时，如果前端携带了 Cookie（withCredentials: true），后端 Access-Control-Allow-Origin 写成 * 会发生什么？

### REAL-09. 一个请求发出去后，窗口关闭或主动取消，该怎么处理？

- **来源**：真题收录 ｜ **难度**：中 ｜ **标签**：`网络` `AbortController` `请求取消` `sendBeacon`
- **核心要点**：
  - 场景 A（主动取消/路由切换/防竞态）：使用标准 AbortController，把 signal 传给 fetch / axios；组件卸载（useEffect cleanup / onUnmounted）或新请求发起前调 controller.abort()，并忽略 AbortError
  - 场景 B（窗口关闭时仍需可靠上报埋点/登出日志）：普通异步 fetch 会被浏览器直接丢弃，改用 navigator.sendBeacon(url, data) 或 fetch(url, { keepalive: true })
  - 服务端配合：监听 req.on("close") 及时中断耗时查询或上游 AI 流式生成，防止浪费服务器资源
- **参考答法**：要分两种业务意图答：如果是“不要结果了、要取消”（如切页面、用户点停止生成、快速切搜索词防竞态），前端用 AbortController.abort()，后端监听连接 close 及时止损；如果是“关页面前必须发完”（如行为埋点、草稿保存），改用 navigator.sendBeacon 或 fetch keepalive: true。
- **代码示例**：
```
// 1) 主动取消（Fetch / Axios 通用）
const controller = new AbortController();
fetch('/api/search?q=nest', { signal: controller.signal })
  .catch(err => {
    if (err.name === 'AbortError') return; // 主动取消不报错
    console.error(err);
  });
// 卸载或点击取消时：
controller.abort();

// 2) 页面关闭时可靠上报（不被丢弃）
window.addEventListener('pagehide', () => {
  navigator.sendBeacon('/api/analytics', JSON.stringify({ event: 'leave' }));
});
```
- **面试官连环追问**：
  - 前端调用 controller.abort() 取消一个 POST 写入请求，后端数据库一定不会写入成功吗？为什么？

### REAL-10. Vue 父子组件之间怎么传参？

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`Vue` `组件通信` `Vue3`
- **核心要点**：
  - 父 → 子：props（Vue 3 用 defineProps）；属性透传 $attrs
  - 子 → 父：自定义事件 emit（Vue 3 用 defineEmits）
  - 双向绑定：v-model（Vue 3 支持多个 v-model:title，3.4+ 可直接用 defineModel() 宏）
  - 模板引用：ref + defineExpose（父组件直接调用子组件暴露的方法/属性）
  - 补充跨层级/全局：provide / inject、Pinia 状态管理、插槽作用域数据（Scoped Slots）
- **参考答法**：核心坚持“单向数据流”：父传子用 props，子改父用 emit，表单类双向同步用 v-model / defineModel；需要父调子方法（如表单校验/弹窗打开）用 template ref 配合 defineExpose。跨多层级则用 provide/inject 或 Pinia。
- **代码示例**：
```
<!-- 子组件 Child.vue (Vue 3 <script setup>) -->
<script setup lang="ts">
const props = defineProps<{ title: string }>();
const emit = defineEmits<{ (e: 'change', val: string): void }>();
// Vue 3.4+ 双向绑定简写：
const model = defineModel<string>();

const reset = () => { model.value = ''; };
defineExpose({ reset });
</script>
```
- **面试官连环追问**：
  - 为什么 Vue 不建议在子组件里直接修改 props？如果 prop 是对象，改它的属性会怎样？

### REAL-11. 创建一个 user 表，包含姓名、性别、年龄等字段

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`SQL` `DDL` `建表`
- **核心要点**：
  - 主键 id（BIGINT/INT AUTO_INCREMENT PRIMARY KEY）、姓名 name（VARCHAR NOT NULL）
  - 性别 gender（TINYINT 或 ENUM，如 0未知/1男/2女，带默认值和注释）、年龄 age（TINYINT UNSIGNED）
  - 工程规范加分项：补上 created_at / updated_at 审计时间戳、表注释、字符集 utf8mb4；注意 user 在部分数据库（如 PG）是保留字，表名可用反引号 `user` 或命名为 sys_user / users
- **参考答法**：建表时除了题目要求的姓名、性别、年龄，顺手补上自增主键、NOT NULL/DEFAULT 约束、无符号整数和创建更新时间，能立刻体现真实工程素养（MySQL 用反引号包裹 `user` 防关键字冲突）。
- **代码示例**：
```
CREATE TABLE `user` (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  name       VARCHAR(50)     NOT NULL COMMENT '姓名',
  gender     TINYINT         NOT NULL DEFAULT 0 COMMENT '性别：0未知 1男 2女',
  age        TINYINT UNSIGNED NOT NULL DEFAULT 0 COMMENT '年龄',
  created_at DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  updated_at DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (id),
  INDEX idx_name (name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';
```
- **面试官连环追问**：
  - 为什么 VARCHAR(50) 比 CHAR(50) 更适合存姓名？性别用 TINYINT 还是 CHAR(1) 更好？

### REAL-12. 插入数据：小明、小红，年龄各 18

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`SQL` `DML` `INSERT`
- **核心要点**：
  - 显式指定列名（INSERT INTO `user` (name, gender, age) VALUES ...），不要省略列名避免表结构加列后报错
  - 支持单条 SQL 批量插入多行，减少网络往返与事务日志开销
- **参考答法**：使用多行 VALUES 批量插入写法，显式写出字段名更规范、性能也比两条单独 INSERT 更好。
- **代码示例**：
```
INSERT INTO `user` (name, gender, age)
VALUES
  ('小明', 1, 18),
  ('小红', 2, 18);
```
- **面试官连环追问**：
  - 如果一次要插入 10 万条数据，是一条一条插、还是一次拼 10 万行、还是分批（如每批 1000 行）插？为什么？

### REAL-13. 删除小红这条记录

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`SQL` `DML` `DELETE`
- **核心要点**：
  - 基本写法：DELETE FROM `user` WHERE name = '小红';
  - 生产安全加分项：① 删除前先 SELECT 确认命中行数，避免同名误删（真实业务优先按主键 id 删）；② 重要业务表通常做软删除（UPDATE `user` SET deleted_at = NOW() WHERE id = ?）而非物理 DELETE
- **参考答法**：标准 SQL 是 DELETE FROM `user` WHERE name = '小红'。面试时顺带提一句“线上严禁不带 WHERE 的 DELETE，且真实生产按主键 id 删除或做软删除防重名误删”，会非常加分。
- **代码示例**：
```
-- 1) 按姓名删除（题目标准写法）
DELETE FROM `user` WHERE name = '小红';

-- 2) 生产更推荐：先查确认 id 再按主键删除，或逻辑软删除
-- DELETE FROM `user` WHERE id = 2;
-- UPDATE `user` SET deleted_at = NOW() WHERE id = 2;
```
- **面试官连环追问**：
  - DELETE、TRUNCATE 和 DROP 三者有什么区别？哪一个可以回滚事务？

### REAL-14. call、apply、bind 的区别是什么？如何理解改变函数执行时的 this 指向？

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`JS基础` `this指向` `call/apply/bind`
- **核心要点**：
  - 三者共同点：第一个参数都是指定函数执行时的 this 对象（非严格模式下传 null/undefined 会指向全局 window/globalThis）
  - call vs apply：都会**立即执行**函数；唯一区别是传参方式——call 逐个传参 fn.call(obj, a, b)，apply 传数组 fn.apply(obj, [a, b])
  - bind：不立即执行，而是返回一个永久绑定了 this（及预设参数）的新函数；且箭头函数没有自己的 this，无法被 call/apply/bind 改变
  - this 指向口诀：谁调用指向谁（隐式绑定）< call/apply/bind（显式绑定）< new（构造绑定）；箭头函数继承外层词法作用域 this
- **参考答法**：核心记忆法：“call/apply 立刻调，apply 参数是数组（Array 开头都是 A）；bind 返新函数留着以后调”。理解 this 的关键是：普通函数的 this 不是定义时决定的，而是**调用那一刻**决定的，call/apply 的本质就是临时把函数借到目标对象上执行一次。
- **代码示例**：
```
function greet(prefix, suffix) {
  return `${prefix} ${this.name}${suffix}`;
}
const user = { name: '小明' };

greet.call(user, 'Hi,', '!');       // "Hi, 小明!"（逐个传参，立即执行）
greet.apply(user, ['Hi,', '!']);    // "Hi, 小明!"（数组传参，立即执行）
const bound = greet.bind(user, 'Hi,');
bound('~');                         // "Hi, 小明~"（返回新函数）
```
- **面试官连环追问**：
  - 如何手写一个简化版 Function.prototype.myCall？
  - 对一个已经被 bind 过的函数再调用 bind 或 call，this 会改变吗？（不会，以第一次 bind 为准，但 new 优先级高于 bind）

### REAL-15. 什么是原型和原型链？prototype 和 __proto__ 有什么区别？new 和 instanceof 的底层原理分别是什么？

- **来源**：真题收录 ｜ **难度**：中 ｜ **标签**：`JS基础` `原型链` `new` `instanceof`
- **核心要点**：
  - 两个核心概念分清：每个**函数**都有 prototype（显式原型，存共享方法）；每个**对象实例**都有 __proto__（隐式原型，标准写法 Object.getPrototypeOf(obj)），指向创建它的构造函数的 prototype
  - 原型链：访问对象属性时，自身找不到就顺着 __proto__ 向上找，直到 Object.prototype.__proto__ === null 为止
  - new 干了 4 件事：① 创建空对象 obj；② 将 obj.__proto__ 指向构造函数 Fn.prototype；③ 执行 Fn.call(obj, ...args) 绑定 this；④ 若构造函数返回引用类型则返回它，否则返回 obj
  - instanceof 原理：沿着左值的 __proto__ 原型链向上查找，看能否遇到右值构造函数的 prototype
- **参考答法**：把 prototype 和 __proto__ 分清就彻底通了：prototype 是“构造函数给所有孩子准备的共享工具箱”，__proto__ 是“每个实例身上连向妈妈工具箱的那根绳子”。一节节绳子串起来就是原型链，new 负责把绳子系上，instanceof 负责顺着绳子找认不认得这个构造函数的工具箱。
- **代码示例**：
```
// 手写 new
function myNew(Fn, ...args) {
  const obj = Object.create(Fn.prototype);
  const res = Fn.apply(obj, args);
  return (res && (typeof res === 'object' || typeof res === 'function')) ? res : obj;
}

// 手写 instanceof
function myInstanceof(left, right) {
  if (left === null || (typeof left !== 'object' && typeof left !== 'function')) return false;
  let proto = Object.getPrototypeOf(left);
  while (proto) {
    if (proto === right.prototype) return true;
    proto = Object.getPrototypeOf(proto);
  }
  return false;
}
```
- **面试官连环追问**：
  - ES6 的 class 继承（extends / super）和原型链是什么关系？
  - Object.create(null) 创建的对象有原型链吗？适合什么场景？

### REAL-16. 防抖（Debounce）和节流（Throttle）的区别是什么？各自适用什么场景并手写实现。

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`性能优化` `防抖` `节流` `手写代码`
- **核心要点**：
  - 防抖（回城被打断重来）：高频触发时每次都清掉旧定时器重新计时，只有停止触发超过 delay 毫秒才执行最后一次；适用：搜索框联想、窗口 resize、表单实时校验
  - 节流（技能 CD 冷却）：持续高频触发时，每隔固定间隔 delay 最多执行一次；适用：滚动加载、拖拽位置计算、高频点击防连点
- **参考答法**：记住一个形象比喻：防抖是“电梯等人，每进来一个人重新倒计时 3 秒才关门”；节流是“地铁发车，不管来多少人每 3 分钟只发一班”。手写时注意用 apply 保留 this 和参数 arguments。
- **代码示例**：
```
// 防抖
function debounce(fn, delay = 300) {
  let timer = null;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}

// 节流（时间戳版，首次立即触发）
function throttle(fn, delay = 300) {
  let last = 0;
  return function (...args) {
    const now = Date.now();
    if (now - last >= delay) {
      last = now;
      fn.apply(this, args);
    }
  };
}
```
- **面试官连环追问**：
  - 如果希望防抖支持“第一次点击立刻执行，后续连点不触发”（leading: true）怎么改？

### REAL-17. splice、slice、split 的区别是什么？shift 是什么？

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`JS基础` `数组方法` `字符串方法`
- **核心要点**：
  - slice(start, end)：数组和字符串都有；浅拷贝截取 [start, end) 区间，**不修改原数组/原字符串**
  - splice(start, deleteCount, ...items)：仅数组有；用于删除/替换/插入元素，**直接修改原数组**，返回被删除元素组成的数组
  - split(separator, limit)：仅字符串有；按分隔符把字符串拆分成数组，不改原字符串
  - shift()：数组方法，**删除并返回数组的第一个元素**（直接修改原数组，因所有后续元素前移，时间复杂度 O(n)）；对应 unshift 头部插入、pop 尾部删除、push 尾部追加
- **参考答法**：速记：split 是“字符串劈开成数组”；slice 是“切片不伤原件（数组/字符串通用）”；splice 是“动手术直接改原数组（增删改全能）”；shift 是“踢掉并返回数组第一项（O(n)）”。
- **代码示例**：
```
const arr = [1, 2, 3, 4];
arr.slice(1, 3);        // 返回 [2, 3]，arr 仍为 [1, 2, 3, 4]
arr.splice(1, 2, 99);   // 返回 [2, 3]，arr 变为 [1, 99, 4]
arr.shift();            // 返回 1，arr 变为 [99, 4]
'a-b-c'.split('-');     // 返回 ['a', 'b', 'c']
```
- **面试官连环追问**：
  - 为什么在 React/Vue 响应式状态更新中，通常用 slice / filter / 展开运算符而不是直接 splice / shift？

### REAL-18. DOM 事件流的三个阶段是什么？什么是事件委托？如何阻止事件冒泡和默认行为？

- **来源**：真题收录 ｜ **难度**：低 ｜ **标签**：`DOM` `事件流` `事件委托`
- **核心要点**：
  - 三阶段：捕获阶段（window → 目标元素，addEventListener 第三个参数 capture: true）→ 目标阶段 → 冒泡阶段（目标元素 → window，默认）
  - 事件委托（代理）：利用事件冒泡，把多个子元素的监听器统一绑到父容器上，通过 e.target.closest(...) 判断真实触发节点；优势：省内存 + 自动支持动态新增子元素
  - 阻止冒泡：e.stopPropagation()（e.stopImmediatePropagation() 还能阻止同一元素后续其他监听器）；阻止默认行为（如 a 跳转、form 提交）：e.preventDefault()
- **参考答法**：浏览器事件先从外到内捕获，到达目标后再从内到外冒泡。实际开发最常用事件委托（如长列表、表格操作列只绑一个 click 在父级），既减少上千个监听器内存占用，也不用在新加行时重新绑定。注意 focus/blur/scroll 不冒泡（可用 focusin/focusout 替代）。
- **面试官连环追问**：
  - e.target 和 e.currentTarget 的区别是什么？（前者是实际点到的最内层元素，后者是绑定监听器的元素）

### REAL-19. 前端的安全工程体系有哪些？实际项目里怎么系统性地做？

- **来源**：真题收录 ｜ **难度**：中 ｜ **标签**：`前端安全` `安全工程` `工程化`
- **核心要点**：
  - 代码与渲染安全：统一封装富文本/Markdown 清洗（DOMPurify）、ESLint 安全插件禁止危险 eval/innerHTML、配置 CSP 内容安全策略
  - 认证与传输安全：全站 HTTPS + HSTS、Cookie 配 HttpOnly + Secure + SameSite、Access/Refresh Token 隔离与自动轮转、敏感表单/接口防重放与限流
  - 供应链与构建安全：锁死 pnpm-lock.yaml、CI 跑 pnpm audit / Dependabot 定期扫依赖漏洞、严禁前端构建产物泄露私钥或 .env.local、生产关闭 public sourceMap（仅上传内部监控平台）
  - 权限与业务兜底：前端仅做菜单/按钮显隐体验，所有权限和数据隔离必须由后端鉴权兜底
- **参考答法**：安全工程不是零散背几个 XSS/CSRF 名词，而是贯穿“编码 → 依赖/构建 → 传输/认证 → 运维监控”的体系：CI 自动拦漏洞依赖、生产不暴露源码 Map、渲染层白名单净化、凭证与权限靠后端硬校验。
- **面试官连环追问**：
  - 生产环境关闭 sourceMap 后，线上报错怎么还原压缩代码的行号？（CI 构建时把 .map 上传到 Sentry/私有监控平台，不发到 CDN）

### REAL-20. AES 加密和 RSA 加密有什么区别？实际工程中（如 HTTPS）是怎么配合使用的？

- **来源**：真题收录 ｜ **难度**：中 ｜ **标签**：`加密` `AES` `RSA` `HTTPS`
- **核心要点**：
  - AES（对称加密）：加密和解密用**同一把密钥**；优点是计算极快、适合加密大体积业务数据；缺点是密钥在网络上传输分发容易被窃取
  - RSA（非对称加密）：有一对**公钥和私钥**（公钥加密→私钥解密；私钥签名→公钥验签）；优点是公钥可公开不怕分发；缺点是计算极慢、明文长度受限
  - 工程黄金组合（混合加密，HTTPS TLS 握手原理）：用 RSA（或 ECDHE）安全协商/加密传输一把随机生成的“会话密钥”，后续大量 HTTP 业务数据全用这把会话密钥走 AES 高速加密传输
- **参考答法**：一句话记清：AES 是一把钥匙开一把锁（快，适合传大货），RSA 是公钥锁、私钥开（慢，适合安全运钥匙）。HTTPS 既要安全又要快，所以握手阶段用非对称加密保护对称密钥交换，通信阶段用 AES 加密正文。
- **面试官连环追问**：
  - 加密（AES/RSA）和哈希（MD5/SHA256/bcrypt）的本质区别是什么？（加密可逆可解密，哈希单向不可逆）

### REAL-21. 了解 CI/CD 部署吗？讲讲一套完整的自动化流水线是怎么跑的。

- **来源**：真题收录 ｜ **难度**：中 ｜ **标签**：`工程化` `CI/CD` `自动化部署`
- **核心要点**：
  - CI（持续集成）：代码 Push / 提 PR 后自动触发流水线——安装锁死依赖（--frozen-lockfile）→ 类型检查（typecheck）→ Lint 代码规范 → 跑单元测试 → 构建产物/Docker 镜像，任一步失败直接阻断合并
  - CD（持续交付/部署）：主干合并或打 Tag 后自动推送镜像到镜像仓库 → 执行向后兼容的数据库 Migration → 滚动更新/蓝绿部署到测试/生产环境 → 校验 /health 健康检查，失败自动回滚
  - 常见工具：GitHub Actions、GitLab CI、Jenkins、Cloudflare Pages / Vercel（前端静态/Next.js 极速部署）
- **参考答法**：CI 管“合进去的代码没问题”，CD 管“安全丝滑地上线”。核心价值是把人工打包、手动传包、漏跑测试和环境不一致的风险全部自动化消除，让每次发版可重复、可追溯、可一键回滚。
- **面试官连环追问**：
  - 蓝绿部署、滚动更新和灰度发布（金丝雀发布）各有什么特点？

### REAL-22. Docker 的高频面试题有哪些？作为前端/全栈工程师，面试被问到 Docker 该怎么答最稳妥？

- **来源**：真题收录 ｜ **难度**：中 ｜ **标签**：`Docker` `高频面试题` `全栈部署`
- **核心要点**：
  - 1. 镜像（Image）vs 容器（Container）：镜像是只读静态模板（类比“类/安装包”），容器是镜像运行的活实例（类比“对象/进程”）
  - 2. 为什么用 Docker：解决“我本地能跑、线上报错”的环境一致性问题，实现依赖隔离、快速扩缩容与一键编排
  - 3. Dockerfile 核心优化：多阶段构建（builder 编译 → runner 只留 dist 缩体积）、先 COPY package.json 再 COPY 源码利用层缓存、非 root 用户、密钥走 env 不打进镜像
  - 4. Docker Compose 4 大件：depends_on + healthcheck（保证 DB 真正就绪）、volume（持久化数据防删容器丢库）、network（容器间服务名互通）、restart 策略
  - 5. 实话实说策略：哪怕以前主要由后端维护，也要能讲清自己在本地用 docker compose up 拉起 MySQL/Postgres/Redis 与前端/NestJS 联调的真实经历
- **参考答法**：前端转全栈被问 Docker，面试官不指望你精通 K8s 底层内核，只要你能清晰讲出“镜像与容器区别、多阶段构建怎么缩体积、volume 为什么持久化、depends_on 配合 healthcheck 解决启动顺序”，再结合自己本地用 Docker Compose 一键启 MySQL/Postgres/Redis + NestJS 联调的实践，就已经远超大多数候选人了。
- **面试官连环追问**：
  - Dockerfile 里 CMD 和 ENTRYPOINT 有什么区别？COPY 和 ADD 有什么区别？

### REAL-23. Vue 3 的 key 渲染和 Vue 2 有什么不一样？（v-if 自动 key / template v-for / 快速 Diff 算法）

- **来源**：真题收录 ｜ **难度**：中 ｜ **标签**：`Vue 3` `key 渲染` `Diff 算法` `LIS`
- **核心要点**：
  - 变化 1（v-if / v-else 分支自动生成 key）：Vue 2 中不同分支有相同标签（如两个 <input>）时，不手动写不同 key 会复用 DOM 导致输入内容串台；**Vue 3 编译器会自动为 v-if / v-else-if / v-else 分支生成唯一内部 key**，不再需要手动补 key
  - 变化 2（<template v-for> 的 key 位置改变）：Vue 2 不允许把 key 写在 <template> 上，必须分别写在内部子元素上；**Vue 3 要求把 key 直接写在 <template v-for="..." :key="item.id"> 上**
  - 变化 3（底层带 key 的 Diff 算法全面升级）：Vue 2 是**双端 Diff**（头头/尾尾/头尾/尾头）；Vue 3 的 patchKeyedChildren 升级为**快速 Diff 算法**——先预处理相同前缀和后缀，中间乱序部分用 key 映射表 + **最长递增子序列（LIS）** 求出无需移动的稳定子序列，只移动最少量的 DOM 节点
  - 不变的原则：v-for 依然强烈建议用稳定唯一 ID 做 key，不要用数组 index（增删/排序会导致有状态子组件错位）；不写 key 走 patchUnkeyedChildren 按索引就地复用
- **参考答法**：面试官说“现在 Vue 的 key 渲染跟以前不一样了”，指的正是 Vue 3 相对 Vue 2 的三大核心变化：① 条件分支 v-if/v-else 自动分配唯一 key，不再需要手写防复用；② <template v-for> 的 key 统一提到了 <template> 标签本身；③ 列表带 key 的 Diff 从 Vue 2 双端对比升级为 Vue 3 快速 Diff + 最长递增子序列（LIS），配合编译期 PatchFlag 静态提升，把 DOM 移动次数压到理论最少。
- **代码示例**：
```
<!-- Vue 3 变化 1：v-if / v-else 自动生成唯一 key，无需手动加 key -->
<input v-if="loginType === 'email'" placeholder="邮箱" />
<input v-else placeholder="手机号" />

<!-- Vue 3 变化 2：key 必须写在 <template> 上，而不是子元素上 -->
<template v-for="item in list" :key="item.id">
  <dt>{{ item.title }}</dt>
  <dd>{{ item.desc }}</dd>
</template>
```
- **面试官连环追问**：
  - 为什么 v-for 用 index 做 key，在列表头部插入或删除一项时会导致输入框内容错乱？
  - Vue 3 编译期的静态提升（hoistStatic）和 PatchFlag 靶向更新是如何配合 Diff 提速的？

---

## 九、手写代码 / 开放系统设计 / STAR 行为面与高频 SQL

### CDH-01. 【手写】实现 Promise.all 和 Promise.allSettled（注意边界条件与顺序保证）

- **来源**：手写·设计·行为面 ｜ **难度**：中 ｜ **标签**：`手写代码` `Promise.all` `异步`
- **核心要点**：
  - 入参可能是任意可迭代对象（先 Array.from 转为数组），空数组必须立刻 resolve([])
  - 结果数组必须严格按**输入顺序**存放（用 res[i] = val，绝不能 push）
  - 用计数器 count === list.length 判断全部完成（不能用 res.length，稀疏数组会出错）
  - 每个元素用 Promise.resolve(item) 兼容非 Promise 普通值；Promise.all 遇第一个失败立刻 reject，allSettled 永远 resolve 每项状态对象
- **参考答法**：核心是四个细节：空数组立刻返回、Promise.resolve 包装普通值、按索引 i 写入保证顺序、独立计数器判断全部结束。
- **代码示例**：
```
function myPromiseAll(iterable) {
  return new Promise((resolve, reject) => {
    const list = Array.from(iterable);
    if (list.length === 0) return resolve([]);
    const res = new Array(list.length);
    let done = 0;
    list.forEach((item, i) => {
      Promise.resolve(item).then(val => {
        res[i] = val;
        if (++done === list.length) resolve(res);
      }, reject);
    });
  });
}

function myPromiseAllSettled(iterable) {
  const list = Array.from(iterable);
  return myPromiseAll(
    list.map(item =>
      Promise.resolve(item).then(
        value => ({ status: 'fulfilled', value }),
        reason => ({ status: 'rejected', reason })
      )
    )
  );
}
```
- **面试官连环追问**：
  - 如果其中第 1 个 Promise 已经 reject 了，其余正在跑的 Promise 会自动取消吗？（不会，仍会在后台跑完，除非显式传 AbortSignal）

### CDH-02. 【手写】实现深拷贝 deepClone（支持循环引用、Date / RegExp / Map / Set / Symbol 键）

- **来源**：手写·设计·行为面 ｜ **难度**：中 ｜ **标签**：`手写代码` `深拷贝` `WeakMap`
- **核心要点**：
  - 为什么不能直接 JSON.parse(JSON.stringify(obj))：会丢 undefined / 函数 / Symbol，Date 变字符串，RegExp 变 {}，循环引用直接报错
  - 用 WeakMap 缓存已拷贝对象（hash.get(obj)），遇到循环引用直接返回缓存引用防栈溢出
  - 用 Reflect.ownKeys(obj) 同时遍历普通字符串键和 Symbol 键；现代浏览器/Node 也支持原生 structuredClone（但仍不支持拷贝函数）
- **参考答法**：面试手写深拷贝的评分关键就是 WeakMap 解决循环引用 + 常见内置对象（Date/RegExp/Map/Set）特判 + Reflect.ownKeys 兼容 Symbol。
- **代码示例**：
```
function deepClone(target, seen = new WeakMap()) {
  if (target === null || typeof target !== 'object') return target;
  if (target instanceof Date) return new Date(target.getTime());
  if (target instanceof RegExp) return new RegExp(target.source, target.flags);
  if (seen.has(target)) return seen.get(target);

  if (target instanceof Map) {
    const res = new Map();
    seen.set(target, res);
    target.forEach((v, k) => res.set(deepClone(k, seen), deepClone(v, seen)));
    return res;
  }
  if (target instanceof Set) {
    const res = new Set();
    seen.set(target, res);
    target.forEach(v => res.add(deepClone(v, seen)));
    return res;
  }

  const clone = Array.isArray(target) ? [] : Object.create(Object.getPrototypeOf(target));
  seen.set(target, clone);
  for (const key of Reflect.ownKeys(target)) {
    clone[key] = deepClone(target[key], seen);
  }
  return clone;
}
```
- **面试官连环追问**：
  - 浏览器原生 structuredClone(obj) 支持循环引用吗？它有什么局限？

### CDH-03. 【手写】把扁平菜单/部门数组转成树形结构 listToTree（要求时间复杂度 O(n)）

- **来源**：手写·设计·行为面 ｜ **难度**：低 ｜ **标签**：`手写代码` `数组转树` `后台高频`
- **核心要点**：
  - 后台权限菜单、部门树、评论盖楼极高频真题（对应 nest-admin 消灭递归 N+1 后的内存建树）
  - 暴力递归是 O(n²)；用 Map 一次建索引 + 一次挂载父子节点做到 O(n) 时间、O(n) 空间
  - 注意拷贝节点不污染原数组，且对孤儿节点（parentId 找不到父节点）做兜底处理
- **参考答法**：先遍历一遍用 Map<id, nodeWithChildren> 建哈希索引，再遍历一遍按 parentId 找到父节点 push 进 children，找不到或 parentId 为空则视为根节点。整段只需 O(n) 且与原数组顺序无关。
- **代码示例**：
```
function listToTree(list) {
  const map = new Map();
  const roots = [];
  for (const item of list) {
    map.set(item.id, { ...item, children: [] });
  }
  for (const item of list) {
    const node = map.get(item.id);
    const parent = item.parentId != null ? map.get(item.parentId) : null;
    if (parent) parent.children.push(node);
    else roots.push(node);
  }
  return roots;
}
```
- **面试官连环追问**：
  - 如果需要把树再拍平回扁平数组（treeToList），怎么用迭代栈或 DFS 写？

### CDH-04. 【手写】实现一个发布订阅器 EventEmitter（支持 on / off / once / emit）

- **来源**：手写·设计·行为面 ｜ **难度**：低 ｜ **标签**：`手写代码` `设计模式` `EventEmitter`
- **核心要点**：
  - 用 Map<eventName, Set<handler>> 存储监听回调（Set 天然去重且删除 O(1)）
  - once 的优雅实现：包装一个 wrapper，执行原回调后立刻 off(event, wrapper)，同时把原回调挂在 wrapper.origin 上以支持触发前手动 off(event, fn)
  - emit 遍历时建议拷贝一份 [...handlers]，防止某个回调内部调用 off 影响遍历
- **参考答法**：发布订阅是 Node.js EventEmitter、Vue 事件总线、前端跨模块通信的核心模式。用 Map + Set 实现最简洁，注意 once 要支持在触发前也能被 off 取消掉。
- **代码示例**：
```
class EventEmitter {
  constructor() { this.events = new Map(); }
  on(type, fn) {
    if (!this.events.has(type)) this.events.set(type, new Set());
    this.events.get(type).add(fn);
    return () => this.off(type, fn);
  }
  off(type, fn) {
    const set = this.events.get(type);
    if (!set) return;
    for (const h of set) {
      if (h === fn || h._origin === fn) set.delete(h);
    }
  }
  once(type, fn) {
    const wrapper = (...args) => { this.off(type, wrapper); fn(...args); };
    wrapper._origin = fn;
    this.on(type, wrapper);
  }
  emit(type, ...args) {
    const set = this.events.get(type);
    if (!set) return;
    for (const fn of [...set]) fn(...args);
  }
}
```
- **面试官连环追问**：
  - 观察者模式（Observer）和发布订阅模式（Pub/Sub）有什么区别？

### CDH-05. 【手写】实现 Koa 风格的异步洋葱模型中间件调度器 compose(middlewares)

- **来源**：手写·设计·行为面 ｜ **难度**：中 ｜ **标签**：`手写代码` `洋葱模型` `Node.js`
- **核心要点**：
  - 每个中间件形如 async (ctx, next) => { /* 前置 */ await next(); /* 后置 */ }
  - 核心递归 dispatch(i)：把 dispatch.bind(null, i + 1) 作为 next 传给第 i 个中间件，并用 Promise.resolve 包裹返回值
  - 防坑：用 index 变量记录已执行下标，若同一个中间件内连续调用两次 next()，直接 reject 报错（next() called multiple times）
- **参考答法**：洋葱模型是理解 Koa 中间件和 NestJS 拦截器前后切面的基石，不到 15 行代码就能写完，重点是防重复调 next() 和 Promise 链路错误透传。
- **代码示例**：
```
function compose(middlewares) {
  return function (ctx) {
    let lastIdx = -1;
    function dispatch(i) {
      if (i <= lastIdx) return Promise.reject(new Error('next() called multiple times'));
      lastIdx = i;
      const fn = middlewares[i];
      if (!fn) return Promise.resolve();
      try {
        return Promise.resolve(fn(ctx, () => dispatch(i + 1)));
      } catch (err) {
        return Promise.reject(err);
      }
    }
    return dispatch(0);
  };
}
```
- **面试官连环追问**：
  - 如果第 3 个中间件抛出了异常，第 1 个中间件里用 try { await next() } catch (e) 能捕获到吗？（能，这正是全局错误处理中间件的原理）

### CDH-06. 【手写算法】实现一个 O(1) 时间复杂度的 LRU（最近最少使用）缓存

- **来源**：手写·设计·行为面 ｜ **难度**：中 ｜ **标签**：`算法` `LRU缓存` `手写代码`
- **核心要点**：
  - 经典数据结构解法：哈希表 + 双向链表（Java/C++ 必写）
  - JS/TS 面试最优解：ES6 Map 天然按插入顺序维护 Key，且 get/set/delete 都是 O(1)
  - get(k)：命中则 delete(k) 再 set(k, v) 移到队尾（最新）；put(k, v)：存在先删再插，超容量则删 map.keys().next().value（队头最久未用）
- **参考答法**：JS 写 LRU 利用 Map 的有序性 15 行就能满分通过，写完后再口头补充一句“底层等价于哈希表 + 双向链表，Map 队头是最久未访问、队尾是最近访问”，面试官会很满意。
- **代码示例**：
```
class LRUCache {
  constructor(capacity) {
    this.capacity = capacity;
    this.cache = new Map();
  }
  get(key) {
    if (!this.cache.has(key)) return -1;
    const val = this.cache.get(key);
    this.cache.delete(key);
    this.cache.set(key, val); // 移至最新
    return val;
  }
  put(key, value) {
    if (this.cache.has(key)) this.cache.delete(key);
    this.cache.set(key, value);
    if (this.cache.size > this.capacity) {
      const oldestKey = this.cache.keys().next().value;
      this.cache.delete(oldestKey);
    }
  }
}
```
- **面试官连环追问**：
  - LRU 和 LFU（最不经常使用）淘汰策略有什么区别？Redis 的近似 LRU 为什么不维护全量双向链表？

### CDH-07. 【高频算法双题】无重复字符的最长子串（滑动窗口）& 有效括号（栈匹配）

- **来源**：手写·设计·行为面 ｜ **难度**：中 ｜ **标签**：`算法` `滑动窗口` `栈` `CodeTop高频`
- **核心要点**：
  - 无重复最长子串（LeetCode 3，前端最高频 Top 1）：左右指针维护窗口 + Map 记字符最新下标，遇重复字符时 left = Math.max(left, lastIdx + 1)，时间 O(n)
  - 有效括号（LeetCode 20）：遇左括号压栈（或直接压期望右括号），遇右括号弹栈比对，最后检查栈空，时间 O(n)
- **参考答法**：这两道是前端/全栈一面最高频的算法热身题，20 分钟内稳定一次 AC 是基本盘。注意滑动窗口更新 left 时必须取 Math.max 防止左指针回退。
- **代码示例**：
```
// 1) 无重复字符的最长子串 O(n)
function lengthOfLongestSubstring(s) {
  const lastIdx = new Map();
  let left = 0, maxLen = 0;
  for (let r = 0; r < s.length; r++) {
    const ch = s[r];
    if (lastIdx.has(ch)) left = Math.max(left, lastIdx.get(ch) + 1);
    lastIdx.set(ch, r);
    maxLen = Math.max(maxLen, r - left + 1);
  }
  return maxLen;
}

// 2) 有效括号 O(n)
function isValid(s) {
  const pair = { '(': ')', '[': ']', '{': '}' };
  const stack = [];
  for (const ch of s) {
    if (pair[ch]) stack.push(pair[ch]);
    else if (stack.pop() !== ch) return false;
  }
  return stack.length === 0;
}
```
- **面试官连环追问**：
  - 滑动窗口模板还能解哪些高频题？（最小覆盖子串、长度最小的子数组）

### CDH-08. 【系统设计】让你从 0 设计一个企业级 AI 对话 + RAG 知识库问答平台，前后端架构怎么画？核心难点怎么解？

- **来源**：手写·设计·行为面 ｜ **难度**：高 ｜ **标签**：`系统设计` `AI全栈` `架构`
- **核心要点**：
  - 1. 分层架构：Next.js 前端（流式 UI / Markdown / 引用气泡 / 知识库管理）→ NestJS API 网关（JWT+RBAC 鉴权 / 限流 / 额度校验 / SSE 转发）→ MySQL/PG（会话、消息、额度、权限）+ pgvector（向量检索）+ Redis（热上下文、滑动窗口限流、Bull 队列）
  - 2. 两条核心链路：① 离线知识库入库（上传 → Bull 异步 Worker 文本提取 → 递归切分 → Embedding → 写 pgvector → 状态通知）；② 在线流式问答（Query 改写 → 混合检索+Rerank → 拼上下文与引用 → LLM 流式 → Fetch ReadableStream 渲染 + AbortController 取消止损）
  - 3. 商业与安全兜底：租户/用户数据权限硬隔离（SQL WHERE 过滤）、Prompt Injection 工具权限硬校验、Token 计数与原子额度扣减、Docker Compose 一键编排与 traceId 日志监控
- **参考答法**：答系统设计切忌一上来堆术语，按“① 明确场景与非功能指标 → ② 画端到端分层架构 → ③ 拆两条核心链路（离线入库 + 在线流式）→ ④ 主动点出 3 个工程难点（流式防卡顿与中断止损、RAG 幻觉排障与权限隔离、高并发限流与额度防超扣）”四个步骤讲，立刻拉满架构师感。
- **面试官连环追问**：
  - 如果某份 PDF 文档有 500 页，上传后如何保证不超时、不把 Worker 内存打爆，并且用户能看到实时处理进度？

### CDH-09. 【系统设计】设计一个可视化工作流画布（如 React Flow / 低代码），如何实现 Undo/Redo 撤销重做以及数百节点的大画布性能优化？

- **来源**：手写·设计·行为面 ｜ **难度**：高 ｜ **标签**：`系统设计` `可视化画布` `Undo/Redo` `性能优化`
- **核心要点**：
  - Undo/Redo 方案：① 轻量级：命令栈/快照栈（past[] / present / future[]，限制最大栈深如 50 步，配合 Immer 的 patches 仅存增量 diff 省内存）；② 拖拽合并：onNodeDragStart 到 onNodeDragStop 整个拖动过程只压入 1 条历史记录，绝不在每次 mousemove 入栈
  - 大画布性能优化：① 视口虚拟化（onlyRenderVisibleElements，只渲染可见区域节点）；② 状态切片订阅（Zustand 按 nodeId 精确订阅，改 A 节点状态绝不触发 B 节点重渲染）；③ 节点组件 React.memo + 边路径缓存；④ 自动保存走 debounce 防抖 + 乐观提示
- **参考答法**：画布题最考前端架构功底：Undo/Redo 重点讲“操作粒度合并 + Immer Patch 增量栈”，性能重点讲“视口裁剪 + 按 nodeId 细粒度订阅防全图重绘”，后端配合讲“JSONB 持久化 + 拓扑排序检环 + Bull 异步执行 + SSE 节点高亮”。
- **面试官连环追问**：
  - 如果未来要支持多人同时编辑同一张工作流画布，Undo/Redo 怎么避免把别人的改动也撤销掉？（CRDT / OT 或基于操作的局部逆操作）

### CDH-10. 【系统设计】如何从 0 设计一套前端错误监控与性能上报 SDK？

- **来源**：手写·设计·行为面 ｜ **难度**：中 ｜ **标签**：`系统设计` `前端监控` `Web Vitals`
- **核心要点**：
  - 1. 错误采集：window.onerror（同步 JS 错）、window.addEventListener("error", ..., true)（捕获阶段抓图片/JS 资源加载失败）、unhandledrejection（未捕获 Promise 错）、框架错误边界（React ErrorBoundary / Vue errorHandler）与接口拦截器报错
  - 2. 性能与白屏：PerformanceObserver 采集 LCP / INP / CLS / TTFB；白屏检测用 document.elementsFromPoint 采样屏幕十字/对角线坐标点判断是否全为骨架/body
  - 3. 上报策略（防上报风暴）：错误指纹去重 + 采样率控制 + 批量合并队列 + 空闲时机（requestIdleCallback）发送；页面关闭走 navigator.sendBeacon / fetch keepalive；生产源码 .map 仅上传监控后端还原堆栈
- **参考答法**：好监控 SDK 必须做到“采集全、体积小、绝不影响主业务性能”：用采样+指纹去重+批量上报防把日志服务器打爆，关闭页面用 sendBeacon 保送达，所有监控代码自身包 try/catch 绝不反杀业务。
- **面试官连环追问**：
  - 第三方 CDN 加载的跨域脚本报错只显示 "Script error." 怎么拿到真实堆栈？（script 加 crossorigin="anonymous" + CDN 返回 CORS 头）

### CDH-11. 【系统设计】端到端设计一个大文件上传系统（支持秒传、断点续传、并发控制、对象存储直传）

- **来源**：手写·设计·行为面 ｜ **难度**：中 ｜ **标签**：`系统设计` `大文件上传` `对象存储`
- **核心要点**：
  - 1. 前端切片与 Hash：Blob.slice 按 5MB 切片，Web Worker 增量算内容 Hash（超大文件可用首尾+中间抽样 Hash 提速）
  - 2. 预检与秒传：带 fileHash 请求服务端 /upload/init，文件已存在直接返回 URL 秒传；部分存在返回已上传分片号数组
  - 3. 并发直传与断点续传：后端签发 S3/OSS Multipart 预签名 URL，前端用并发控制器（limit=3）直传缺失分片，单分片失败指数退避重试，刷新页面重查已传列表续传
  - 4. 合并与清理：全部分片传完调 /upload/complete 触发对象存储合并并落库；定时任务清理超过 24 小时未完成的废弃分片防空间泄漏
- **参考答法**：千万不要让大文件流量穿过业务 Node 服务器中转，用预签名 URL 直传对象存储既省带宽又防 OOM，服务端只管鉴权、签发上传凭证、记录元数据和清理过期碎片。
- **面试官连环追问**：
  - 多个用户同时上传同一个 2GB 热门视频，如何防止重复合并和存储多份拷贝？

### CDH-12. 【灵魂拷问】你之前主要是前端，后端和 AI 经验是个人项目还是公司生产落地的？怎么证明你能扛住真实线上并发和稳定性？

- **来源**：手写·设计·行为面 ｜ **难度**：高 ｜ **标签**：`灵魂拷问` `前端转全栈` `HR与终面`
- **核心要点**：
  - 原则：绝对诚实不造假（不把个人项目包装成百万日活生产），同时用“工程深度 + 真实排坑证据”把劣势转成主动权
  - 回答结构：① 坦诚定位——我有多年复杂前端生产交付底子，后端与 AI 是结合真实痛点系统性攻坚并独立做完完整闭环的；② 亮工程肌肉——不是调个 Demo，而是亲手排查并修过事务逃逸、N+1（13 条压到 1 条 8ms）、双 Token 轮转 Redis gap、权限缓存未命中/无 TTL Bug、FastAPI 视觉服务降级、41 条后端单测；③ 展示生产思维——清楚并发底线（条件更新/唯一约束/原子幂等/限流/异步队列），进团队能立刻承接前端主力和 Node/AI 业务模块
- **参考答法**：参考话术：“我实话实说，我过往在公司主要扛复杂前端交付，后端和 AI 全栈是我围绕真实产品（Color 11 与企业级 NestJS 架构）系统性补齐并独立跑通全链路的。但我不是照教程写 CRUD Demo——我专门按生产标准逐层排查了事务连接逃逸、N+1 查询、双 Token 单点状态同步、Redis 缓存无 TTL 与并发幂等这些问题，还搭了完整的单测和 Docker 编排。所以我既有 6 年前端线上兜底经验，又能直接上手 NestJS/Next.js/AI 链路，省去前后端大量沟通成本。”
- **面试官连环追问**：
  - 如果入职后让你独立负责一个高并发的 AI 接口上线，上线前你会做哪 5 项稳定性检查？

### CDH-13. 【STAR 攻坚】讲一个你做过最有挑战的技术攻坚或线上故障排查经历（附可直接套用的答题骨架）

- **来源**：手写·设计·行为面 ｜ **难度**：中 ｜ **标签**：`STAR法则` `项目攻坚` `故障复盘`
- **核心要点**：
  - STAR 结构：S（背景与痛点）→ T（你的目标与边界）→ A（排查路径、对比方案与关键动作，占 60% 篇幅）→ R（量化结果 + 长期机制沉淀）
  - 可备 2 个真实案例切换：① 前端性能/交互攻坚（结合过往工作真实量化数据：首屏耗时/包体积/长列表卡顿优化）；② 全栈/AI 架构攻坚（结合 Color 11 多端契约同步 + Python FastAPI 本地视觉零成本抠图与降级容错，或 nest-admin 认证/N+1/缓存缺陷系统性排查修复）
  - 加分收尾：最后一定落到“沉淀成了什么规范/监控/测试，确保同类问题以后不再发生”
- **参考答法**：面试官听 STAR 最爱听“为什么选方案 B 而不选方案 A（Trade-off）”以及“可量化的前后对比”。提前把自己的 2 个核心故事压缩到 2 分钟内讲完，留出钩子让面试官顺着你熟悉的方向追问。
- **面试官连环追问**：
  - 如果现在让你重新做一次这个项目，你会在架构上改掉哪两个决定？

### CDH-14. 【协作与提效】除了写业务代码，你做过哪些团队提效？遇到前后端联调扯皮或产品排期极紧时怎么处理？

- **来源**：手写·设计·行为面 ｜ **难度**：中 ｜ **标签**：`工程提效` `跨团队协作` `中高级必问`
- **核心要点**：
  - 工程提效抓手：① 契约驱动开发（pnpm Monorepo + packages/shared 或 OpenAPI 自动生成强类型客户端，消灭手写字段拼错和口头对齐）；② 质量左移（CI typecheck + 核心规则 Vitest 单测）；③ AI 辅助开发规范（先定 plan.md 和回归边界，再分批执行与单测验收，避免 AI 乱改代码）
  - 应对扯皮/紧排期：先对齐核心业务目标与上线底线 → 把需求拆成 P0 最小可用闭环和 P1 迭代项 → 用数据和风险清单跟产品/后端沟通取舍，而不是情绪化硬顶或无脑透支质量
- **参考答法**：5–6 年资深工程师和初级开发最大的分水岭是“能用工具和机制减少团队内耗”。把你在 Color 11 里用共享契约 + Swagger 代码生成 + 计划先行约束 AI 编码的真实实践讲出来，非常有说服力。
- **面试官连环追问**：
  - 你在团队里做 Code Review 时，最看重哪三件事？

### CDH-15. 【终面与反问】为什么从前端转向 AI 全栈？未来 2–3 年规划是什么？反问面试官问什么最加分？

- **来源**：手写·设计·行为面 ｜ **难度**：低 ｜ **标签**：`终面` `职业规划` `反问环节`
- **核心要点**：
  - 转型动机：顺应趋势 + 放大自身优势——AI 应用落地最核心的体验在前端流式交互与产品编排，但只懂前端改不了上下文、RAG、工具调用和计费限流；补齐 Node/NestJS/数据库/AI 链路后，能一个人打通产品闭环，交付效率翻倍
  - 2–3 年规划：先快速融入业务交付核心 AI/全栈模块，中期沉淀企业级 AI 前端组件/Agent 编排与可观测体系，成为既懂用户体验又懂服务端工程稳定性的主力
  - 高质量反问清单（每次挑 2 个）：① 团队目前 AI 能力处于探索验证期还是已经进了核心生产链路，最大瓶颈是效果调优还是工程稳定性？② 这个岗位入职前 3 个月最核心的交付目标和衡量标准是什么？③ 团队目前的技术栈和协作方式（比如前后端契约/CI 流程）是怎样的？
- **参考答法**：终面核心传递三个信号：务实（看重真实业务落地而非追概念）、能干活（前后端通吃省沟通成本）、稳定有思考（反问直击业务痛点与 90 天交付目标，而不是只问加班和福利）。
- **面试官连环追问**：
  - 谈薪资期望时，怎么既不报低吃亏，也不因报太高直接被筛掉？

### CDH-16. 【手写 SQL · 建表】设计用户表（users）和订单表（orders），包含主键、唯一约束、金额字段、状态字段和业务联合索引

- **来源**：手写·设计·行为面 ｜ **难度**：低 ｜ **标签**：`SQL手写` `DDL建表` `数据类型` `联合索引`
- **核心要点**：
  - 金额严禁用 FLOAT/DOUBLE（二进制浮点精度丢失），必须用 DECIMAL(10, 2) 或存整数“分”（BIGINT）
  - 订单号 order_no 加 UNIQUE 唯一索引；按“查某用户近期某状态订单”建联合索引 idx_user_status_created (user_id, status, created_at)
  - 状态用 TINYINT 带注释、NOT NULL + DEFAULT 避免三值 NULL 坑、统一 utf8mb4 字符集与 created_at/updated_at
- **参考答法**：面试让写建表 SQL，重点看 4 个工程意识：主键与唯一键、金额用 DECIMAL/分、按高频查询建联合索引（遵循最左前缀）、字段尽量 NOT NULL 且带默认与注释。
- **代码示例**：
```
CREATE TABLE users (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  username   VARCHAR(50)     NOT NULL COMMENT '用户名',
  email      VARCHAR(100)    NOT NULL COMMENT '邮箱',
  status     TINYINT         NOT NULL DEFAULT 1 COMMENT '1启用 0禁用',
  created_at DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uk_email (email)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE orders (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  order_no   VARCHAR(32)     NOT NULL COMMENT '订单号',
  user_id    BIGINT UNSIGNED NOT NULL COMMENT '用户ID',
  amount     DECIMAL(10, 2)  NOT NULL DEFAULT 0.00 COMMENT '金额(元)',
  status     TINYINT         NOT NULL DEFAULT 0 COMMENT '0待付 1已付 2取消',
  created_at DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uk_order_no (order_no),
  INDEX idx_user_status_created (user_id, status, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```
- **面试官连环追问**：
  - 为什么高并发互联网表往往不在数据库层建物理外键（FOREIGN KEY），而是在业务层维护关联 + 普通索引？

### CDH-17. 【手写 SQL · 分组聚合】查询“已支付订单中，总消费金额 > 1000 且订单数 ≥ 2 的用户”，按总金额倒序取前 10（并说明 WHERE 与 HAVING 区别）

- **来源**：手写·设计·行为面 ｜ **难度**：中 ｜ **标签**：`SQL手写` `GROUP BY` `HAVING` `执行顺序`
- **核心要点**：
  - WHERE 在分组（GROUP BY）之前过滤明细行（不能用聚合函数），过滤 status = 1 放 WHERE 能先走索引缩小数据量
  - HAVING 在分组之后过滤聚合结果（支持 SUM/COUNT）
  - SQL 逻辑执行顺序：FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
- **参考答法**：把行级条件（status = 1）尽量前移到 WHERE，聚合条件（SUM/COUNT）放 HAVING。能一口答出 SQL 逻辑执行顺序非常加分。
- **代码示例**：
```
SELECT
  u.id,
  u.username,
  COUNT(o.id)   AS order_count,
  SUM(o.amount) AS total_amount
FROM users u
INNER JOIN orders o ON u.id = o.user_id
WHERE o.status = 1
GROUP BY u.id, u.username
HAVING COUNT(o.id) >= 2 AND SUM(o.amount) > 1000
ORDER BY total_amount DESC
LIMIT 10;
```
- **面试官连环追问**：
  - 如果把 o.status = 1 写在 LEFT JOIN 的 WHERE 里和写在 ON 里，结果有什么区别？

### CDH-18. 【手写 SQL · LEFT JOIN】① 查询所有用户及其已支付订单数（没下过单显示 0）；② 查询从未下过单的用户

- **来源**：手写·设计·行为面 ｜ **难度**：低 ｜ **标签**：`SQL手写` `LEFT JOIN` `COUNT坑`
- **核心要点**：
  - 关键坑 1：统计右表数量必须用 COUNT(o.id)，不能用 COUNT(*)（无订单用户左连接后有一行右表全 NULL 的记录，COUNT(*) 会错算成 1）
  - 关键坑 2：过滤右表条件（o.status = 1）必须写在 ON 里，不能写在 WHERE 里，否则会把没订单的用户过滤掉导致 LEFT JOIN 退化成 INNER JOIN
  - 查“从未下过单”：LEFT JOIN 后加 WHERE o.id IS NULL（或 NOT EXISTS）
- **参考答法**：这两道题专门考 LEFT JOIN 的两个经典陷阱：COUNT(右表主键) 防把 0 算成 1，右表过滤放 ON 防止退化成 INNER JOIN。
- **代码示例**：
```
-- 1) 所有用户及已支付订单数（无订单显示 0）
SELECT u.id, u.username, COUNT(o.id) AS paid_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id AND o.status = 1
GROUP BY u.id, u.username;

-- 2) 从未下过单的用户
SELECT u.id, u.username
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.id IS NULL;
```
- **面试官连环追问**：
  - NOT IN (子查询) 如果子查询结果里包含 NULL，会发生什么诡异结果？（整条查询返回空集，所以推荐用 NOT EXISTS 或 LEFT JOIN ... IS NULL）

### CDH-19. 【手写 SQL · 窗口函数】查询每个部门薪资最高的前 2 名员工（employees 表：id, name, dept_id, salary）

- **来源**：手写·设计·行为面 ｜ **难度**：中 ｜ **标签**：`SQL手写` `窗口函数` `Top-N`
- **核心要点**：
  - 分组取 Top-N 最优雅标准解法：CTE + 窗口函数 OVER (PARTITION BY dept_id ORDER BY salary DESC)
  - 三个排名函数区别：ROW_NUMBER() 1,2,3 严格不并列；RANK() 1,1,3 跳跃并列；DENSE_RANK() 1,1,2 连续并列
  - MySQL 8.0+ 和 PostgreSQL 均原生支持窗口函数
- **参考答法**：分组 Top-N 是中高级 SQL 笔试最高频题，用 CTE + DENSE_RANK()（或 ROW_NUMBER()）一行搞定，并主动向面试官确认“同薪资并列时是否都要展示”。
- **代码示例**：
```
WITH ranked AS (
  SELECT
    id, name, dept_id, salary,
    DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
  FROM employees
)
SELECT id, name, dept_id, salary, rnk
FROM ranked
WHERE rnk <= 2;
```
- **面试官连环追问**：
  - 如果只让你用 GROUP BY 不用窗口函数，为什么很难直接写出“每组前 N 名”？

### CDH-20. 【手写 SQL · 更新与去重】① 写一条并发安全的余额/库存扣减 UPDATE；② 删除表中重复的 email 记录，只保留 id 最小的一条

- **来源**：手写·设计·行为面 ｜ **难度**：中 ｜ **标签**：`SQL手写` `UPDATE` `去重删除`
- **核心要点**：
  - 并发安全扣减：把余额/库存校验写进 WHERE 条件里（单条 SQL 原子行锁），再看 affectedRows === 1 判断是否成功
  - 去重删除（LeetCode 196 经典原题）：自连接 DELETE u1 FROM users u1 JOIN users u2 ON u1.email = u2.email AND u1.id > u2.id
- **参考答法**：第一题考线上防超卖/防超扣的原子 UPDATE 写法，第二题考经典表内去重 DELETE JOIN，全栈面试出现频率极高。
- **代码示例**：
```
-- 1) 并发安全扣减余额/额度（防扣成负数）
UPDATE user_quota
SET used_quota = used_quota + 100
WHERE user_id = 1 AND (total_quota - used_quota) >= 100;

-- 2) 删除重复邮箱，只保留 id 最小的一条（MySQL）
DELETE u1
FROM users u1
INNER JOIN users u2
  ON u1.email = u2.email AND u1.id > u2.id;
```
- **面试官连环追问**：
  - 在 PostgreSQL 里没有 DELETE u1 FROM ... JOIN 语法，怎么写等价的去重删除？（DELETE FROM users u1 USING users u2 WHERE u1.email = u2.email AND u1.id > u2.id）

---
