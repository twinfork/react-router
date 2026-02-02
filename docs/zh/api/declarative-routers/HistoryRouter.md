---
title: HistoryRouter
unstable: true
---

# unstable_HistoryRouter

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: declarative]

<br />
<br />

<docs-warning>此 API 是实验性的，可能会在次要/补丁版本中发生破坏性更改。请谨慎使用，并密切关注发布说明中的相关更改。</docs-warning>

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.unstable_HistoryRouter.html)

接受预实例化的 `history` 对象的声明式 [`<Router>`](../declarative-routers/Router)。
重要的是要注意，使用你自己的 `history` 对象是非常不鼓励的，可能会在你的包中添加两个版本的 `history` 库，除非你使用与 React Router 内部使用的相同版本的 `history` 库。

## 签名

```tsx
function HistoryRouter({
  basename,
  children,
  history,
  unstable_useTransitions,
}: HistoryRouterProps);
```

## Props

### basename

应用程序基础路径

### children

描述路由配置的 `<Route>` 组件

### history

供路由使用的 `History` 实现

### unstable_useTransitions

控制路由状态更新是否在内部包装在 [`React.startTransition`](https://react.dev/reference/react/startTransition) 中。

- 当保持 `undefined` 时，所有路由状态更新都包装在 `React.startTransition` 中
- 当设置为 `true` 时，[`Link`](../components/Link) 和 [`Form`](../components/Form) 导航将包装在 `React.startTransition` 中，所有路由状态更新都包装在 `React.startTransition` 中
- 当设置为 `false` 时，路由不会在任何导航或状态更改上利用 `React.startTransition`。

有关更多信息，请参见[文档](https://reactrouter.com/explanation/react-transitions)。
