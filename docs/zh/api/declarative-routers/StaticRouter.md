---
title: StaticRouter
---

# StaticRouter

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/server.tsx
-->

[MODES: declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.StaticRouter.html)

一个不能导航到任何其他 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html) 的 [`<Router>`](../declarative-routers/Router)。这在没有状态 UI 的服务器上很有用。

## 签名

```tsx
function StaticRouter({
  basename,
  children,
  location: locationProp = "/",
}: StaticRouterProps);
```

## Props

### basename

静态路由的基础 URL（默认：`/`）

### children

在静态路由内渲染的子元素

### location

静态路由渲染的 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html)（默认：`/`）
