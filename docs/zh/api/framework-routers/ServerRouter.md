---
title: ServerRouter
---

# ServerRouter

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/ssr/server.tsx
-->

[MODES: framework]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.ServerRouter.html)

Framework 模式下 React Router 应用的服务器入口点。此组件用于从服务器生成响应中的 HTML。参见 [`entry.server.tsx`](../framework-conventions/entry.server.tsx)。

## 签名

```tsx
function ServerRouter({
  context,
  url,
  nonce,
}: ServerRouterProps): ReactElement;
```

## Props

### context

包含 manifest、路由模块和渲染所需的其他数据的入口上下文。

### nonce

用于[内容安全策略（CSP）](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)合规性的可选 `nonce`，用于允许内联脚本安全运行。

### url

正在处理的请求的 URL。
