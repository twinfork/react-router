---
title: useOutlet
---

# useOutlet

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useOutlet.html)

返回路由层次结构此级别的子路由元素。由 [`<Outlet>`](../components/Outlet) 在内部使用以渲染子路由。

## 签名

```tsx
function useOutlet(
  context?: unknown,
): React.ReactElement | null;
```

## 参数

### context

要传递给 outlet 的上下文

## 返回值

子路由元素，如果没有子路由匹配则返回 `null`
