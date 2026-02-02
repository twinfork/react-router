---
title: useActionData
---

# useActionData

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useActionData.html)

返回最近一次 `POST` 导航表单提交的 [`action`](../../start/framework/route-module#action) 数据，如果没有则返回 `undefined`。

```tsx
import { Form, useActionData } from "react-router";

export async function action({ request }) {
  const body = await request.formData();
  const name = body.get("visitorsName");
  return { message: `你好，${name}` };
}

export default function Invoices() {
  const data = useActionData();
  return (
    <Form method="post">
      <input type="text" name="visitorsName" />
      {data ? data.message : "等待中..."}
    </Form>
  );
}
```

## 签名

```tsx
function useActionData<T = any>():
  | SerializeFrom<T>
  | undefined;
```

## 返回值

从路由的 [`action`](../../start/framework/route-module#action) 函数返回的数据，如果没有调用 [`action`](../../start/framework/route-module#action) 则返回 `undefined`
