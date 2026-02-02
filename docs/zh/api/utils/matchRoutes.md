---
title: matchRoutes
---

# matchRoutes

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/router/utils.ts
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.matchRoutes.html)

将给定的路由与位置匹配并返回匹配数据。

```tsx
import { matchRoutes } from "react-router";

let routes = [
  {
    path: "/",
    Component: Root,
    children: [
      {
        path: "dashboard",
        Component: Dashboard,
      },
    ],
  },
];

matchRoutes(routes, "/dashboard"); // [rootMatch, dashboardMatch]
```

## 签名

```tsx
function matchRoutes<
  RouteObjectType extends AgnosticRouteObject =
    AgnosticRouteObject,
>(
  routes: RouteObjectType[],
  locationArg: Partial<Location> | string,
  basename = "/",
): AgnosticRouteMatch<string, RouteObjectType>[] | null;
```

## 参数

### routes

要匹配的路由对象数组。

### locationArg

要匹配的位置，可以是字符串路径或部分 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html) 对象

### basename

在匹配之前从位置中剥离的可选基础路径。默认为 `/`。

## 返回值

匹配的路由数组，如果未找到匹配则返回 `null`。
