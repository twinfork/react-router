---
title: Outlet
---

# Outlet

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/components.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.Outlet.html)

渲染父路由的匹配子路由，如果没有子路由匹配则不渲染任何内容。

```tsx
import { Outlet } from "react-router";

export default function SomeParent() {
  return (
    <div>
      <h1>父内容</h1>
      <Outlet />
    </div>
  );
}
```

## 签名

```tsx
function Outlet(
  props: OutletProps,
): React.ReactElement | null;
```

## 属性

### context

为 outlet 下方的元素树提供上下文值。当父路由需要向子路由提供值时使用。

```tsx
<Outlet context={myContextValue} />
```

使用 [`useOutletContext`](../hooks/useOutletContext) 访问上下文。
