---
title: useHref
---

# useHref

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useHref.html)

根据当前 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html) 解析 URL。

```tsx
import { useHref } from "react-router";

function SomeComponent() {
  let href = useHref("some/where");
  // "/resolved/some/where"
}
```

## 签名

```tsx
function useHref(
  to: To,
  {
    relative,
  }: {
    relative?: RelativeRoutingType;
  } = ,
): string {}
```

## 参数

### to

要解析的路径

### options.relative

默认为 `"route"`，因此路由相对于路由树。设置为 `"path"` 可使相对路由针对路径段操作。

## 返回值

解析后的 href 字符串
