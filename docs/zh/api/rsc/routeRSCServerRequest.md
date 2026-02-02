---
title: routeRSCServerRequest
unstable: true
---

# unstable_routeRSCServerRequest

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/rsc/server.ssr.tsx
-->

[MODES: data]

<br />
<br />

<docs-warning>此 API 是实验性的，可能会在次要版本/补丁版本中发生破坏性更改。请谨慎使用，并**非常**密切关注发布说明中的相关更改。</docs-warning>

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.unstable_routeRSCServerRequest.html)

将传入的 [`Request`](https://developer.mozilla.org/en-US/docs/Web/API/Request) 路由到 [RSC](https://react.dev/reference/rsc/server-components) 服务器，并适当地代理服务器响应以处理数据/资源请求，或为文档请求渲染为 HTML。

```tsx
import { createFromReadableStream } from "@vitejs/plugin-rsc/ssr";
import * as ReactDomServer from "react-dom/server.edge";
import {
  unstable_RSCStaticRouter as RSCStaticRouter,
  unstable_routeRSCServerRequest as routeRSCServerRequest,
} from "react-router";

routeRSCServerRequest({
  request,
  serverResponse,
  createFromReadableStream,
  async renderHTML(getPayload) {
    const payload = getPayload();

    return await renderHTMLToReadableStream(
      <RSCStaticRouter getPayload={getPayload} />,
      {
        bootstrapScriptContent,
        formState: await payload.formState,
      },
    );
  },
});
```

## 签名

```tsx
async function routeRSCServerRequest({
  request,
  serverResponse,
  createFromReadableStream,
  renderHTML,
  hydrate = true,
}: {
  request: Request;
  serverResponse: Response;
  createFromReadableStream: SSRCreateFromReadableStreamFunction;
  renderHTML: (
    getPayload: () => DecodedPayload,
    options: {
      onError(error: unknown): string | undefined;
      onHeaders(headers: Headers): void;
    },
  ) =>
    | ReadableStream<Uint8Array>
    | Promise<ReadableStream<Uint8Array>>;
  hydrate?: boolean;
}): Promise<Response>;
```

## 参数

### opts.createFromReadableStream

您的 `react-server-dom-xyz/client` 的 `createFromReadableStream` 函数，用于解码来自服务器的负载。

### opts.serverResponse

由 [RSC](https://react.dev/reference/rsc/server-components) 处理器生成的包含序列化的 [`unstable_RSCPayload`](https://api.reactrouter.com/v7/types/react_router.unstable_RSCPayload.html) 的 Response 或部分响应。

### opts.hydrate

是否使用 RSC 负载水合服务器响应。默认为 `true`。

### opts.renderHTML

一个将 [`unstable_RSCPayload`](https://api.reactrouter.com/v7/types/react_router.unstable_RSCPayload.html) 渲染为 HTML 的函数，通常使用 [`<RSCStaticRouter>`](../rsc/RSCStaticRouter)。

### opts.request

要路由的请求。

## 返回值

一个 [`Response`](https://developer.mozilla.org/en-US/docs/Web/API/Response)，对于数据请求包含 [RSC](https://react.dev/reference/rsc/server-components) 负载，或对于文档请求渲染 HTML。
