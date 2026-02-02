---
title: 仪器化
unstable: true
---

# 仪器化

[MODES: framework, data]

<br/>
<br/>

<docs-warning>仪器化 API 是实验性的，可能在次要/补丁版本中发生破坏性更改。请谨慎使用，并**非常**密切关注发布说明中的相关更改。</docs-warning>

仪器化允许你在不修改实际路由处理程序的情况下，为 React Router 应用程序添加日志记录、错误报告和性能追踪。这为服务器和客户端上的生产应用程序提供了全面的可观测性解决方案。

## 概述

通过 React Router 仪器化 API，你可以提供"包装器"函数，这些函数在请求处理程序、路由器操作、路由中间件和/或路由处理程序周围执行。这允许你：

- 监控应用程序性能
- 添加日志记录
- 与可观测性平台集成（Sentry、DataDog、New Relic 等）
- 实现 OpenTelemetry 追踪
- 跟踪用户行为和导航模式

一个关键的设计原则是仪器化是**只读的** - 你可以观察正在发生的事情，但不能通过修改传递给路由处理程序的参数或从路由处理程序返回的数据来修改运行时应用程序行为。

<docs-info>
与任何仪器化方法一样，在运行时添加额外的代码执行可能会改变性能特征，与未仪器化的应用程序相比。请记住这一点，并执行适当的测试和/或利用条件仪器化，以避免在生产环境中产生负面的用户体验影响。
</docs-info>

## 快速开始（框架模式）

[modes: framework]

### 1. 服务器端仪器化

在 `entry.server.tsx` 中添加仪器化：

```tsx filename=app/entry.server.tsx
export const unstable_instrumentations = [
  {
    // 仪器化服务器处理程序
    handler(handler) {
      handler.instrument({
        async request(handleRequest, { request }) {
          let url = `${request.method} ${request.url}`;
          console.log(`Request start: ${url}`);
          await handleRequest();
          console.log(`Request end: ${url}`);
        },
      });
    },

    // 仪器化单个路由
    route(route) {
      // 如果需要，跳过特定路由的仪器化
      if (route.id === "root") return;

      route.instrument({
        async loader(callLoader, { request }) {
          let url = `${request.method} ${request.url}`;
          console.log(`Loader start: ${url} - ${route.id}`);
          await callLoader();
          console.log(`Loader end: ${url} - ${route.id}`);
        },
        // 其他可用的仪器化：
        // async action() { /* ... */ },
        // async middleware() { /* ... */ },
        // async lazy() { /* ... */ },
      });
    },
  },
];

export default function handleRequest(/* ... */) {
  // 你现有的 handleRequest 实现
}
```

### 2. 客户端仪器化

在 `entry.client.tsx` 中添加仪器化：

```tsx filename=app/entry.client.tsx
import { startTransition, StrictMode } from "react";
import { hydrateRoot } from "react-dom/client";
import { HydratedRouter } from "react-router/dom";

const unstable_instrumentations = [
  {
    // 仪器化路由器操作
    router(router) {
      router.instrument({
        // 仪器化导航
        async navigate(callNavigate, { currentUrl, to }) {
          let nav = `${currentUrl} → ${to}`;
          console.log(`Navigation start: ${nav}`);
          await callNavigate();
          console.log(`Navigation end: ${nav}`);
        },
        // 仪器化 fetcher 调用
        async fetch(
          callFetch,
          { href, currentUrl, fetcherKey },
        ) {
          let fetch = `${fetcherKey} → ${href}`;
          console.log(`Fetcher start: ${fetch}`);
          await callFetch();
          console.log(`Fetcher end: ${fetch}`);
        },
      });
    },

    // 仪器化单个路由（与服务器端相同）
    route(route) {
      // 如果需要，跳过特定路由的仪器化
      if (route.id === "root") return;

      route.instrument({
        async loader(callLoader, { request }) {
          let url = `${request.method} ${request.url}`;
          console.log(`Loader start: ${url} - ${route.id}`);
          await callLoader();
          console.log(`Loader end: ${url} - ${route.id}`);
        },
        // 其他可用的仪器化：
        // async action() { /* ... */ },
        // async middleware() { /* ... */ },
        // async lazy() { /* ... */ },
      });
    },
  },
];

startTransition(() => {
  hydrateRoot(
    document,
    <StrictMode>
      <HydratedRouter
        unstable_instrumentations={
          unstable_instrumentations
        }
      />
    </StrictMode>,
  );
});
```

## 快速开始（数据模式）

[modes: data]

在数据模式下，你在创建路由器时添加仪器化：

