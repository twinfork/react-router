---
title: useViewTransitionState
---

# useViewTransitionState

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useViewTransitionState.html)

当存在到指定位置的活动[视图过渡](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API)时，此 Hook 返回 `true`。这可用于对元素应用更细粒度的样式，以进一步自定义视图过渡。这要求通过 [`LinkProps.viewTransition`](https://api.reactrouter.com/v7/interfaces/react_router.LinkProps.html#viewTransition)（或 `Form`、`submit` 或 `navigate` 调用）为给定导航启用视图过渡。

## 签名

```tsx
function useViewTransitionState(
  to: To,
  {
    relative,
  }: {
    relative?: RelativeRoutingType;
  } = ,
) {}
```

## 参数

### to

要检查活动[视图过渡](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API)的 [`To`](https://api.reactrouter.com/v7/types/react_router.To.html) 位置。

### options.relative

解析 `to` 位置时使用的相对路由类型，默认为 `"route"`。有关更多详细信息，请参阅 [`RelativeRoutingType`](https://api.reactrouter.com/v7/types/react_router.RelativeRoutingType.html)。

## 返回值

如果存在到指定 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html) 的活动[视图过渡](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API)，则返回 `true`，否则返回 `false`。
