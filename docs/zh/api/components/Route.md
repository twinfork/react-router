---
title: Route
---

# Route

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/components.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.Route.html)

配置当模式匹配当前位置时要渲染的元素。它必须在 [`Routes`](../components/Routes) 元素内渲染。请注意，这些路由不参与数据加载、action、代码拆分或任何其他路由模块功能。

```tsx
// 通常在声明式路由器中使用
function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route index element={<StepOne />} />
        <Route path="step-2" element={<StepTwo />} />
        <Route path="step-3" element={<StepThree />} />
      </Routes>
    </BrowserRouter>
  );
}

// 但如果您喜欢 JSX 表示法，也可以与数据路由器一起使用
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

## 签名

```tsx
function Route(
  props: RouteProps,
): React.ReactElement | null;
```

## 属性

### action

路由 action。参见 [`action`](../../start/data/route-object#action)。

### caseSensitive

路径是否应区分大小写。默认为 `false`。

### Component

当此路由匹配时要渲染的 React 组件。与 `element` 互斥。

### children

子 Route 组件

### element

当此 Route 匹配时要渲染的 React 元素。与 `Component` 互斥。

### ErrorBoundary

如果在此路由发生错误时要渲染的 React 组件。与 `errorElement` 互斥。

### errorElement

如果在此路由发生错误时要渲染的 React 元素。与 `ErrorBoundary` 互斥。

### handle

路由句柄。

### HydrateFallback

当此路由器正在加载数据时要渲染的 React 组件。与 `hydrateFallbackElement` 互斥。

### hydrateFallbackElement

当此路由器正在加载数据时要渲染的 React 元素。与 `HydrateFallback` 互斥。

### id

此路由的唯一标识符（用于 [`DataRouter`](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html)）

### index

这是否是索引路由。

### lazy

返回解析为路由对象的 promise 的函数。用于代码拆分路由。参见 [`lazy`](../../start/data/route-object#lazy)。

### loader

路由加载器。参见 [`loader`](../../start/data/route-object#loader)。

### path

要匹配的路径模式。如果未指定或为空，则这将成为布局路由。

### shouldRevalidate

路由 shouldRevalidate 函数。参见 [`shouldRevalidate`](../../start/data/route-object#shouldRevalidate)。
