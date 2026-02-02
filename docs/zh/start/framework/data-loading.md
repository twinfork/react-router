---
title: 数据加载
order: 5
---

# 数据加载

[MODES: framework]

## 简介

数据通过 `loader` 和 `clientLoader` 提供给路由组件。

Loader 数据会自动从 loader 序列化并在组件中反序列化。除了字符串和数字等原始值外，loader 还可以返回 promise、map、set、date 等。

`loaderData` prop 的类型是[自动生成的][type-safety]。

<docs-info>我们尝试支持与 React 允许服务器组件作为 props 传递给客户端组件相同的[可序列化类型][serializable-types]集合。这为你的应用程序未来可能迁移到 [RSC][rsc] 做好了准备。</docs-info>

## 客户端数据加载

`clientLoader` 用于在客户端获取数据。这对于你希望仅从浏览器获取数据的页面或整个项目很有用。

```tsx filename=app/product.tsx
// route("products/:pid", "./product.tsx");
import type { Route } from "./+types/product";

export async function clientLoader({
  params,
}: Route.ClientLoaderArgs) {
  const res = await fetch(`/api/products/${params.pid}`);
  const product = await res.json();
  return product;
}

// 在客户端 loader 运行时渲染 HydrateFallback
export function HydrateFallback() {
  return <div>Loading...</div>;
}

export default function Product({
  loaderData,
}: Route.ComponentProps) {
  const { name, description } = loaderData;
  return (
    <div>
      <h1>{name}</h1>
      <p>{description}</p>
    </div>
  );
}
```

## 服务端数据加载

在服务端渲染时，`loader` 用于初始页面加载和客户端导航。客户端导航通过 React Router 从浏览器到服务器的自动 `fetch` 调用 loader。

```tsx filename=app/product.tsx
// route("products/:pid", "./product.tsx");
import type { Route } from "./+types/product";
import { fakeDb } from "../db";

export async function loader({ params }: Route.LoaderArgs) {
  const product = await fakeDb.getProduct(params.pid);
  return product;
}

export default function Product({
  loaderData,
}: Route.ComponentProps) {
  const { name, description } = loaderData;
  return (
    <div>
      <h1>{name}</h1>
      <p>{description}</p>
    </div>
  );
}
```

注意 `loader` 函数会从客户端包中移除，因此你可以使用仅服务器的 API 而不用担心它们被包含在浏览器中。

## 静态数据加载

在预渲染时，loader 用于在生产构建期间获取数据。

```tsx filename=app/product.tsx
// route("products/:pid", "./product.tsx");
import type { Route } from "./+types/product";

export async function loader({ params }: Route.LoaderArgs) {
  let product = await getProductFromCSVFile(params.pid);
  return product;
}

export default function Product({
  loaderData,
}: Route.ComponentProps) {
  const { name, description } = loaderData;
  return (
    <div>
      <h1>{name}</h1>
      <p>{description}</p>
    </div>
  );
}
```

要预渲染的 URL 在 `react-router.config.ts` 中指定：

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  async prerender() {
    let products = await readProductsFromCSVFile();
    return products.map(
      (product) => `/products/${product.id}`,
    );
  },
} satisfies Config;
```

注意在服务端渲染时，任何未预渲染的 URL 将照常进行服务端渲染，允许你在单个路由上预渲染一些数据，同时仍然服务端渲染其余部分。

## 同时使用两个 Loader

`loader` 和 `clientLoader` 可以一起使用。`loader` 将在服务器上用于初始 SSR（或预渲染），`clientLoader` 将在后续的客户端导航中使用。

```tsx filename=app/product.tsx
// route("products/:pid", "./product.tsx");
import type { Route } from "./+types/product";
import { fakeDb } from "../db";

export async function loader({ params }: Route.LoaderArgs) {
  return fakeDb.getProduct(params.pid);
}

export async function clientLoader({
  serverLoader,
  params,
}: Route.ClientLoaderArgs) {
  const res = await fetch(`/api/products/${params.pid}`);
  const serverData = await serverLoader();
  return { ...serverData, ...res.json() };
}

export default function Product({
  loaderData,
}: Route.ComponentProps) {
  const { name, description } = loaderData;

  return (
    <div>
      <h1>{name}</h1>
      <p>{description}</p>
    </div>
  );
}
```

你还可以通过在函数上设置 `hydrate` 属性来强制客户端 loader 在水合期间和页面渲染之前运行。在这种情况下，你需要渲染一个 `HydrateFallback` 组件，以在客户端 loader 运行时显示回退 UI。

```tsx filename=app/product.tsx
export async function loader() {
  /* ... */
}

export async function clientLoader() {
  /* ... */
}

// 强制客户端 loader 在水合期间运行
clientLoader.hydrate = true as const; // `as const` 用于类型推断

export function HydrateFallback() {
  return <div>Loading...</div>;
}

export default function Product() {
  /* ... */
}
```

---

下一步：[操作][actions]

另请参阅：

- [使用 Suspense 进行流式渲染][streaming]
- [客户端数据][client-data]
- [使用 Fetcher][fetchers]

[type-safety]: ../../explanation/type-safety
[serializable-types]: https://react.dev/reference/rsc/use-client#serializable-types
[rsc]: ../../how-to/react-server-components
[actions]: ./actions
[streaming]: ../../how-to/suspense
[client-data]: ../../how-to/client-data
[fetchers]: ../../how-to/fetchers#loading-data
