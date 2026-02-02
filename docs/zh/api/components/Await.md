---
title: Await
---

# Await

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/components.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.Await.html)

用于渲染 promise 值并自动处理错误。

**注意：** `<Await>` 期望在 [`<React.Suspense>`](https://react.dev/reference/react/Suspense) 内渲染

```tsx
import { Await, useLoaderData } from "react-router";

export async function loader() {
  // 未等待
  const reviews = getReviews();
  // 已等待（阻塞过渡）
  const book = await fetch("/api/book").then((res) =>
    res.json(),
  );
  return { book, reviews };
}

function Book() {
  const { book, reviews } = useLoaderData();
  return (
    <div>
      <h1>{book.title}</h1>
      <p>{book.description}</p>
      <React.Suspense fallback={<ReviewsSkeleton />}>
        <Await
          resolve={reviews}
          errorElement={<div>无法加载评论 😬</div>}
          children={(resolvedReviews) => (
            <Reviews items={resolvedReviews} />
          )}
        />
      </React.Suspense>
    </div>
  );
}
```

## 签名

```tsx
function Await<Resolve>({
  children,
  errorElement,
  resolve,
}: AwaitProps<Resolve>);
```

## 属性

### children

当使用函数时，解析的值作为参数提供。

```tsx [2]
<Await resolve={reviewsPromise}>
  {(resolvedReviews) => <Reviews items={resolvedReviews} />}
</Await>
```

当使用 React 元素时，[`useAsyncValue`](../hooks/useAsyncValue) 将提供解析的值：

```tsx [2]
<Await resolve={reviewsPromise}>
  <Reviews />
</Await>;

function Reviews() {
  const resolvedReviews = useAsyncValue();
  return <div>...</div>;
}
```

### errorElement

当 [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) 被拒绝时，错误元素会代替 `children` 渲染。

```tsx
<Await
  errorElement={<div>糟糕</div>}
  resolve={reviewsPromise}
>
  <Reviews />
</Await>
```

要提供更具上下文的错误，您可以在子组件中使用 [`useAsyncError`](../hooks/useAsyncError)

```tsx
<Await
  errorElement={<ReviewsError />}
  resolve={reviewsPromise}
>
  <Reviews />
</Await>;

function ReviewsError() {
  const error = useAsyncError();
  return <div>加载评论时出错：{error.message}</div>;
}
```

如果您不提供 `errorElement`，被拒绝的值将冒泡到最近的路由级 [`ErrorBoundary`](../../start/framework/route-module#errorboundary)，并可通过 [`useRouteError`](../hooks/useRouteError) hook 访问。

### resolve

接受从 [`loader`](../../start/framework/route-module#loader) 返回的 [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) 以进行解析和渲染。

```tsx
import { Await, useLoaderData } from "react-router";

export async function loader() {
  let reviews = getReviews(); // 未等待
  let book = await getBook();
  return {
    book,
    reviews, // 这是一个 promise
  };
}

export default function Book() {
  const {
    book,
    reviews, // 这是同一个 promise
  } = useLoaderData();

  return (
    <div>
      <h1>{book.title}</h1>
      <p>{book.description}</p>
      <React.Suspense fallback={<ReviewsSkeleton />}>
        <Await
          // 这是我们传递给 Await 的 promise
          resolve={reviews}
        >
          <Reviews />
        </Await>
      </React.Suspense>
    </div>
  );
}
```
