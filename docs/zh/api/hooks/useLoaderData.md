---
title: useLoaderData
---

# useLoaderData

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useLoaderData.html)

返回最近路由的 [`loader`](../../start/framework/route-module#loader) 或 [`clientLoader`](../../start/framework/route-module#clientloader) 的数据。

```tsx
import { useLoaderData } from "react-router";

export async function loader() {
  return await fakeDb.invoices.findAll();
}

export default function Invoices() {
  let invoices = useLoaderData<typeof loader>();
  // ...
}
```

## 签名

```tsx
function useLoaderData<T = any>(): SerializeFrom<T>;
```

## 返回值

从路由的 [`loader`](../../start/framework/route-module#loader) 或 [`clientLoader`](../../start/framework/route-module#clientloader) 函数返回的数据
