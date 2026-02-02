---
title: useSubmit
---

# useSubmit

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useSubmit.html)

[`<Form>`](../components/Form) 的命令式版本，允许你从代码而不是用户交互提交表单。

```tsx
import { useSubmit } from "react-router";

function SomeComponent() {
  const submit = useSubmit();
  return (
    <Form
      onChange={(event) => submit(event.currentTarget)}
    />
  );
}
```

## 签名

```tsx
function useSubmit(): SubmitFunction;
```

## 返回值

可以调用以命令式提交 [`Form`](../components/Form) 的函数。
