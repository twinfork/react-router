---
title: isRouteErrorResponse
---

# isRouteErrorResponse

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/router/utils.ts
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.isRouteErrorResponse.html)

检查给定的错误是否是从 [`action`](../../start/framework/route-module#action) 或 [`loader`](../../start/framework/route-module#loader) 函数抛出的 4xx/5xx [`Response`](https://developer.mozilla.org/en-US/docs/Web/API/Response) 生成的 [`ErrorResponse`](https://api.reactrouter.com/v7/types/react_router.ErrorResponse.html)。

```tsx
import { isRouteErrorResponse } from "react-router";

export function ErrorBoundary({
  error,
}: Route.ErrorBoundaryProps) {
  if (isRouteErrorResponse(error)) {
    return (
      <>
        <p>
          错误：`${error.status}: ${error.statusText}`
        </p>
        <p>{error.data}</p>
      </>
    );
  }

  return (
    <p>
      错误：
      {error instanceof Error ? error.message : "未知错误"}
    </p>
  );
}
```

## 签名

```tsx
function isRouteErrorResponse(
  error: any,
): error is ErrorResponse;
```

## 参数

### error

要检查的错误。

## 返回值

如果错误是 [`ErrorResponse`](https://api.reactrouter.com/v7/types/react_router.ErrorResponse.html)，则为 `true`，否则为 `false`。
