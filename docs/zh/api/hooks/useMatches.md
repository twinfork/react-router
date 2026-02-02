---
title: useMatches
---

# useMatches

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useMatches.html)

返回活动的路由匹配，用于访问父/子路由的 `loaderData` 或路由的 [`handle`](../../start/framework/route-module#handle) 属性。

## 签名

```tsx
function useMatches(): UIMatch[];
```

## 返回值

当前路由层次结构的 [UI 匹配](https://api.reactrouter.com/v7/interfaces/react_router.UIMatch.html)数组
