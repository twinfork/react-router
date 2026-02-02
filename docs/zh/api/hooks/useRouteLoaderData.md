---
title: useRouteLoaderData
---

# useRouteLoaderData

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useRouteLoaderData.html)

通过路由 ID 返回给定路由的 [`loader`](../../start/framework/route-module#loader) 数据。

路由 ID 是自动创建的。它们只是相对于 app 文件夹的路由文件路径，不包含扩展名。

| 路由文件名                   | 路由 ID                |
| ---------------------------- | ---------------------- |
| `app/root.tsx`               | `"root"`               |
| `app/routes/teams.tsx`       | `"routes/teams"`       |
| `app/whatever/teams.$id.tsx` | `"whatever/teams.$id"` |

```tsx
import { useRouteLoaderData } from "react-router";

function SomeComponent() {
  const { user } = useRouteLoaderData("root");
}

// 你也可以在 routes.ts 文件中手动指定自己的路由 ID：
route("/", "containers/app.tsx", { id: "app" });
useRouteLoaderData("app");
```

## 签名

```tsx
function useRouteLoaderData<T = any>(
  routeId: string,
): SerializeFrom<T> | undefined;
```

## 参数

### routeId

要返回 loader 数据的路由 ID

## 返回值

从指定路由的 [`loader`](../../start/framework/route-module#loader) 函数返回的数据，如果未找到则返回 `undefined`
