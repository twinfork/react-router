---
title: entry.server.tsx
order: 5
---

# entry.server.tsx

[MODES: framework]

## 概述

此文件是服务器端入口点，控制 React Router 应用程序如何在服务器上生成 HTTP 响应。

此模块应使用 [`<ServerRouter>`][serverrouter] 元素以及当前请求的 `context` 和 `url` 来渲染当前页面的标记。一旦浏览器中加载 JavaScript，此标记将（可选地）使用[客户端入口模块][client-entry]重新水合。

<docs-info>如果你在 Node 上运行，此文件是可选的。如果不存在，将使用[默认实现][node-streaming-entry-server]。
<br/>
<br/>
如果你使用其他运行时（即 Cloudflare），则需要包含此文件。你可以在[模板仓库][templates-repo]中找到示例实现。</docs-info>

## 生成 `entry.server.tsx`

在 Node 中运行时，React Router 将为你处理生成 HTTP 响应。你可以使用以下命令显示默认的入口服务器文件：

```shellscript nonumber
npx react-router reveal
```

## 导出

### `default`

此模块的 `default` 导出是一个函数，允许你创建响应，包括 HTTP 状态、标头和 HTML，让你完全控制标记的生成和发送到客户端的方式。

```tsx filename=app/entry.server.tsx
import { PassThrough } from "node:stream";
import type { EntryContext } from "react-router";
import { createReadableStreamFromReadable } from "@react-router/node";
import { ServerRouter } from "react-router";
import { renderToPipeableStream } from "react-dom/server";

export default function handleRequest(
  request: Request,
  responseStatusCode: number,
  responseHeaders: Headers,
  routerContext: EntryContext,
) {
  return new Promise((resolve, reject) => {
    const { pipe, abort } = renderToPipeableStream(
      <ServerRouter
        context={routerContext}
        url={request.url}
      />,
      {
        onShellReady() {
          responseHeaders.set("Content-Type", "text/html");

          const body = new PassThrough();
          const stream =
            createReadableStreamFromReadable(body);

          resolve(
            new Response(stream, {
              headers: responseHeaders,
              status: responseStatusCode,
            }),
          );

          pipe(body);
        },
        onShellError(error: unknown) {
          reject(error);
        },
      },
    );
  });
}
```

### `streamTimeout`

如果你正在[流式传输][streaming]响应，可以导出一个可选的 `streamTimeout` 值（以毫秒为单位），它将控制服务器在拒绝未完成的 promise 并关闭流之前等待流式 promise 解决的时间。

建议将此值与中止 React 渲染器的超时解耦。你应该始终将 React 渲染超时设置为更高的值，以便它有时间流式传输来自 `streamTimeout` 的底层拒绝。

```tsx lines=[1-2,13-15]
// 10 秒后拒绝处理函数中的所有待处理 promise
export const streamTimeout = 10000;

export default function handleRequest(...) {
  return new Promise((resolve, reject) => {
    // ...

    const { pipe, abort } = renderToPipeableStream(
      <ServerRouter context={routerContext} url={request.url} />,
      { /* ... */ }
    );

    // 11 秒后中止流式渲染传递，以允许刷新被拒绝的边界
    setTimeout(abort, streamTimeout + 1000);
  });
}
```

### `handleDataRequest`

你可以导出一个可选的 `handleDataRequest` 函数，它将允许你修改数据请求的响应。这些是不渲染 HTML 的请求，而是在客户端水合发生后将 `loader` 和 `action` 数据返回给浏览器。

```tsx
export function handleDataRequest(
  response: Response,
  {
    request,
    params,
    context,
  }: LoaderFunctionArgs | ActionFunctionArgs,
) {
  response.headers.set("X-Custom-Header", "value");
  return response;
}
```

### `handleError`

默认情况下，React Router 会将遇到的服务器端错误记录到控制台。如果你想对日志记录有更多控制，或者想将这些错误报告给外部服务，那么你可以导出一个可选的 `handleError` 函数，它将给你控制权（并将禁用内置错误日志记录）。

```tsx
export function handleError(
  error: unknown,
  {
    request,
    params,
    context,
  }: LoaderFunctionArgs | ActionFunctionArgs,
) {
  if (!request.signal.aborted) {
    sendErrorToErrorReportingService(error);
    console.error(formatErrorForJsonLogging(error));
  }
}
```

_请注意，你通常希望避免在请求被中止时记录日志，因为 React Router 的取消和竞态条件处理可能会导致大量请求被中止。_

**流式渲染错误**

当你通过 [`renderToPipeableStream`][rendertopipeablestream] 或 [`renderToReadableStream`][rendertoreadablestream] 流式传输 HTML 响应时，你自己的 `handleError` 实现只会处理初始外壳渲染期间遇到的错误。如果你在后续流式渲染期间遇到渲染错误，你需要手动处理这些错误，因为 React Router 服务器此时已经发送了响应。

对于 `renderToPipeableStream`，你可以在 `onError` 回调函数中处理这些错误。你需要在 `onShellReady` 中切换一个布尔值，以便知道错误是外壳渲染错误（可以忽略）还是异步错误。

有关示例，请参考 Node 的默认 [`entry.server.tsx`][node-streaming-entry-server]。

**抛出的响应**

请注意，这不会处理从 `loader`/`action` 函数抛出的 `Response` 实例。此处理程序的目的是查找代码中导致意外抛出错误的错误。如果你正在检测场景并在 `loader`/`action` 中抛出 401/404/等 `Response`，那么这是由你的代码处理的预期流程。如果你还希望记录或将这些发送到外部服务，应该在抛出响应时完成。

[client-entry]: ./entry.client.tsx
[serverrouter]: ../framework-routers/ServerRouter
[streaming]: ../../how-to/suspense
[rendertopipeablestream]: https://react.dev/reference/react-dom/server/renderToPipeableStream
[rendertoreadablestream]: https://react.dev/reference/react-dom/server/renderToReadableStream
[node-streaming-entry-server]: https://github.com/remix-run/react-router/blob/dev/packages/react-router-dev/config/defaults/entry.server.node.tsx
[templates-repo]: https://github.com/remix-run/react-router-templates
