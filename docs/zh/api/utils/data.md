---
title: data
---

# data

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/router/utils.ts
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.data.html)

创建包含 `headers`/`status` 的"响应"，而无需强制序列化为实际的 [`Response`](https://developer.mozilla.org/en-US/docs/Web/API/Response)

```tsx
import { data } from "react-router";

export async function action({ request }: Route.ActionArgs) {
  let formData = await request.formData();
  let item = await createItem(formData);
  return data(item, {
    headers: { "X-Custom-Header": "value" }
    status: 201,
  });
}
```

## 签名

```tsx
function data<D>(data: D, init?: number | ResponseInit);
```

## 参数

### data

要包含在响应中的数据。

### init

要包含在响应中的状态码或 `ResponseInit` 对象。

## 返回值

包含数据和响应初始化的 `DataWithResponseInit` 实例。
