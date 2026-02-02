---
title: useInRouterContext
---

# useInRouterContext

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useInRouterContext.html)

如果此组件是 [`Router`](../declarative-routers/Router) 的后代，则返回 `true`，用于确保组件在 [`Router`](../declarative-routers/Router) 中使用。

## 签名

```tsx
function useInRouterContext(): boolean;
```

## 返回值

组件是否在 [`Router`](../declarative-routers/Router) 上下文中
