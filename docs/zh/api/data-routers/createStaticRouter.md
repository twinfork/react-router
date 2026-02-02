---
title: createStaticRouter
---

# createStaticRouter

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/server.tsx
-->

[MODES: data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.createStaticRouter.html)

为服务器端渲染创建一个静态 [`DataRouter`](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html)

```tsx
export async function handleRequest(request: Request) {
  let { query, dataRoutes } = createStaticHandler(routes);
  let context = await query(request);

  if (context instanceof Response) {
    return context;
  }

  let router = createStaticRouter(dataRoutes, context);
  return new Response(
    ReactDOMServer.renderToString(<StaticRouterProvider ... />),
    { headers: { "Content-Type": "text/html" } }
  );
}
```

## 签名

```tsx
function createStaticRouter(
  routes: RouteObject[],
  context: StaticHandlerContext,
  opts: {
    future?: Partial<FutureConfig>;
  } = ,
): DataRouter {}
```

## 参数

### routes

要为其创建静态 [`DataRouter`](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html) 的路由对象

### context

从 [`StaticHandler`](https://api.reactrouter.com/v7/interfaces/react_router.StaticHandler.html) 的 `query` 返回的 [`StaticHandlerContext`](https://api.reactrouter.com/v7/interfaces/react_router.StaticHandlerContext.html)

### opts.future

静态 [`DataRouter`](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html) 的 future 标志

## 返回值

一个静态 [`DataRouter`](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html)，可用于渲染提供的路由
