---
title: RSCHydratedRouter
unstable: true
---

# unstable_RSCHydratedRouter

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

在浏览器中水合服务器渲染的 [`unstable_RSCPayload`](https://api.reactrouter.com/v7/types/react_router.unstable_RSCPayload.html)。

```tsx
import { startTransition, StrictMode } from "react";
import { hydrateRoot } from "react-dom/client";
import {
  unstable_getRSCStream as getRSCStream,
  unstable_RSCHydratedRouter as RSCHydratedRouter,
} from "react-router";
import type { unstable_RSCPayload as RSCPayload } from "react-router";

createFromReadableStream(getRSCStream()).then((payload) =>
  startTransition(async () => {
    hydrateRoot(
      document,
      <StrictMode>
        <RSCHydratedRouter
          createFromReadableStream={
            createFromReadableStream
          }
          payload={payload}
        />
      </StrictMode>,
      { formState: await getFormState(payload) },
    );
  }),
);
```

## 签名

```tsx
function RSCHydratedRouter({
  createFromReadableStream,
  fetch: fetchImplementation = fetch,
  payload,
  routeDiscovery = "eager",
  getContext,
}: RSCHydratedRouterProps);
```

## 属性

### createFromReadableStream

您的 `react-server-dom-xyz/client` 的 `createFromReadableStream` 函数，用于解码来自服务器的负载。

### fetch

可选的 fetch 实现。默认为全局 [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/fetch)。

### getContext

一个返回 [`RouterContextProvider`](../utils/RouterContextProvider) 实例的函数，该实例作为 `context` 参数提供给客户端 [`action`](../../start/data/route-object#action)、[`loader`](../../start/data/route-object#loader) 和 [middleware](../../how-to/middleware)。此函数在每次导航或 fetcher 调用时被调用以生成一个新的 `context` 实例。

### payload

要水合的已解码的 [`unstable_RSCPayload`](https://api.reactrouter.com/v7/types/react_router.unstable_RSCPayload.html)。

### routeDiscovery

`"eager"` 或 `"lazy"` - 确定链接是急切发现还是延迟到点击时发现。
