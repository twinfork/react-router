---
title: Router
---

# Router

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/components.tsx
-->

[MODES: declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.Router.html)

为应用的其余部分提供位置上下文。

注意：你通常不会直接渲染 `<Router>`。相反，你会渲染一个更特定于你的环境的路由，例如在 Web 浏览器中使用 [`BrowserRouter`](../declarative-routers/BrowserRouter)，或在服务器渲染中使用 [`ServerRouter`](../framework-routers/ServerRouter)。

## 签名

```tsx
function Router({
  basename: basenameProp = "/",
  children = null,
  location: locationProp,
  navigationType = NavigationType.Pop,
  navigator,
  static: staticProp = false,
  unstable_useTransitions,
}: RouterProps): React.ReactElement | null;
```

## Props

### basename

应用程序的基础路径。这会添加到所有位置之前

### children

描述路由树的嵌套 [`Route`](../components/Route) 元素

### location

要匹配的位置。默认为当前位置。这可以是字符串或 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html) 对象。

### navigationType

触发此 `location` 更改的导航类型。默认为 `NavigationType.Pop`。

### navigator

用于导航的导航器。这通常是 history 对象或实现 [`Navigator`](https://api.reactrouter.com/v7/interfaces/react_router.Navigator.html) 接口的自定义导航器。

### static

此路由是否是静态的（用于 SSR）。如果为 `true`，路由将不会对位置更改做出反应。

### unstable_useTransitions

控制路由状态更新是否在内部包装在 [`React.startTransition`](https://react.dev/reference/react/startTransition) 中。

- 当保持 `undefined` 时，所有路由状态更新都包装在 `React.startTransition` 中
- 当设置为 `true` 时，[`Link`](../components/Link) 和 [`Form`](../components/Form) 导航将包装在 `React.startTransition` 中，所有路由状态更新都包装在 `React.startTransition` 中
- 当设置为 `false` 时，路由不会在任何导航或状态更改上利用 `React.startTransition`。

有关更多信息，请参见[文档](https://reactrouter.com/explanation/react-transitions)。
