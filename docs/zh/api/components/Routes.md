---
title: Routes
---

# Routes

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/components.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.Routes.html)

渲染最匹配当前位置的 [`<Route>`](../components/Route) 分支。请注意，这些路由不参与[数据加载](../../start/framework/route-module#loader)、[`action`](../../start/framework/route-module#action)、代码拆分或任何其他[路由模块](../../start/framework/route-module)功能。

```tsx
import { Route, Routes } from "react-router";

<Routes>
  <Route index element={<StepOne />} />
  <Route path="step-2" element={<StepTwo />} />
  <Route path="step-3" element={<StepThree />} />
</Routes>;
```

## 签名

```tsx
function Routes({
  children,
  location,
}: RoutesProps): React.ReactElement | null;
```

## 属性

### children

嵌套的 [`Route`](../components/Route) 元素

### location

要匹配的 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html)。默认为当前位置。
