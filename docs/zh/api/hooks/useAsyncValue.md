---
title: useAsyncValue
---

# useAsyncValue

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useAsyncValue.html)

返回最近的 [`<Await>`](../components/Await) 组件中已解析的 Promise 值。

```tsx
function SomeDescendant() {
  const value = useAsyncValue();
  // ...
}

// 在你的应用中的某处
<Await resolve={somePromise}>
  <SomeDescendant />
</Await>;
```

## 签名

```tsx
function useAsyncValue(): unknown;
```

## 返回值

最近的 [`Await`](../components/Await) 组件中已解析的值
