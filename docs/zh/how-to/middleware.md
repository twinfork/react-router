---
title: 中间件
---

# 中间件（Middleware）

[MODES: framework, data]

<br/>
<br/>

<docs-info>在框架模式下，你必须通过 [`future.v8_middleware`][future-flags] 标志来启用中间件，因为它包含对 `getLoadContext` 函数和 loader/action `context` 参数的一个小的[破坏性变更][getloadcontext]。</docs-info>

中间件允许你在匹配路径的 [`Response`][Response] 生成前后运行代码。这使得[常见模式][common-patterns]如身份验证、日志记录、错误处理和数据预处理能够以可复用的方式实现。

中间件以嵌套链的方式运行，在"向下"到达路由处理程序时从父路由执行到子路由，然后在 [`Response`][Response] 生成后从子路由"向上"返回到父路由。

例如，对于 `GET /parent/child` 请求，中间件将按以下顺序运行：

```text
- Root 中间件开始
  - Parent 中间件开始
    - Child 中间件开始
      - 运行 loaders，生成 HTML Response
    - Child 中间件结束
  - Parent 中间件结束
- Root 中间件结束
```

<docs-info>服务端中间件（框架模式）和客户端中间件（框架/数据模式）之间存在一些细微差异。在本文档中，我们将在大多数示例中引用服务端中间件，因为这对于过去在其他 HTTP 服务器中使用过中间件的用户来说最为熟悉。请参阅下面的[服务端与客户端中间件][server-client]部分了解更多信息。</docs-info>

## 快速开始（框架模式）

### 1. 启用中间件标志

首先，在你的 [React Router 配置][rr-config]中启用中间件：

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  future: {
    v8_middleware: true,
  },
} satisfies Config;
```

<docs-warning>启用中间件功能后，你的 [`action`][framework-action] 和 [`loader`][framework-loader] 的 `context` 参数类型会发生变化。如果你目前正在使用 `context`，请注意下面关于 [`getLoadContext`][getloadcontext] 的部分。</docs-warning>

### 2. 创建 context

中间件使用 `context` 提供者实例在中间件链中向下传递数据。
你可以使用 [`createContext`][createContext] 创建类型安全的 context 对象：

```ts filename=app/context.ts
import { createContext } from "react-router";
import type { User } from "~/types";

export const userContext = createContext<User | null>(null);
```

### 3. 从路由导出中间件

```tsx filename=app/routes/dashboard.tsx
import { redirect } from "react-router";
import { userContext } from "~/context";

// 服务端身份验证中间件
async function authMiddleware({ request, context }) {
  const user = await getUserFromSession(request);
  if (!user) {
    throw redirect("/login");
  }
  context.set(userContext, user);
}

export const middleware: Route.MiddlewareFunction[] = [
  authMiddleware,
];

// 客户端计时中间件
async function timingMiddleware({ context }, next) {
  const start = performance.now();
  await next();
  const duration = performance.now() - start;
  console.log(`导航耗时 ${duration}ms`);
}

export const clientMiddleware: Route.ClientMiddlewareFunction[] =
  [timingMiddleware];

export async function loader({
  context,
}: Route.LoaderArgs) {
  const user = context.get(userContext);
  const profile = await getProfile(user);
  return { profile };
}

export default function Dashboard({
  loaderData,
}: Route.ComponentProps) {
  return (
    <div>
      <h1>欢迎 {loaderData.profile.fullName}！</h1>
      <Profile profile={loaderData.profile} />
    </div>
  );
}
```

### 4. 更新你的 `getLoadContext` 函数（如适用）

如果你使用自定义服务器和 `getLoadContext` 函数，你需要更新实现以返回 [`RouterContextProvider`][RouterContextProvider] 实例，而不是 JavaScript 对象：

```diff
+import {
+  createContext,
+  RouterContextProvider,
+} from "react-router";
import { createDb } from "./db";

+const dbContext = createContext<Database>();

function getLoadContext(req, res) {
-  return { db: createDb() };
+  const context = new RouterContextProvider();
+  context.set(dbContext, createDb());
+  return context;
}
```

## 快速开始（数据模式）

<docs-info>注意，数据模式中没有 future 标志，因为你可以通过将中间件添加到路由来选择启用，不存在需要 future 标志的破坏性变更。</docs-info>

### 1. 创建 context

中间件使用 `context` 提供者实例在中间件链中向下传递数据。
你可以使用 [`createContext`][createContext] 创建类型安全的 context 对象：

```ts
import { createContext } from "react-router";
import type { User } from "~/types";

