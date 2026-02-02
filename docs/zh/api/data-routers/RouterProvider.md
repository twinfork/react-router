---
title: RouterProvider
---

# RouterProvider

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/components.tsx
-->

[MODES: data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.RouterProvider.html)

为给定的 [`DataRouter`](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html) 渲染 UI。此组件通常应位于应用程序元素树的顶部。

```tsx
import { createBrowserRouter } from "react-router";
import { RouterProvider } from "react-router/dom";
import { createRoot } from "react-dom/client";

const router = createBrowserRouter(routes);
createRoot(document.getElementById("root")).render(
  <RouterProvider router={router} />,
);
```

<docs-info>请注意，此组件从 `react-router` 和 `react-router/dom` 导出，唯一的区别是后者自动连接 `react-dom` 的 [`flushSync`](https://react.dev/reference/react-dom/flushSync) 实现。你几乎总是想使用 `react-router/dom` 中的版本，除非你在非 DOM 环境中运行。</docs-info>

## 签名

```tsx
function RouterProvider({
  router,
  flushSync: reactDomFlushSyncImpl,
  onError,
  unstable_useTransitions,
}: RouterProviderProps): React.ReactElement;
```

## Props

### flushSync

用于刷新更新的 [`ReactDOM.flushSync`](https://react.dev/reference/react-dom/flushSync) 实现。

你通常不必担心这个：

- 从 `react-router/dom` 导出的 `RouterProvider` 会在内部为你处理这个
- 如果你在非 DOM 环境中渲染，可以从 `react-router` 导入 `RouterProvider` 并忽略此 prop

### onError

错误处理函数，将在应用程序中遇到的任何中间件、loader、action 或渲染错误时被调用。这对于记录或报告错误很有用，而不是在 `ErrorBoundary` 中处理，因为它不受重新渲染的影响，每个错误只会运行一次。

`errorInfo` 参数从 [`componentDidCatch`](https://react.dev/reference/react/Component#componentdidcatch) 传递过来，仅在渲染错误时存在。

```tsx
<RouterProvider onError=(error, info) => {
  let { location, params, unstable_pattern, errorInfo } = info;
  console.error(error, location, errorInfo);
  reportToErrorService(error, location, errorInfo);
}} />
```

### router

用于导航和数据获取的 [`DataRouter`](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html) 实例。

### unstable_useTransitions

控制路由状态更新是否在内部包装在 [`React.startTransition`](https://react.dev/reference/react/startTransition) 中。

- 当保持 `undefined` 时，所有状态更新都包装在 `React.startTransition` 中
  - 如果你在 `startTransition` 中包装自己的导航/fetchers，这可能会导致错误行为。
- 当设置为 `true` 时，[`Link`](../components/Link) 和 [`Form`](../components/Form) 导航将包装在 `React.startTransition` 中，路由状态更改将包装在 `React.startTransition` 中，并通过 [`useOptimistic`](https://react.dev/reference/react/useOptimistic) 发送，以将导航中的路由状态更改显示到 UI。
- 当设置为 `false` 时，路由不会在任何导航或状态更改上利用 `React.startTransition` 或 `React.useOptimistic`。

有关更多信息，请参见[文档](https://reactrouter.com/explanation/react-transitions)。
