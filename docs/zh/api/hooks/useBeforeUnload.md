---
title: useBeforeUnload
---

# useBeforeUnload

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useBeforeUnload.html)

设置一个回调函数，在 [Window 的 `beforeunload` 事件](https://developer.mozilla.org/en-US/docs/Web/API/Window/beforeunload_event) 触发时执行。

## 签名

```tsx
function useBeforeUnload(
  callback: (event: BeforeUnloadEvent) => any,
  options?: {
    capture?: boolean;
  },
): void;
```

## 参数

### callback

当 [`beforeunload` 事件](https://developer.mozilla.org/en-US/docs/Web/API/Window/beforeunload_event) 触发时要调用的回调函数。

### options.capture

如果为 `true`，事件将在捕获阶段被捕获。默认为 `false`。

## 返回值

无返回值。
