---
title: 错误报告
---

# 错误报告

[MODES: framework,data]

<br/>
<br/>

React Router 捕获路由模块中的错误并将它们发送到[错误边界](./error-boundary)，以防止错误发生时出现空白页面。然而，`ErrorBoundary` 不足以用于记录和报告错误。

## 服务器错误

[modes: framework]

要在服务器上访问这些捕获的错误，请使用服务器入口模块的 `handleError` 导出。

### 1. 显示服务器入口

如果你在应用目录中没有看到 [`entry.server.tsx`][entryserver]，说明你正在使用默认入口。使用此 CLI 命令显示它：

```shellscript nonumber
react-router reveal entry.server
```

### 2. 导出你的错误处理器

每当 React Router 在服务器上捕获应用中的错误时，都会调用此函数。

```tsx filename=entry.server.tsx
import { type HandleErrorFunction } from "react-router";

export const handleError: HandleErrorFunction = (
  error,
  { request },
) => {
  // React Router 可能会中止一些被中断的请求，不要记录这些
  if (!request.signal.aborted) {
    myReportError(error);

    // 确保仍然记录错误以便你可以看到它
    console.error(error);
  }
};
```

另请参阅：

- [`handleError`][handleError]

## 客户端错误

要在客户端访问这些捕获的错误，请在你的 [`HydratedRouter`][hydratedrouter] 或 [`RouterProvider`][routerprovider] 组件上使用 `onError` prop。

### 框架模式

[modes: framework]

#### 1. 显示客户端入口

如果你在应用目录中没有看到 [`entry.client.tsx`][entryclient]，说明你正在使用默认入口。使用此 CLI 命令显示它：

```shellscript nonumber
react-router reveal entry.client
```

#### 2. 添加你的错误处理器

每当 React Router 在客户端捕获应用中的错误时，都会调用此函数。

```tsx filename=entry.client.tsx
import { type ClientOnErrorFunction } from "react-router";

const onError: ClientOnErrorFunction = (
  error,
  { location, params, unstable_pattern, errorInfo },
) => {
  myReportError(error, location, errorInfo);

  // 确保仍然记录错误以便你可以看到它
  console.error(error, errorInfo);
};

startTransition(() => {
  hydrateRoot(
    document,
    <StrictMode>
      <HydratedRouter onError={onError} />
    </StrictMode>,
  );
});
```

另请参阅：

- [`<HydratedRouter onError>`][hydratedrouter-onerror]

### 数据模式

[modes: data]

每当 React Router 在客户端捕获应用中的错误时，都会调用此函数。

```tsx
import { type ClientOnErrorFunction } from "react-router";

const onError: ClientOnErrorFunction = (
  error,
  { location, params, unstable_pattern, errorInfo },
) => {
  myReportError(error, location, errorInfo);

  // 确保仍然记录错误以便你可以看到它
  console.error(error, errorInfo);
};

function App() {
  return <RouterProvider onError={onError} />;
}
```

另请参阅：

- [`<RouterProvider onError>`][routerprovider-onerror]

[entryserver]: ../api/framework-conventions/entry.server.tsx
[handleError]: ../api/framework-conventions/entry.server.tsx#handleerror
[entryclient]: ../api/framework-conventions/entry.client.tsx
[hydratedrouter]: ../api/framework-routers/HydratedRouter
[routerprovider]: ../api/data-routers/RouterProvider
[hydratedrouter-onerror]: ../api/framework-routers/HydratedRouter#onError
[routerprovider-onerror]: ../api/data-routers/RouterProvider#onError