```tsx
import {
  createBrowserRouter,
  RouterProvider,
} from "react-router";

const unstable_instrumentations = [
  {
    // 仪器化路由器操作
    router(router) {
      router.instrument({
        // 仪器化导航
        async navigate(callNavigate, { currentUrl, to }) {
          let nav = `${currentUrl} → ${to}`;
          console.log(`Navigation start: ${nav}`);
          await callNavigate();
          console.log(`Navigation end: ${nav}`);
        },
        // 仪器化 fetcher 调用
        async fetch(
          callFetch,
          { href, currentUrl, fetcherKey },
        ) {
          let fetch = `${fetcherKey} → ${href}`;
          console.log(`Fetcher start: ${fetch}`);
          await callFetch();
          console.log(`Fetcher end: ${fetch}`);
        },
      });
    },

    // 仪器化单个路由（与服务器端相同）
    route(route) {
      // 如果需要，跳过特定路由的仪器化
      if (route.id === "root") return;

      route.instrument({
        async loader(callLoader, { request }) {
          let url = `${request.method} ${request.url}`;
          console.log(`Loader start: ${url} - ${route.id}`);
          await callLoader();
          console.log(`Loader end: ${url} - ${route.id}`);
        },
        // 其他可用的仪器化：
        // async action() { /* ... */ },
        // async middleware() { /* ... */ },
        // async lazy() { /* ... */ },
      });
    },
  },
];

const router = createBrowserRouter(routes, {
  unstable_instrumentations,
});

function App() {
  return <RouterProvider router={router} />;
}
```

## 核心概念

### 仪器化级别

你可以在不同级别仪器化应用程序。每个仪器化函数都接收第二个"info"参数，其中包含正在仪器化的特定方面的相关上下文信息。

#### 1. 处理程序级别（服务器）

[modes: framework]

仪器化处理所有服务器请求的顶级请求处理程序：

```tsx filename=entry.server.tsx
export const unstable_instrumentations = [
  {
    handler(handler) {
      handler.instrument({
        async request(handleRequest, { request, context }) {
          // 在应用程序的所有请求周围运行
          await handleRequest();
        },
      });
    },
  },
];
```

#### 2. 路由器级别（客户端）

[modes: framework,data]

仪器化客户端路由器操作，如导航和 fetcher 调用：

```tsx
export const unstable_instrumentations = [
  {
    router(router) {
      router.instrument({
        async navigate(callNavigate, { to, currentUrl }) {
          // 在导航操作周围运行
          await callNavigate();
        },
        async fetch(
          callFetch,
          { href, currentUrl, fetcherKey },
        ) {
          // 在 fetcher 操作周围运行
          await callFetch();
        },
      });
    },
  },
];

// 框架模式（entry.client.tsx）
<HydratedRouter
  unstable_instrumentations={unstable_instrumentations}
/>;

// 数据模式
const router = createBrowserRouter(routes, {
  unstable_instrumentations,
});
```

#### 3. 路由级别（服务器 + 客户端）

[modes: framework,data]

仪器化单个路由处理程序：

```tsx
const unstable_instrumentations = [
  {
    route(route) {
      route.instrument({
        async loader(
          callLoader,
          { params, request, context, unstable_pattern },
        ) {
          // 在 loader 执行周围运行
          await callLoader();
        },
        async action(
          callAction,
          { params, request, context, unstable_pattern },
        ) {
          // 在 action 执行周围运行
          await callAction();
        },
        async middleware(
          callMiddleware,
          { params, request, context, unstable_pattern },
        ) {
          // 在 middleware 执行周围运行
          await callMiddleware();
        },
        async lazy(callLazy) {
          // 在懒加载路由周围运行
          await callLazy();
        },
      });
    },
  },
];
```

### 只读设计

仪器化被设计为**仅供观察**。你不能：

- 修改传递给处理程序的参数
- 更改处理程序的返回值
- 改变应用程序行为

这确保了仪器化可以安全地添加到生产应用程序中，并且不会在路由逻辑中引入错误。

### 错误处理

为了确保仪器化代码不会影响运行时应用程序，错误会在内部捕获并防止向外传播。这种设计选择体现在两个方面。

首先，如果"处理程序"函数（loader、action、请求处理程序、导航等）抛出错误，该错误不会从仪器化中调用的 `callHandler` 函数中冒泡出来。相反，`callHandler` 函数返回类型为 `{ type: "success", error: undefined } | { type: "error", error: unknown }` 的判别联合结果。这确保你的整个仪器化函数无需任何 try/catch/finally 逻辑即可运行，以处理应用程序错误。

```tsx
export const unstable_instrumentations = [
  {
    route(route) {
      route.instrument({
        async loader(callLoader) {
          let { status, error } = await callLoader();

          if (status === "error") {
            // 错误情况 - `error` 已定义
          } else {
            // 成功情况 - `error` 未定义
          }
        },
      });
    },
  },
];
```

