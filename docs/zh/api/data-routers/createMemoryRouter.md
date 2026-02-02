---
title: createMemoryRouter
---

# createMemoryRouter

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/components.tsx
-->

[MODES: data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.createMemoryRouter.html)

创建一个新的 [`DataRouter`](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html)，使用内存中的 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 栈来管理应用程序路径。适用于没有 DOM API 的非浏览器环境。

## 签名

```tsx
function createMemoryRouter(
  routes: RouteObject[],
  opts?: MemoryRouterOpts,
): DataRouter;
```

## 参数

### routes

应用程序路由

### opts.basename

应用程序的基础路径。

### opts.dataStrategy

覆盖并行运行 loaders 的默认数据策略 - 有关更多信息，请参见[文档](../../how-to/data-strategy)。

```tsx
let router = createBrowserRouter(routes, {
  async dataStrategy({
    matches,
    request,
    runClientMiddleware,
  }) {
    const matchesToLoad = matches.filter((m) =>
      m.shouldCallHandler(),
    );

    const results: Record<string, DataStrategyResult> = {};
    await runClientMiddleware(() =>
      Promise.all(
        matchesToLoad.map(async (match) => {
          results[match.route.id] = await match.resolve();
        }),
      ),
    );
    return results;
  },
});
```

### opts.future

为路由启用的 future 标志。

### opts.getContext

返回 [`RouterContextProvider`](../utils/RouterContextProvider) 实例的函数，该实例作为 `context` 参数提供给客户端 [`action`](../../start/data/route-object#action)、[`loader`](../../start/data/route-object#loader) 和 [middleware](../../how-to/middleware)。此函数在每次导航或 fetcher 调用时被调用以生成新的 `context` 实例。

### opts.hydrationData

如果你已经在服务器上执行了数据加载，则用于初始化路由的水合数据。

### opts.initialEntries

内存历史栈中的初始条目

### opts.initialIndex

应用程序应初始化到的 `initialEntries` 的索引

### opts.unstable_instrumentations

仪器对象数组，允许你在路由初始化之前（以及通过 `route.lazy` 或 `patchRoutesOnNavigation` 随后添加的任何路由）对路由和单个路由进行仪器化。这主要用于可观察性，例如使用日志记录和/或性能跟踪包装导航、获取以及路由 loaders/actions/middlewares。有关更多信息，请参见[文档](../../how-to/instrumentation)。

```tsx
let router = createBrowserRouter(routes, {
  unstable_instrumentations: [logging],
});

let logging = {
  router({ instrument }) {
    instrument({
      navigate: (impl, info) =>
        logExecution(`navigate ${info.to}`, impl),
      fetch: (impl, info) =>
        logExecution(`fetch ${info.to}`, impl),
    });
  },
  route({ instrument, id }) {
    instrument({
      middleware: (impl, info) =>
        logExecution(
          `middleware ${info.request.url} (route ${id})`,
          impl,
        ),
      loader: (impl, info) =>
        logExecution(
          `loader ${info.request.url} (route ${id})`,
          impl,
        ),
      action: (impl, info) =>
        logExecution(
          `action ${info.request.url} (route ${id})`,
          impl,
        ),
    });
  },
};

async function logExecution(
  label: string,
  impl: () => Promise<void>,
) {
  let start = performance.now();
  console.log(`start ${label}`);
  await impl();
  let duration = Math.round(performance.now() - start);
  console.log(`end ${label} (${duration}ms)`);
}
```

### opts.patchRoutesOnNavigation

在导航时延迟定义路由树的部分。

## 返回值

一个初始化的 [`DataRouter`](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html)，传递给 [`<RouterProvider>`](../data-routers/RouterProvider)
