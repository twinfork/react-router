---
title: useOutletContext
---

# useOutletContext

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useOutletContext.html)

返回父路由的 [`<Outlet context>`](../components/Outlet)。

通常父路由管理状态或其他你想与子路由共享的值。如果你愿意，可以创建自己的[上下文提供者](https://react.dev/learn/passing-data-deeply-with-context)，但这是一种非常常见的情况，它已内置到 [`<Outlet>`](../components/Outlet) 中。

```tsx
// 父路由
function Parent() {
  const [count, setCount] = React.useState(0);
  return <Outlet context={[count, setCount]} />;
}
```

```tsx
// 子路由
import { useOutletContext } from "react-router";

function Child() {
  const [count, setCount] = useOutletContext();
  const increment = () => setCount((c) => c + 1);
  return <button onClick={increment}>{count}</button>;
}
```

如果你使用 TypeScript，我们建议父组件提供一个自定义 Hook 来访问上下文值。这使得消费者更容易获得良好的类型、控制消费者，并知道谁在消费上下文值。

这是一个更实际的示例：

```tsx filename=src/routes/dashboard.tsx lines=[14,20]
import { useState } from "react";
import { Outlet, useOutletContext } from "react-router";

import type { User } from "./types";

type ContextType = { user: User | null };

export default function Dashboard() {
  const [user, setUser] = useState<User | null>(null);

  return (
    <div>
      <h1>Dashboard</h1>
      <Outlet context={{ user } satisfies ContextType} />
    </div>
  );
}

export function useUser() {
  return useOutletContext<ContextType>();
}
```

```tsx filename=src/routes/dashboard/messages.tsx lines=[1,4]
import { useUser } from "../dashboard";

export default function DashboardMessages() {
  const { user } = useUser();
  return (
    <div>
      <h2>Messages</h2>
      <p>你好，{user.name}！</p>
    </div>
  );
}
```

## 签名

```tsx
function useOutletContext<Context = unknown>(): Context;
```

## 返回值

传递给父 [`Outlet`](../components/Outlet) 组件的上下文值
