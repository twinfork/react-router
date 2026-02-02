---
title: 水合
hidden: true
---

关于 `HydrateFallback` 的行为，有一些值得注意的细微差别：

- 它仅与初始文档请求和水合相关，不会在任何后续的客户端导航中渲染
- 它仅在你同时在给定路由上设置 [`clientLoader.hydrate=true`][hydrate-true] 时相关
- 如果你有 `clientLoader` 但没有服务端 `loader`，它也是相关的，因为这意味着 `clientLoader.hydrate=true`，否则根本没有 loader 数据从 `useLoaderData` 返回
  - 即使在这种情况下你没有指定 `HydrateFallback`，React Router 也不会渲染你的路由组件，而是会向上冒泡到任何祖先 `HydrateFallback` 组件
  - 这是为了确保 `useLoaderData` 保持"正常路径"
  - 没有服务端 `loader`，`useLoaderData` 在任何渲染的路由组件中都会返回 `undefined`
- 你不能在 `HydrateFallback` 中渲染 `<Outlet/>`，因为如果子路由在水合时运行 `clientLoader` 函数，它们的祖先 loader 数据可能尚不可用，无法保证子路由正确运行（即 `useRouteLoaderData()` 或 `useMatches()` 等用例）
