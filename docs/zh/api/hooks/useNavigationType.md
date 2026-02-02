---
title: useNavigationType
---

# useNavigationType

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useNavigationType.html)

返回当前的 [`Navigation`](https://api.reactrouter.com/v7/types/react_router.Navigation.html) 操作，描述路由器如何到达当前 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html)，通过 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 栈上的 pop、push 或 replace。

## 签名

```tsx
function useNavigationType(): NavigationType;
```

## 返回值

当前的 [`NavigationType`](https://api.reactrouter.com/v7/enums/react_router.NavigationType.html)（`"POP"`、`"PUSH"` 或 `"REPLACE"`）
