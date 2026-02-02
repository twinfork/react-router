---
title: RouterContextProvider
---

# RouterContextProvider

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/router/utils.ts
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/classes/react_router.RouterContextProvider.html)

提供以类型安全的方式在应用程序上下文中写入/读取值的方法。主要用于 [middleware](../../how-to/middleware)。

```tsx
import {
  createContext,
  RouterContextProvider,
} from "react-router";

const userContext = createContext<User | null>(null);
const contextProvider = new RouterContextProvider();
contextProvider.set(userContext, getUser());
//                               ^ 类型安全
const user = contextProvider.get(userContext);
//    ^ User
```
