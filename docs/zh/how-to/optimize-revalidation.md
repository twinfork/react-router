---
title: 重新验证优化
hidden: true
---

[复制粘贴]

在客户端转换期间，React Router 将优化已经渲染的路由的重新加载，例如不重新加载未更改的布局路由。在其他情况下，如表单提交或搜索参数更改，React Router 不知道哪些路由需要重新加载，因此为了安全起见会重新加载所有路由。这确保你的 UI 始终与服务器上的状态保持同步。

此函数允许应用程序通过在 React Router 即将重新加载路由时返回 `false` 来进一步优化。如果你在路由模块上定义此函数，React Router 将在每次导航和调用 action 后的每次重新验证时遵循你的函数。同样，如果操作不当，这可能会使你的 UI 与服务器不同步，因此请小心。

`fetcher.load` 调用也会重新验证，但因为它们加载特定的 URL，所以不必担心路由参数或 URL 搜索参数的重新验证。`fetcher.load` 默认仅在 action 提交后和通过 [`useRevalidator`][use-revalidator] 的显式重新验证请求后重新验证。
