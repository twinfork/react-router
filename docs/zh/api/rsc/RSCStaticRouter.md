---
title: RSCStaticRouter
unstable: true
---

# unstable_RSCStaticRouter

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

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.unstable_RSCStaticRouter.html)

将 [`unstable_RSCPayload`](https://api.reactrouter.com/v7/types/react_router.unstable_RSCPayload.html) 预渲染为 HTML。通常在 [`unstable_routeRSCServerRequest`](../rsc/routeRSCServerRequest) 的 `renderHTML` 回调中使用。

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
function RSCStaticRouter({
  getPayload,
}: RSCStaticRouterProps);
```

## 属性

### getPayload

一个开始解码 [`unstable_RSCPayload`](https://api.reactrouter.com/v7/types/react_router.unstable_RSCPayload.html) 的函数。通常从 [`unstable_routeRSCServerRequest`](../rsc/routeRSCServerRequest) 的 `renderHTML` 传递。
