---
title: useFormAction
---

# useFormAction

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useFormAction.html)

将 URL 解析为组件层次结构中最近的路由，而不是应用的当前 URL。

这在内部被 [`Form`](../components/Form) 用于将 `action` 解析为最近的路由，但也可以通用使用。

```tsx
import { useFormAction } from "react-router";

function SomeComponent() {
  // 最近的路由 URL
  let action = useFormAction();

  // 最近的路由 URL + "destroy"
  let destroyAction = useFormAction("destroy");
}
```

## 签名

```tsx
function useFormAction(
  action?: string,
  {
    relative,
  }: {
    relative?: RelativeRoutingType;
  } = ,
): string {}
```

## 参数

### action

要附加到最近路由 URL 的 action。默认为最近的路由 URL。

### options.relative

解析 action 时使用的相对路由类型。默认为 `"route"`。

## 返回值

解析后的 action URL。
