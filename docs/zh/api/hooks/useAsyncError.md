---
title: useAsyncError
---

# useAsyncError

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useAsyncError.html)

返回最近的 [`<Await>`](../components/Await) 组件的拒绝值。

```tsx
import { Await, useAsyncError } from "react-router";

function ErrorElement() {
  const error = useAsyncError();
  return <p>哎呀，出错了！{error.message}</p>;
}

// 在你的应用中的某处
<Await
  resolve={promiseThatRejects}
  errorElement={<ErrorElement />}
/>;
```

## 签名

```tsx
function useAsyncError(): unknown;
```

## 返回值

在最近的 [`Await`](../components/Await) 组件中抛出的错误
