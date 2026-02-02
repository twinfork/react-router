---
title: Navigate
---

# Navigate

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/components.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.Navigate.html)

[`useNavigate`](../hooks/useNavigate) 的基于组件的版本，用于在无法使用 hook 的 [`React.Component` 类](https://react.dev/reference/react/Component)中使用。

建议避免使用此组件，而使用 [`useNavigate`](../hooks/useNavigate)。

```tsx
<Navigate to="/tasks" />
```

## 签名

```tsx
function Navigate({
  to,
  replace,
  state,
  relative,
}: NavigateProps): null;
```

## 属性

### relative

如何解释 `to` 属性中的相对路由。参见 [`RelativeRoutingType`](https://api.reactrouter.com/v7/types/react_router.RelativeRoutingType.html)。

### replace

是否替换 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 堆栈中的当前条目

### state

要传递给新 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html) 的状态，存储在 [`history.state`](https://developer.mozilla.org/en-US/docs/Web/API/History/state) 中。

### to

要导航到的路径。这可以是字符串或 [`Path`](https://api.reactrouter.com/v7/interfaces/react_router.Path.html) 对象