export const userContext = createContext<User | null>(null);
```

### 2. 将中间件添加到路由

```tsx
import { redirect } from "react-router";
import { userContext } from "~/context";

const routes = [
  {
    path: "/",
    middleware: [timingMiddleware], // 👈
    Component: Root,
    children: [
      {
        path: "profile",
        middleware: [authMiddleware], // 👈
        loader: profileLoader,
        Component: Profile,
      },
      {
        path: "login",
        Component: Login,
      },
    ],
  },
];

async function timingMiddleware({ context }, next) {
  const start = performance.now();
  await next();
  const duration = performance.now() - start;
  console.log(`导航耗时 ${duration}ms`);
}

async function authMiddleware({ context }) {
  const user = await getUser();
  if (!user) {
    throw redirect("/login");
  }
  context.set(userContext, user);
}

export async function profileLoader({
  context,
}: Route.LoaderArgs) {
  const user = context.get(userContext);
  const profile = await getProfile(user);
  return { profile };
}

export default function Profile() {
  let loaderData = useLoaderData();
  return (
    <div>
      <h1>欢迎 {loaderData.profile.fullName}！</h1>
      <Profile profile={loaderData.profile} />
    </div>
  );
}
```

### 3. 添加 `getContext` 函数（可选）

如果你希望在所有导航/获取操作中包含基础 context，可以向路由器添加 [`getContext`][getContext] 函数。这将在每次导航/获取时被调用以填充新的 context。

```tsx
let sessionContext = createContext();

const router = createBrowserRouter(routes, {
  getContext() {
    let context = new RouterContextProvider();
    context.set(sessionContext, getSession());
    return context;
  },
});
```

<docs-info>此 API 的存在是为了镜像框架模式中服务端的 `getLoadContext` API，它作为从 HTTP 服务器向 React Router 处理程序传递值的方式存在。这个 [`getContext`][getContext] API 可用于将 [`window`][window]/[`document`][document] 中的全局值传递给 React Router，但由于它们都在同一上下文（浏览器）中运行，你可以通过根路由中间件有效地实现相同的行为。因此，你可能不需要像在服务端那样使用此 API——但为了一致性而提供。</docs-warning>

## 核心概念

### 服务端与客户端中间件

服务端中间件在框架模式下的服务端运行，用于 HTML 文档请求和后续导航及 fetcher 调用的 `.data` 请求。由于服务端中间件在服务端响应 HTTP [`Request`][request] 运行，它通过 `next` 函数将 HTTP [`Response`][Response] 返回到中间件链上层：

```ts
async function serverMiddleware({ request }, next) {
  console.log(request.method, request.url);
  let response = await next();
  console.log(response.status, request.method, request.url);
  return response;
}

// 仅框架模式
export const middleware: Route.MiddlewareFunction[] = [
  serverMiddleware,
];
```

客户端中间件在框架模式和数据模式下的浏览器中运行，用于客户端导航和 fetcher 调用。客户端中间件与服务端中间件不同，因为没有 HTTP Request，所以没有 `Response` 向上冒泡。在大多数情况下，你可以忽略 `next` 的返回值，并在客户端中间件中不返回任何内容：

```ts
async function clientMiddleware({ request }, next) {
  console.log(request.method, request.url);
  await next();
  console.log(response.status, request.method, request.url);
}

// 框架模式
export const clientMiddleware: Route.ClientMiddlewareFunction[] =
  [clientMiddleware];

