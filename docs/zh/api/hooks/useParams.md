---
title: useParams
---

# useParams

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useParams.html)

返回当前 URL 中由路由匹配的动态参数的键/值对对象。子路由继承其父路由的所有参数。

假设路由模式 `/posts/:postId` 被 `/posts/123` 匹配，那么 `params.postId` 将是 `"123"`。

```tsx
import { useParams } from "react-router";

function SomeComponent() {
  let params = useParams();
  params.postId;
}
```

## 签名

```tsx
function useParams<
  ParamsOrKey extends
    | string
    | Record<string, string | undefined> = string,
>(): Readonly<
  [ParamsOrKey] extends [string]
    ? Params<ParamsOrKey>
    : Partial<ParamsOrKey>
>;
```

## 返回值

包含动态路由参数的对象

## 示例

### 基本用法

```tsx
import { useParams } from "react-router";

// 给定这样的路由：
<Route path="/posts/:postId" element={<Post />} />;

// 或数据路由：
createBrowserRouter([
  {
    path: "/posts/:postId",
    component: Post,
  },
]);

// 或在 routes.ts 中
route("/posts/:postId", "routes/post.tsx");
```

在组件中访问参数：

```tsx
import { useParams } from "react-router";

export default function Post() {
  let params = useParams();
  return <h1>文章：{params.postId}</h1>;
}
```

### 多个参数

模式可以有多个参数：

```tsx
"/posts/:postId/comments/:commentId";
```

所有参数都将在 params 对象中可用：

```tsx
import { useParams } from "react-router";

export default function Post() {
  let params = useParams();
  return (
    <h1>
      文章：{params.postId}，评论：{params.commentId}
    </h1>
  );
}
```

### 捕获所有参数

捕获所有参数用 `*` 定义：

```tsx
"/files/*";
```

匹配的值将在 params 对象中以如下方式可用：

```tsx
import { useParams } from "react-router";

export default function File() {
  let params = useParams();
  let catchall = params["*"];
  // ...
}
```

您可以解构捕获所有参数：

```tsx
export default function File() {
  let { "*": catchall } = useParams();
  console.log(catchall);
}
```
