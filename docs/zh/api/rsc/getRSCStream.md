---
title: getRSCStream
unstable: true
---

# unstable_getRSCStream

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/rsc/html-stream/browser.ts
-->

[MODES: data]

<br />
<br />

<docs-warning>此 API 是实验性的，可能会在次要版本/补丁版本中发生破坏性更改。请谨慎使用，并**非常**密切关注发布说明中的相关更改。</docs-warning>

## 概述

获取用于水合的预渲染 [RSC](https://react.dev/reference/rsc/server-components) 流。通常直接传递给您的 `react-server-dom-xyz/client` 的 `createFromReadableStream`。

```tsx
import { startTransition, StrictMode } from "react";
import { hydrateRoot } from "react-dom/client";
import {
  unstable_getRSCStream as getRSCStream,
  unstable_RSCHydratedRouter as RSCHydratedRouter,
} from "react-router";
import type { unstable_RSCPayload as RSCPayload } from "react-router";

createFromReadableStream(getRSCStream()).then(
  (payload: RSCServerPayload) => {
    startTransition(async () => {
      hydrateRoot(
        document,
        <StrictMode>
          <RSCHydratedRouter {...props} />
        </StrictMode>,
        {
          // 选项
        },
      );
    });
  },
);
```

## 签名

```tsx
function getRSCStream(): ReadableStream;
```

## 返回值

一个包含用于水合的 [RSC](https://react.dev/reference/rsc/server-components) 数据的 [`ReadableStream`](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream)。