// 或者，数据模式
const route = {
  path: "/",
  middleware: [clientMiddleware],
  loader: rootLoader,
  Component: Root,
};
```

在某些情况下，你可能希望根据 loaders/action 的结果进行一些后处理。客户端中间件不是冒泡 `Response`，而是冒泡活动 [`dataStrategy`][datastrategy] 返回的值（`Record<string, DataStrategyResult>` - 按路由 id 键控）。这允许你根据执行的 `loader`/`action` 函数的结果在中间件中采取条件操作。

以下是作为客户端中间件实现的 [CMS 404 重定向][cms-redirect]用例示例：

```tsx
async function cmsFallbackMiddleware({ request }, next) {
  const results = await next();

  // 检查是否从任何路由获得 404，如果是，在 CMS 中查找重定向
  const found404 = Object.values(results).some(
    (r) =>
      isRouteErrorResponse(r.result) &&
      r.result.status === 404,
  );
  if (found404) {
    const cmsRedirect = await checkCMSRedirects(
      request.url,
    );
    if (cmsRedirect) {
      throw redirect(cmsRedirect, 302);
    }
  }
}
```

<docs-warning>在服务端中间件中，你不应该修改 `Response` 主体，只应读取状态/头部和设置头部。同样，在客户端中间件中，此值应被视为只读，因为它代表导航的"主体"或"数据"，应由 loaders/actions 驱动——而不是中间件。这也意味着在客户端中间件中，即使你需要从 `await next()` 捕获结果，通常也不需要返回结果。</docs-warning>

### 中间件何时运行

理解中间件*何时*运行非常重要，以确保你的应用程序按预期行为。

#### 服务端中间件

在已水合的框架模式应用中，服务端中间件的设计优先考虑 SPA 行为，默认不创建新的网络活动。中间件包装*现有*请求，仅在你*需要*访问服务器时运行。

这引出了一个问题：React Router 中的"处理程序"是什么？是路由？还是 `loader`？我们认为"这取决于情况"：

- 对于文档请求（`GET /route`），处理程序是路由——因为响应包含 `loader` 和路由组件
- 对于客户端导航的数据请求（`GET /route.data`），处理程序是 [`action`][data-action]/[`loader`][data-loader]，因为这是响应中包含的全部内容

因此：

- 无论 `loader` 是否存在，文档请求都会运行服务端中间件，因为我们仍在"处理程序"中渲染 UI
- 客户端导航仅在向服务器发出 `.data` 请求以获取 [`action`][framework-action]/[`loader`][framework-loader] 时才会运行服务端中间件

这对于请求注解中间件（如记录请求持续时间、检查/设置会话、设置传出缓存头等）是重要的行为。当没有理由访问服务器时，去服务器运行这些类型的中间件是无用的。这会导致服务器负载增加和嘈杂的服务器日志。

```tsx filename=app/root.tsx
// 此中间件不会在没有 `.data` 请求的客户端导航上运行
async function loggingMiddleware({ request }, next) {
  console.log(`请求: ${request.method} ${request.url}`);
  let response = await next();
  console.log(
    `响应: ${response.status} ${request.method} ${request.url}`,
  );
  return response;
}

export const middleware: Route.MiddlewareFunction[] = [
  loggingMiddleware,
];
```

然而，在某些情况下，你可能*希望*在*每次*客户端导航时运行某些服务端中间件——即使不存在 `loader`。例如，站点认证部分中的表单不需要 `loader`，但你更希望使用认证中间件在用户填写表单之前重定向他们——而不是在他们提交到 `action` 时。如果你的中间件符合这些条件，那么你可以在包含中间件的路由上放置一个 `loader`，以强制它始终为涉及该路由的客户端导航调用服务器。

```tsx filename=app/_auth.tsx
function authMiddleware({ request }, next) {
  if (!isLoggedIn(request)) {
    throw redirect("/login");
  }
}

export const middleware: Route.MiddlewareFunction[] = [
  authMiddleware,
];

// 通过添加 `loader`，我们强制 `authMiddleware` 在每次
// 涉及此路由的客户端导航时运行。
export async function loader() {
  return null;
}
```

#### 客户端中间件

客户端中间件更简单，因为我们已经在客户端，并且在导航时总是向路由器发出"请求"。无论是否有 `loader` 要运行，客户端中间件都会在每次客户端导航时运行。

### Context API

新的 context 系统提供类型安全，防止命名冲突，并允许你向嵌套中间件和 `action`/`loader` 函数提供数据。在框架模式下，这取代了之前的 `AppLoadContext` API。

```ts
// ✅ 类型安全
import { createContext } from "react-router";
const userContext = createContext<User>();

// 稍后在中间件/`loader` 中
context.set(userContext, user); // 必须是 `User` 类型
const user = context.get(userContext); // 返回 `User` 类型

