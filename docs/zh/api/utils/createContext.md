---
title: createContext
---

# createContext

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/router/utils.ts
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.createContext.html)

创建一个类型安全的 [`RouterContext`](https://api.reactrouter.com/v7/interfaces/react_router.RouterContext.html) 对象，可用于在 [`action`](../../start/framework/route-module#action)、[`loader`](../../start/framework/route-module#loader) 和 [middleware](../../how-to/middleware) 中存储和检索任意值。类似于 React 的 [`createContext`](https://react.dev/reference/react/createContext)，但专门为 React Router 的请求/响应生命周期设计。

如果提供了 `defaultValue`，当没有为上下文设置值时，它将从 `context.get()` 返回。否则，在没有设置值时读取此上下文将抛出错误。

```tsx filename=app/context.ts
import { createContext } from "react-router";

// 为用户数据创建上下文
export const userContext = createContext<User | null>(null);
```

```tsx filename=app/middleware/auth.ts
import { getUserFromSession } from "~/auth.server";
import { userContext } from "~/context";

export const authMiddleware = async ({
  context,
  request,
}) => {
  const user = await getUserFromSession(request);
  context.set(userContext, user);
};
```

```tsx filename=app/routes/profile.tsx
import { userContext } from "~/context";

export async function loader({
  context,
}: Route.LoaderArgs) {
  const user = context.get(userContext);

  if (!user) {
    throw new Response("未授权", { status: 401 });
  }

  return { user };
}
```

## 签名

```tsx
function createContext<T>(
  defaultValue?: T,
): RouterContext<T>;
```

## 参数

### defaultValue

上下文的可选默认值。如果没有为此上下文设置值，将返回此值。

## 返回值

一个 [`RouterContext`](https://api.reactrouter.com/v7/interfaces/react_router.RouterContext.html) 对象，可在 [`action`](../../start/framework/route-module#action)、[`loader`](../../start/framework/route-module#loader) 和 [middleware](../../how-to/middleware) 中与 `context.get()` 和 `context.set()` 一起使用。
