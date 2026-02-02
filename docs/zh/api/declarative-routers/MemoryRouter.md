---
title: MemoryRouter
---

# MemoryRouter

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/components.tsx
-->

[MODES: declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.MemoryRouter.html)

将所有条目存储在内存中的声明式 [`<Router>`](../declarative-routers/Router)。

## 签名

```tsx
function MemoryRouter({
  basename,
  children,
  initialEntries,
  initialIndex,
  unstable_useTransitions,
}: MemoryRouterProps): React.ReactElement;
```

## Props

### basename

应用程序基础路径

### children

描述路由树的嵌套 [`Route`](../components/Route) 元素

### initialEntries

内存历史栈中的初始条目

### initialIndex

应用程序应初始化到的 `initialEntries` 的索引

### unstable_useTransitions

控制路由状态更新是否在内部包装在 [`React.startTransition`](https://react.dev/reference/react/startTransition) 中。

- 当保持 `undefined` 时，所有路由状态更新都包装在 `React.startTransition` 中
- 当设置为 `true` 时，[`Link`](../components/Link) 和 [`Form`](../components/Form) 导航将包装在 `React.startTransition` 中，所有路由状态更新都包装在 `React.startTransition` 中
- 当设置为 `false` 时，路由不会在任何导航或状态更改上利用 `React.startTransition`。

有关更多信息，请参见[文档](https://reactrouter.com/explanation/react-transitions)。
