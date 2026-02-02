---
title: createStaticHandler
---

# createStaticHandler

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/server.tsx
-->

[MODES: data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.createStaticHandler.html)

创建一个静态处理程序来执行服务器端数据加载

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
function createStaticHandler(
  routes: RouteObject[],
  opts?: CreateStaticHandlerOptions,
);
```

## 参数

### routes

要为其创建静态处理程序的[路由对象](https://api.reactrouter.com/v7/types/react_router.RouteObject.html)

### opts.basename

静态处理程序的基础 URL（默认：`/`）

### opts.future

静态处理程序的 future 标志

## 返回值

一个静态处理程序，可用于查询提供的路由的数据