// ❌ 旧方式（无类型安全）
context.user = user; // 可以是任何类型
```

#### `Context` 和 `AsyncLocalStorage`

Node 提供了 [`AsyncLocalStorage`][asynclocalstorage] API，它为你提供了一种通过异步执行上下文提供值的方式。虽然这是 Node API，但大多数现代运行时已经（大部分）使其可用（即 [Cloudflare][cloudflare]、[Bun][bun]、[Deno][deno]）。

理论上，我们可以直接利用 [`AsyncLocalStorage`][asynclocalstorage] 作为从中间件向子路由传递值的方式，但缺乏 100% 跨平台兼容性令人担忧，因此我们仍然希望提供一流的 `context` API，以便有一种方式发布保证以运行时无关方式工作的可复用中间件包。

也就是说，此 API 仍然与 React Router 中间件配合良好，可以代替或与 `context` API 一起使用：

<docs-info>[`AsyncLocalStorage`][asynclocalstorage] 在使用 [React Server Components](../how-to/react-server-components) 时*特别*强大，因为它允许你从 `middleware` 向 Server Components 和 Server Actions 提供信息，因为它们在同一服务器执行上下文中运行 🤯</docs-info>

```tsx filename=app/user-context.ts
import { AsyncLocalStorage } from "node:async_hooks";

const USER = new AsyncLocalStorage<User>();

export async function provideUser(
  request: Request,
  cb: () => Promise<Response>,
) {
  let user = await getUser(request);
  return USER.run(user, cb);
}

export function getUser() {
  return USER.getStore();
}
```

```tsx filename=app/root.tsx
import { provideUser } from "./user-context";

export const middleware: Route.MiddlewareFunction[] = [
  async ({ request, context }, next) => {
    return provideUser(request, async () => {
      let res = await next();
      return res;
    });
  },
];
```

```tsx filename=app/routes/_index.tsx
import { getUser } from "../user-context";

export async function loader() {
  let user = getUser();
  //...
}
```

### `next` 函数

`next` 函数的逻辑取决于它从哪个路由中间件被调用：

- 从非叶子中间件调用时，它运行链中的下一个中间件
- 从叶子中间件调用时，它执行任何路由处理程序并为请求生成结果 [`Response`][Response]

```ts
const middleware = async ({ context }, next) => {
  // 此处代码在处理程序之前运行
  console.log("之前");

  const response = await next();

  // 此处代码在处理程序之后运行
  console.log("之后");

  return response; // 客户端可选，服务端必需
};
```

<docs-warning>每个中间件只能调用一次 `next()`。多次调用将抛出错误</docs-warning>

### 跳过 `next()`

如果你不需要在处理程序之后运行代码，可以跳过调用 `next()`：

```ts
const authMiddleware = async ({ request, context }) => {
  const user = await getUser(request);
  if (!user) {
    throw redirect("/login");
  }
  context.set(userContext, user);
  // next() 会自动调用
};
```

### `next()` 和错误处理

React Router 通过路由 [`ErrorBoundary`][ErrorBoundary] 导出包含内置错误处理。就像 `action`/`loader` 抛出错误时一样，如果 `middleware` 抛出错误，它将被捕获并在适当的 [`ErrorBoundary`][ErrorBoundary] 处理，并通过祖先 `next()` 调用返回 [`Response`][Response]。这意味着 `next()` 函数永远不应该抛出错误，应该始终返回 [`Response`][Response]，所以你不需要担心将其包装在 try/catch 中。

这种行为对于允许中间件模式（如自动在传出响应上设置必需头部（即提交会话））从根 `middleware` 非常重要。如果来自 `middleware` 的任何错误导致 `next()` `throw`，我们将错过在返回途中执行祖先中间件，那些必需的头部将不会被设置。

```tsx filename=routes/parent.tsx
export const middleware: Route.MiddlewareFunction[] = [
  async (_, next) => {
    let res = await next();
    //  ^ res.status = 500
    // 此响应包含 ErrorBoundary
    return res;
  },
];
```

```tsx filename=routes/parent.child.tsx
export const middleware: Route.MiddlewareFunction[] = [
  async (_, next) => {
    let res = await next();
    //  ^ res.status = 200
    // 此响应包含成功的 UI 渲染
    throw new Error("哎呀，出错了！");
  },
];
```

渲染哪个 `ErrorBoundary` 将根据你的中间件是在调用 `next()` 函数*之前*还是*之后*抛出而有所不同。如果在*之后*抛出，它将像正常的 loader 错误一样从抛出的路由向上冒泡，因为我们已经运行了 loaders 并有适当的 `loaderData` 在路由组件中渲染。然而，如果在调用 `next()` *之前*抛出错误，那么我们还没有调用任何 loaders，没有可用的 `loaderData`。当这种情况发生时，我们必须向上冒泡到具有 `loader` 的最高路由，并从那里开始查找 `ErrorBoundary`。没有任何 `loaderData`，我们无法在该级别或以下渲染任何路由组件。

## `getLoadContext`/`AppLoadContext` 的变更

<docs-info>这仅适用于使用自定义服务器和自定义 `getLoadContext` 函数的情况</docs-info>

中间件引入了对 `getLoadContext` 生成并传递给 `action` 和 `loader` 的 `context` 参数的破坏性变更。当前模块增强 `AppLoadContext` 的方法并不是真正类型安全的，而只是告诉 TypeScript "相信我"。

中间件需要在客户端为 `clientMiddleware` 提供等效的 `context`，但我们不想从服务端复制这种我们已经不满意的模式，所以我们决定引入一个新的 API 来解决类型安全问题。

当选择启用中间件时，`context` 参数变为 [`RouterContextProvider`][RouterContextProvider] 的实例：

```ts
let dbContext = createContext<Database>();
let context = new RouterContextProvider();
context.set(dbContext, getDb());
//                     ^ 类型安全
let db = context.get(dbContext);
//  ^ Database
```

如果你使用自定义服务器和 `getLoadContext` 函数，你需要更新实现以返回 [`RouterContextProvider`][RouterContextProvider] 实例，而不是普通的 JavaScript 对象：

```diff
+import {
+  createContext,
+  RouterContextProvider,
+} from "react-router";
import { createDb } from "./db";

