---
title: createRoutesFromElements
---

# createRoutesFromElements

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/components.tsx
-->

[MODES: data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.createRoutesFromElements.html)

从 JSX 元素而不是对象数组创建路由对象。

```tsx
const routes = createRoutesFromElements(
  <>
    <Route index loader={step1Loader} Component={StepOne} />
    <Route
      path="step-2"
      loader={step2Loader}
      Component={StepTwo}
    />
    <Route
      path="step-3"
      loader={step3Loader}
      Component={StepThree}
    />
  </>,
);

const router = createBrowserRouter(routes);

function App() {
  return <RouterProvider router={router} />;
}
```

## 参数

### children

要转换为路由配置的 React children

### parentPath

父路由的路径，用于生成唯一 ID。这用于内部递归，不打算由应用程序开发人员使用。

## 返回值

可与 [`DataRouter`](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html) 一起使用的 [`RouteObject`](https://api.reactrouter.com/v7/types/react_router.RouteObject.html) 数组
