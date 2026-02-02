---
title: useLinkClickHandler
---

# useLinkClickHandler

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useLinkClickHandler.html)

处理路由器 [`<Link>`](../components/Link) 组件的点击行为。如果你需要创建具有与我们导出的 [`<Link>`](../components/Link) 相同点击行为的自定义 [`<Link>`](../components/Link) 组件，这会很有用。

## 签名

```tsx
function useLinkClickHandler<E extends Element = HTMLAnchorElement>(
  to: To,
  {
    target,
    replace: replaceProp,
    state,
    preventScrollReset,
    relative,
    viewTransition,
    unstable_defaultShouldRevalidate,
    unstable_useTransitions,
  }: {
    target?: React.HTMLAttributeAnchorTarget;
    replace?: boolean;
    state?: any;
    preventScrollReset?: boolean;
    relative?: RelativeRoutingType;
    viewTransition?: boolean;
    unstable_defaultShouldRevalidate?: boolean;
    unstable_useTransitions?: boolean;
  } = ,
): (event: React.MouseEvent<E, MouseEvent>) => void {}
```

## 参数

### to

要导航到的 URL，可以是字符串或部分 [`Path`](https://api.reactrouter.com/v7/interfaces/react_router.Path.html)。

### options.preventScrollReset

使用 [`ScrollRestoration`](../components/ScrollRestoration) 组件时，是否防止在导航完成时将滚动位置重置到视口顶部。默认为 `false`。

### options.relative

链接使用的[相对路由类型](https://api.reactrouter.com/v7/types/react_router.RelativeRoutingType.html)。默认为 `"route"`。

### options.replace

是否替换当前的 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 条目而不是推送新条目。默认为 `false`。

### options.state

要添加到此导航的 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 条目的状态。默认为 `undefined`。

### options.target

链接的 target 属性。默认为 `undefined`。

### options.viewTransition

为此导航启用[视图过渡](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API)。要在过渡期间应用特定样式，请参阅 [`useViewTransitionState`](../hooks/useViewTransitionState)。默认为 `false`。

### options.unstable_defaultShouldRevalidate

指定导航的默认重新验证行为。默认为 `true`。

### options.unstable_useTransitions

将导航包装在 [`React.startTransition`](https://react.dev/reference/react/startTransition) 中以进行并发渲染。默认为 `false`。

## 返回值

可在自定义 [`Link`](../components/Link) 组件中使用的点击处理函数。
