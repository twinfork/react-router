---
title: matchRSCServerRequest
unstable: true
---

# unstable_matchRSCServerRequest

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/rsc/server.rsc.ts
-->

[MODES: data]

<br />
<br />

<docs-warning>此 API 是实验性的，可能会在次要版本/补丁版本中发生破坏性更改。请谨慎使用，并**非常**密切关注发布说明中的相关更改。</docs-warning>

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/variables/react_router.unstable_matchRSCServerRequest.html)

将给定的路由与 [`Request`](https://developer.mozilla.org/en-US/docs/Web/API/Request) 匹配，并返回一个编码了 [`unstable_RSCPayload`](https://api.reactrouter.com/v7/types/react_router.unstable_RSCPayload.html) 的 [RSC](https://react.dev/reference/rsc/server-components) [`Response`](https://developer.mozilla.org/en-US/docs/Web/API/Response)，供启用了 [RSC](https://react.dev/reference/rsc/server-components) 的客户端路由器使用。

```tsx
import {
  createTemporaryReferenceSet,
  decodeAction,
  decodeReply,
  loadServerAction,
  renderToReadableStream,
} from "@vitejs/plugin-rsc/rsc";
import { unstable_matchRSCServerRequest as matchRSCServerRequest } from "react-router";

matchRSCServerRequest({
  createTemporaryReferenceSet,
  decodeAction,
  decodeFormState,
  decodeReply,
  loadServerAction,
  request,
  routes: routes(),
  generateResponse(match) {
    return new Response(
      renderToReadableStream(match.payload),
      {
        status: match.statusCode,
        headers: match.headers,
      },
    );
  },
});
```

## 签名

```tsx
async function matchRSCServerRequest({
  createTemporaryReferenceSet,
  basename,
  decodeReply,
  requestContext,
  loadServerAction,
  decodeAction,
  decodeFormState,
  onError,
  request,
  routes,
  generateResponse,
}: {
  createTemporaryReferenceSet: () => unknown;
  basename?: string;
  decodeReply?: DecodeReplyFunction;
  decodeAction?: DecodeActionFunction;
  decodeFormState?: DecodeFormStateFunction;
  requestContext?: RouterContextProvider;
  loadServerAction?: LoadServerActionFunction;
  onError?: (error: unknown) => void;
  request: Request;
  routes: RSCRouteConfigEntry[];
  generateResponse: (
    match: RSCMatch,
    {
      onError,
      temporaryReferences,
    }: {
      onError(error: unknown): string | undefined;
      temporaryReferences: unknown;
    },
  ) => Response;
}): Promise<Response>;
```

## 参数

### opts.basename

匹配请求时使用的基础路径。

### opts.createTemporaryReferenceSet

一个为请求返回临时引用集的函数，用于跟踪 [RSC](https://react.dev/reference/rsc/server-components) 流中的临时引用。

### opts.decodeAction

您的 `react-server-dom-xyz/server` 的 `decodeAction` 函数，负责加载服务器操作。

### opts.decodeFormState

一个负责使用您的 `react-server-dom-xyz/server` 的 `decodeFormState` 为使用 React 的 [`useActionState`](https://react.dev/reference/react/useActionState) 的渐进增强表单解码表单状态的函数。

### opts.decodeReply

您的 `react-server-dom-xyz/server` 的 `decodeReply` 函数，用于解码服务器函数的参数并将它们绑定到实现以供路由器调用。

### opts.generateResponse

一个负责使用您的 `renderToReadableStream` 生成编码了 [`unstable_RSCPayload`](https://api.reactrouter.com/v7/types/react_router.unstable_RSCPayload.html) 的 [`Response`](https://developer.mozilla.org/en-US/docs/Web/API/Response) 的函数。

### opts.loadServerAction

您的 `react-server-dom-xyz/server` 的 `loadServerAction` 函数，用于通过 ID 加载服务器操作。

### opts.onError

一个可选的错误处理器，将在请求处理期间发生任何错误时被调用。

### opts.request

要匹配的 [`Request`](https://developer.mozilla.org/en-US/docs/Web/API/Request)。

### opts.requestContext

一个应该为每个请求创建的 [`RouterContextProvider`](../utils/RouterContextProvider) 实例，将传递给 [`action`](../../start/data/route-object#action)、[`loader`](../../start/data/route-object#loader) 和 [middleware](../../how-to/middleware)。

### opts.routes

您的[路由定义](https://api.reactrouter.com/v7/types/react_router.unstable_RSCRouteConfigEntry.html)。

## 返回值

一个包含用于水合的 [RSC](https://react.dev/reference/rsc/server-components) 数据的 [`Response`](https://developer.mozilla.org/en-US/docs/Web/API/Response)。
