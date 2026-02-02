---
title: StaticRouterProvider
---

# StaticRouterProvider

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/server.tsx
-->

[MODES: data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.StaticRouterProvider.html)

一个不能导航到任何其他 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html) 的 [`DataRouter`](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html)。这在没有状态 UI 的服务器上很有用。

```tsx
export async function handleRequest(request: Request) {
  let { query, dataRoutes } = createStaticHandler(routes);
  let context = await query(request));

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
function StaticRouterProvider({
  context,
  router,
  hydrate = true,
  nonce,
}: StaticRouterProviderProps);
```

## Props

### context

从 [`StaticHandler`](https://api.reactrouter.com/v7/interfaces/react_router.StaticHandler.html) 的 `query` 返回的 [`StaticHandlerContext`](https://api.reactrouter.com/v7/interfaces/react_router.StaticHandlerContext.html)

### hydrate

是否在客户端水合路由（默认 `true`）

### nonce

用于水合 [`<script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script) 标签的 [`nonce`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/nonce)

### router

来自 [`createStaticRouter`](../data-routers/createStaticRouter) 的静态 [`DataRouter`](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html)