+const dbContext = createContext<Database>();

function getLoadContext(req, res) {
-  return { db: createDb() };
+  const context = new RouterContextProvider();
+  context.set(dbContext, createDb());
+  return context;
}
```

### 从 `AppLoadContext` 迁移

如果你目前正在使用 `AppLoadContext`，可以通过使用现有的模块增强来增强 [`RouterContextProvider`][RouterContextProvider] 而不是 `AppLoadContext` 来逐步迁移。然后，更新你的 `getLoadContext` 函数以返回 [`RouterContextProvider`][RouterContextProvider] 实例：

```diff
declare module "react-router" {
-  interface AppLoadContext {
+  interface RouterContextProvider {
    db: Database;
    user: User;
  }
}

function getLoadContext() {
  const loadContext = {...};
-  return loadContext;
+  let context = new RouterContextProvider();
+  Object.assign(context, loadContext);
+  return context;
}
```

这允许你在初始采用中间件时保持 `action`/`loader` 不变，因为它们仍然可以直接读取值（即 `context.db`）。

<docs-warning>此方法仅用于在 React Router v7 中采用中间件时的迁移策略，允许你逐步迁移到 `context.set`/`context.get`。不能假设此方法在 React Router 的下一个主要版本中仍然有效。</docs-warning>

<docs-warning>[`RouterContextProvider`][RouterContextProvider] 类也用于通过 `<HydratedRouter getContext>` 和 `<RouterProvider getContext>` 的客户端 `context` 参数。由于 `AppLoadContext` 主要用于从 HTTP 服务器向 React Router 处理程序传递值，你需要注意这些增强的字段在 `clientMiddleware`、`clientLoader` 或 `clientAction` 函数中将不可用，即使 TypeScript 告诉你它们可用（当然，除非你通过客户端的 `getContext` 提供这些字段）。</docs-warning>

## 常见模式

### 身份验证

```tsx filename=app/middleware/auth.ts
import { redirect } from "react-router";
import { userContext } from "~/context";
import { getSession } from "~/sessions.server";

export const authMiddleware = async ({
  request,
  context,
}) => {
  const session = await getSession(request);
  const userId = session.get("userId");

  if (!userId) {
    throw redirect("/login");
  }

  const user = await getUserById(userId);
  context.set(userContext, user);
};
```

```tsx filename=app/routes/protected.tsx
import { authMiddleware } from "~/middleware/auth";

export const middleware: Route.MiddlewareFunction[] = [
  authMiddleware,
];

export async function loader({
  context,
}: Route.LoaderArgs) {
  const user = context.get(userContext); // 保证存在
  return { user };
}
```

### 日志记录

```tsx filename=app/middleware/logging.ts
import { requestIdContext } from "~/context";

export const loggingMiddleware = async (
  { request, context },
  next,
) => {
  const requestId = crypto.randomUUID();
  context.set(requestIdContext, requestId);

  console.log(
    `[${requestId}] ${request.method} ${request.url}`,
  );

  const start = performance.now();
  const response = await next();
  const duration = performance.now() - start;

  console.log(
    `[${requestId}] 响应 ${response.status} (${duration}ms)`,
  );

  return response;
};
```

### CMS 404 重定向

```tsx filename=app/middleware/cms-fallback.ts
export const cmsFallbackMiddleware = async (
  { request },
  next,
) => {
  const response = await next();

  // 检查是否获得 404
  if (response.status === 404) {
    // 在 CMS 中检查重定向
    const cmsRedirect = await checkCMSRedirects(
      request.url,
    );
    if (cmsRedirect) {
      throw redirect(cmsRedirect, 302);
    }
  }

  return response;
};
```

### 响应头

```tsx filename=app/middleware/headers.ts
export const headersMiddleware = async (
  { context },
  next,
) => {
  const response = await next();

  // 添加安全头
  response.headers.set("X-Frame-Options", "DENY");
  response.headers.set("X-Content-Type-Options", "nosniff");

  return response;
};
```

### 条件中间件

```tsx
export const middleware: Route.MiddlewareFunction[] = [
  async ({ request, context }, next) => {
    // 仅对 POST 请求运行认证
    if (request.method === "POST") {
      await ensureAuthenticated(request, context);
    }
    return next();
  },
];
```

### 在 `action` 和 `loader` 之间共享 Context

<docs-info>在服务端，此方法仅适用于文档 POST 请求，因为 `context` 的作用域是请求。SPA 导航提交使用单独的 POST/GET 请求，因此你无法在它们之间共享 `context`。此模式在 `clientMiddleware`/`clientLoader`/`clientAction` 中始终有效，因为没有单独的 HTTP 请求。</docs-info>

```tsx
const sharedDataContext = createContext<any>();

export const middleware: Route.MiddlewareFunction[] = [
  async ({ request, context }, next) => {
    // 如果数据不存在则设置
    // 这仅在文档请求时运行一次
    // 在 SPA 提交中会运行两次（action 请求 + loader 请求）
    if (!context.get(sharedDataContext)) {
      context.set(
        sharedDataContext,
        await getExpensiveData(),
      );
    }
    return next();
  },
];

export async function action({
  context,
}: Route.ActionArgs) {
  const data = context.get(sharedDataContext);
  // 使用数据...
}

export async function loader({
  context,
}: Route.LoaderArgs) {
  const data = context.get(sharedDataContext);
  // 这里可以使用相同的数据
}
```

[future-flags]: ../upgrading/future
[Response]: https://developer.mozilla.org/en-US/docs/Web/API/Response
[common-patterns]: #common-patterns
[server-client]: #server-vs-client-middleware
[rr-config]: ../api/framework-conventions/react-router.config.ts
[framework-action]: ../start/framework/route-module#action
[framework-loader]: ../start/framework/route-module#loader
[getloadcontext]: #changes-to-getloadcontextapploadcontext
[datastrategy]: ../api/data-routers/createBrowserRouter#optsdatastrategy
[cms-redirect]: #cms-redirect-on-404
[createContext]: ../api/utils/createContext
[RouterContextProvider]: ../api/utils/RouterContextProvider
[getContext]: ../api/data-routers/createBrowserRouter#optsgetContext
[window]: https://developer.mozilla.org/en-US/docs/Web/API/Window
[document]: https://developer.mozilla.org/en-US/docs/Web/API/Document
[request]: https://developer.mozilla.org/en-US/docs/Web/API/Request
[data-action]: ../start/data/route-object#action
[data-loader]: ../start/data/route-object#loader
[asynclocalstorage]: https://nodejs.org/api/async_context.html#class-asynclocalstorage
[cloudflare]: https://developers.cloudflare.com/workers/runtime-apis/nodejs/asynclocalstorage/
[bun]: https://bun.sh/blog/bun-v0.7.0#asynclocalstorage-support
[deno]: https://docs.deno.com/api/node/async_hooks/~/AsyncLocalStorage
[ErrorBoundary]: ../start/framework/route-module#errorboundary
