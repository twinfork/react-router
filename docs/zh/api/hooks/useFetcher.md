---
title: useFetcher
---

# useFetcher

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useFetcher.html)

用于创建复杂、动态的用户界面，这些界面需要多个并发的数据交互而不会导致导航。

Fetcher 跟踪自己独立的状态，可用于加载数据、提交表单，以及与 [`action`](../../start/framework/route-module#action) 和 [`loader`](../../start/framework/route-module#loader) 函数进行交互。

```tsx
import { useFetcher } from "react-router"

function SomeComponent() {
  let fetcher = useFetcher()

  // fetcher 上可用的状态
  fetcher.state // "idle" | "loading" | "submitting"
  fetcher.data // 从 action 或 loader 返回的数据

  // 渲染表单
  <fetcher.Form method="post" />

  // 加载数据
  fetcher.load("/some/route")

  // 提交数据
  fetcher.submit(someFormRef, { method: "post" })
  fetcher.submit(someData, {
    method: "post",
    encType: "application/json"
  })

  // 重置 fetcher
  fetcher.reset()
}
```

## 签名

```tsx
function useFetcher<T = any>({
  key,
}: {
  key?: string;
} = ): FetcherWithComponents<SerializeFrom<T>> {}
```

## 参数

### options.key

用于标识 fetcher 的唯一键。

默认情况下，`useFetcher` 会生成一个作用域限定在该组件的唯一 fetcher。如果你想使用自己的键来标识 fetcher，以便可以从应用的其他地方访问它，可以使用 `key` 选项：

```tsx
function SomeComp() {
  let fetcher = useFetcher({ key: "my-key" });
  // ...
}

// 在其他地方
function AnotherComp() {
  // 这将是同一个 fetcher，在整个应用中共享状态
  let fetcher = useFetcher({ key: "my-key" });
  // ...
}
```

## 返回值

一个 [`FetcherWithComponents`](https://api.reactrouter.com/v7/types/react_router.FetcherWithComponents.html) 对象，包含 fetcher 的状态、数据以及用于提交表单和加载数据的组件。
