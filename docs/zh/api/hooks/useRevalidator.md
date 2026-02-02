---
title: useRevalidator
---

# useRevalidator

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useRevalidator.html)

出于正常数据变更之外的原因重新验证页面上的数据，例如 [`Window` 焦点](https://developer.mozilla.org/en-US/docs/Web/API/Window/focus_event)或定时轮询。

请注意，页面数据在 action 之后已经自动重新验证。如果你发现自己在响应用户交互时将其用于数据的正常 CRUD 操作，你可能没有充分利用其他自动执行此操作的 API，如 [`useFetcher`](../hooks/useFetcher)、[`Form`](../components/Form)、[`useSubmit`](../hooks/useSubmit)。

```tsx
import { useRevalidator } from "react-router";

function WindowFocusRevalidator() {
  const revalidator = useRevalidator();

  useFakeWindowFocus(() => {
    revalidator.revalidate();
  });

  return (
    <div hidden={revalidator.state === "idle"}>
      正在重新验证...
    </div>
  );
}
```

## 签名

```tsx
function useRevalidator(): {
  revalidate: () => Promise<void>;
  state: DataRouter["state"]["revalidation"];
};
```

## 返回值

一个包含 `revalidate` 函数和当前重新验证 `state` 的对象