其次，如果你的仪器化函数抛出错误，React Router 将优雅地吞下该错误，使其不会向外冒泡并影响其他仪器化或应用程序行为。在这两个示例中，处理程序和所有其他仪器化函数仍将运行：

```tsx
export const unstable_instrumentations = [
  {
    route(route) {
      route.instrument({
        // 在调用处理程序之前抛出 - RR 将
        // 捕获错误并仍然调用 loader
        async loader(callLoader) {
          somethingThatThrows();
          await callLoader();
        },
        // 在调用处理程序之后抛出 - RR 将
        // 在内部捕获错误
        async action(callAction) {
          await callAction();
          somethingThatThrows();
        },
      });
    },
  },
];
```

### 组合

你可以通过提供数组来组合多个仪器化：

```tsx
export const unstable_instrumentations = [
  loggingInstrumentation,
  performanceInstrumentation,
  errorReportingInstrumentation,
];
```

每个仪器化都包装前一个，创建嵌套的执行链。

### 条件仪器化

你可以根据环境或其他因素有条件地启用仪器化：

```tsx
export const unstable_instrumentations =
  process.env.NODE_ENV === "production"
    ? [productionInstrumentation]
    : [developmentInstrumentation];
```

```tsx
// 或在仪器化内有条件地
export const unstable_instrumentations = [
  {
    route(route) {
      // 仅仪器化特定路由
      if (!route.id?.startsWith("routes/admin")) return;

      // 或者，仅在存在查询参数时仪器化
      let sp = new URL(request.url).searchParams;
      if (!sp.has("DEBUG")) return;

      route.instrument({
        async loader() {
          /* ... */
        },
      });
    },
  },
];
```

## 常见模式

### 请求日志记录（服务器）

```tsx
const logging: unstable_ServerInstrumentation = {
  handler({ instrument }) {
    instrument({
      request: (fn, { request }) =>
        log(`request ${request.url}`, fn),
    });
  },
  route({ instrument, id }) {
    instrument({
      middleware: (fn) => log(` middleware (${id})`, fn),
      loader: (fn) => log(`  loader (${id})`, fn),
      action: (fn) => log(`  action (${id})`, fn),
    });
  },
};

async function log(
  label: string,
  cb: () => Promise<unstable_InstrumentationHandlerResult>,
) {
  let start = Date.now();
  console.log(`➡️ ${label}`);
  await cb();
  console.log(`⬅️ ${label} (${Date.now() - start}ms)`);
}

export const unstable_instrumentations = [logging];
```

### OpenTelemetry 集成

```tsx
import { trace, SpanStatusCode } from "@opentelemetry/api";

const tracer = trace.getTracer("my-app");

const otel: unstable_ServerInstrumentation = {
  handler({ instrument }) {
    instrument({
      request: (fn, { request }) =>
        otelSpan(`request`, { url: request.url }, fn),
    });
  },
  route({ instrument, id }) {
    instrument({
      middleware: (fn, { unstable_pattern }) =>
        otelSpan(
          "middleware",
          { routeId: id, pattern: unstable_pattern },
          fn,
        ),
      loader: (fn, { unstable_pattern }) =>
        otelSpan(
          "loader",
          { routeId: id, pattern: unstable_pattern },
          fn,
        ),
      action: (fn, { unstable_pattern }) =>
        otelSpan(
          "action",
          { routeId: id, pattern: unstable_pattern },
          fn,
        ),
    });
  },
};

async function otelSpan(
  label: string,
  attributes: Record<string, string>,
  cb: () => Promise<unstable_InstrumentationHandlerResult>,
) {
  return tracer.startActiveSpan(
    label,
    { attributes },
    async (span) => {
      let { error } = await cb();
      if (error) {
        span.recordException(error);
        span.setStatus({
          code: SpanStatusCode.ERROR,
        });
      }
      span.end();
    },
  );
}

export const unstable_instrumentations = [otel];
```

### 客户端性能追踪

```tsx
const windowPerf: unstable_ClientInstrumentation = {
  router({ instrument }) {
    instrument({
      navigate: (fn, { to, currentUrl }) =>
        measure(`navigation:${currentUrl}->${to}`, fn),
      fetch: (fn, { href }) =>
        measure(`fetcher:${href}`, fn),
    });
  },
  route({ instrument, id }) {
    instrument({
      middleware: (fn) => measure(`middleware:${id}`, fn),
      loader: (fn) => measure(`loader:${id}`, fn),
      action: (fn) => measure(`action:${id}`, fn),
    });
  },
};

async function measure(
  label: string,
  cb: () => Promise<unstable_InstrumentationHandlerResult>,
) {
  performance.mark(`start:${label}`);
  await cb();
  performance.mark(`end:${label}`);
  performance.measure(
    label,
    `start:${label}`,
    `end:${label}`,
  );
}

<HydratedRouter unstable_instrumentations={[windowPerf]} />;
```
