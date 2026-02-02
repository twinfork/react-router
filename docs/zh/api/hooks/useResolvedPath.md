---
title: useResolvedPath
---

# useResolvedPath

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useResolvedPath.html)

根据当前 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html) 解析给定 `to` 值的路径名。类似于 [`useHref`](../hooks/useHref)，但返回 [`Path`](https://api.reactrouter.com/v7/interfaces/react_router.Path.html) 而不是字符串。

```tsx
import { useResolvedPath } from "react-router";

function SomeComponent() {
  // 如果用户在 /dashboard/profile
  let path = useResolvedPath("../accounts");
  path.pathname; // "/dashboard/accounts"
  path.search; // ""
  path.hash; // ""
}
```

## 签名

```tsx
function useResolvedPath(
  to: To,
  {
    relative,
  }: {
    relative?: RelativeRoutingType;
  } = ,
): Path {}
```

## 参数

### to

要解析的路径

### options.relative

默认为 `"route"`，因此路由相对于路由树。设置为 `"path"` 可使相对路由针对路径段操作。

## 返回值

解析后的 [`Path`](https://api.reactrouter.com/v7/interfaces/react_router.Path.html) 对象，包含 `pathname`、`search` 和 `hash`
