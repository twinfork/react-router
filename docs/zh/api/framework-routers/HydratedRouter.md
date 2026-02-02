---
title: HydratedRouter
---

# HydratedRouter

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom-export/hydrated-router.tsx
-->

[MODES: framework]

## 概述

Framework 模式的路由组件，用于从 [`ServerRouter`](../framework-routers/ServerRouter) 水合（hydrate）路由。参见 [`entry.client.tsx`](../framework-conventions/entry.client.tsx)。

## 签名

```tsx
function HydratedRouter(props: HydratedRouterProps);
```

## Props

### getContext

上下文工厂函数，将传递给 [`createBrowserRouter`](../data-routers/createBrowserRouter)。
此函数将在每次导航/获取时被调用，以创建一个新的 `context` 实例，并使其可用于
[`clientAction`](../../start/framework/route-module#clientAction)/[`clientLoader`](../../start/framework/route-module#clientLoader)
函数。

### onError

错误处理函数，将在应用程序中遇到的任何中间件、loader、action 或渲染错误时被调用。这对于记录或报告错误很有用，而不是在 `ErrorBoundary` 中处理，因为它不受重新渲染的影响，每个错误只会运行一次。

`errorInfo` 参数从 [`componentDidCatch`](https://react.dev/reference/react/Component#componentdidcatch) 传递过来，仅在渲染错误时存在。

```tsx
<HydratedRouter onError=(error, info) => {
  let { location, params, unstable_pattern, errorInfo } = info;
  console.error(error, location, errorInfo);
  reportToErrorService(error, location, errorInfo);
}} />
```
