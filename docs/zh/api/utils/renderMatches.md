---
title: renderMatches
---

# renderMatches

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/components.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.renderMatches.html)

将 [`matchRoutes`](../utils/matchRoutes) 的结果渲染为 React 元素。

## 签名

```tsx
function renderMatches(
  matches: RouteMatch[] | null,
): React.ReactElement | null;
```

## 参数

### matches

要渲染的[路由匹配](https://api.reactrouter.com/v7/interfaces/react_router.RouteMatch.html)数组

## 返回值

渲染匹配路由的 React 元素，如果没有匹配则返回 `null`
