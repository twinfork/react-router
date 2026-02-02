---
title: createCallServer
unstable: true
---

# unstable_createCallServer

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/rsc/browser.tsx
-->

[MODES: data]

<br />
<br />

<docs-warning>此 API 是实验性的，可能会在次要版本/补丁版本中发生破坏性更改。请谨慎使用，并**非常**密切关注发布说明中的相关更改。</docs-warning>

## 概述

为 React Router 创建一个 React `callServer` 实现。

```tsx
import {
  createFromReadableStream,
  createTemporaryReferenceSet,
  encodeReply,
  setServerCallback,
} from "@vitejs/plugin-rsc/browser";
import { unstable_createCallServer as createCallServer } from "react-router";

setServerCallback(
  createCallServer({
    createFromReadableStream,
    createTemporaryReferenceSet,
    encodeReply,
  }),
);
```

## 签名

```tsx
function createCallServer({
  createFromReadableStream,
  createTemporaryReferenceSet,
  encodeReply,
  fetch: fetchImplementation = fetch,
}: {
  createFromReadableStream: BrowserCreateFromReadableStreamFunction;
  createTemporaryReferenceSet: () => unknown;
  encodeReply: EncodeReplyFunction;
  fetch?: (request: Request) => Promise<Response>;
});
```

## 参数

### opts.createFromReadableStream

您的 `react-server-dom-xyz/client` 的 `createFromReadableStream`。用于解码来自服务器的负载。

### opts.createTemporaryReferenceSet

一个为 [RSC](https://react.dev/reference/rsc/server-components) 负载创建临时引用集的函数。

### opts.encodeReply

您的 `react-server-dom-xyz/client` 的 `encodeReply`。在向服务器发送负载时使用。

### opts.fetch

可选的 [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) 实现。默认为全局 [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/fetch)。

## 返回值

一个可用于调用服务器操作的函数。
