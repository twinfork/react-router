---
title: useFetchers
---

# useFetchers

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useFetchers.html)

返回所有进行中的 [`Fetcher`](https://api.reactrouter.com/v7/types/react_router.Fetcher.html) 数组。这对于应用中那些没有创建 fetcher 但想使用其提交来参与乐观 UI 的组件很有用。

```tsx
import { useFetchers } from "react-router";

function SomeComponent() {
  const fetchers = useFetchers();
  fetchers[0].formData; // FormData
  fetchers[0].state; // 等等
  // ...
}
```

## 签名

```tsx
function useFetchers(): (Fetcher & {
  key: string;
})[];
```

## 返回值

所有进行中的 [`Fetcher`](https://api.reactrouter.com/v7/types/react_router.Fetcher.html) 数组，每个都有一个唯一的 `key` 属性。
