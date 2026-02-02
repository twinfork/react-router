---
title: useRouteError
---

# useRouteError

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useRouteError.html)

访问在 [`action`](../../start/framework/route-module#action)、[`loader`](../../start/framework/route-module#loader) 或组件渲染期间抛出的错误，以便在路由模块的 [`ErrorBoundary`](../../start/framework/route-module#errorboundary) 中使用。

```tsx
export function ErrorBoundary() {
  const error = useRouteError();
  return <div>{error.message}</div>;
}
```

## 签名

```tsx
function useRouteError(): unknown;
```

## 返回值

在路由[加载](../../start/framework/route-module#loader)、[`action`](../../start/framework/route-module#action) 执行或渲染期间抛出的错误
