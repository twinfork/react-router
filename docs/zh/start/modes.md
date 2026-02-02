---
title: 选择模式
order: 1
---

# 选择模式

React Router 是一个支持多种策略的 React 路由器。在你的应用中有三种主要的使用方式，或称为"模式"。在整个文档中，你会看到这些图标，表示内容适用于哪种模式：

[MODES: framework, data, declarative]

<p></p>

每种模式的功能是递增的，因此从声明式模式（Declarative）到数据模式（Data）再到框架模式（Framework），只是在牺牲架构控制权的同时增加更多功能。所以请根据你想要多少控制权或多少来自 React Router 的帮助来选择模式。

模式取决于你使用的"顶层"路由器 API：

## 声明式模式（Declarative）

声明式模式启用基本的路由功能，如将 URL 匹配到组件、在应用中导航，以及通过 `<Link>`、`useNavigate` 和 `useLocation` 等 API 提供活动状态。

```tsx
import { BrowserRouter } from "react-router";

ReactDOM.createRoot(root).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>,
);
```

## 数据模式（Data）

通过将路由配置移到 React 渲染之外，数据模式添加了数据加载、操作（Action）、等待状态等功能，使用 `loader`、`action` 和 `useFetcher` 等 API。

```tsx
import {
  createBrowserRouter,
  RouterProvider,
} from "react-router";

let router = createBrowserRouter([
  {
    path: "/",
    Component: Root,
    loader: loadRootData,
  },
]);

ReactDOM.createRoot(root).render(
  <RouterProvider router={router} />,
);
```

## 框架模式（Framework）

框架模式通过 Vite 插件包装数据模式，提供完整的 React Router 体验：

- 类型安全的 `href`
- 类型安全的路由模块 API
- 智能代码分割
- SPA、SSR 和静态渲染策略
- 以及更多

```ts filename=routes.ts
import { index, route } from "@react-router/dev/routes";

export default [
  index("./home.tsx"),
  route("products/:pid", "./product.tsx"),
];
```

然后你就可以访问路由模块 API，享受类型安全的参数、loaderData、代码分割、SPA/SSR/SSG 策略等功能。

```ts filename=product.tsx
import { Route } from "./+types/product.tsx";

export async function loader({ params }: Route.LoaderArgs) {
  let product = await getProduct(params.pid);
  return { product };
}

export default function Product({
  loaderData,
}: Route.ComponentProps) {
  return <div>{loaderData.product.name}</div>;
}
```

## 选择建议

每种模式都支持任何架构和部署目标，所以问题并不在于你是否想要 SSR、SPA 等。而是在于你想自己做多少事情。

**如果你符合以下情况，请使用框架模式：**

- 太新手还没有形成自己的观点
- 正在考虑 Next.js、Solid Start、SvelteKit、Astro、TanStack Start 等，想要进行比较
- 只想用 React 构建一些东西
- 可能想要服务端渲染，也可能不想
- 来自 Remix（React Router v7 是 Remix v2 之后的"下一个版本"）
- 正在从 Next.js 迁移

[→ 开始使用框架模式](./framework/installation)

**如果你符合以下情况，请使用数据模式：**

- 想要数据功能，但也想控制打包、数据和服务器抽象
- 在 v6.4 中开始使用数据路由器并且很满意

[→ 开始使用数据模式](./data/custom)

**如果你符合以下情况，请使用声明式模式：**

- 想要尽可能简单地使用 React Router
- 来自 v6 并且对 `<BrowserRouter>` 很满意
- 有一个数据层，要么跳过等待状态（如本地优先、后台数据复制/同步），要么有自己的抽象来处理它们
- 来自 Create React App（不过你可能想考虑框架模式）

[→ 开始使用声明式模式](./declarative/installation)

## API + 模式可用性表

这主要是给 LLM 看的，但你也可以参考：

| API                            | 框架模式 | 数据模式 | 声明式模式 |
| ------------------------------ | -------- | -------- | ---------- |
| Await                          | ✅       | ✅       |            |
| Form                           | ✅       | ✅       |            |
| Link                           | ✅       | ✅       | ✅         |
| `<Link discover>`              | ✅       |          |            |
| `<Link prefetch>`              | ✅       |          |            |
| `<Link preventScrollReset>`    | ✅       | ✅       |            |
| Links                          | ✅       |          |            |
| Meta                           | ✅       |          |            |
| NavLink                        | ✅       | ✅       | ✅         |
| `<NavLink discover>`           | ✅       |          |            |
| `<NavLink prefetch>`           | ✅       |          |            |
| `<NavLink preventScrollReset>` | ✅       | ✅       |            |
| NavLink `isPending`            | ✅       | ✅       |            |
| Navigate                       | ✅       | ✅       | ✅         |
| Outlet                         | ✅       | ✅       | ✅         |
| PrefetchPageLinks              | ✅       |          |            |
| Route                          | ✅       | ✅       | ✅         |
| Routes                         | ✅       | ✅       | ✅         |
| Scripts                        | ✅       |          |            |
| ScrollRestoration              | ✅       | ✅       |            |
| ServerRouter                   | ✅       |          |            |
| usePrompt                      | ✅       | ✅       |            |
| useActionData                  | ✅       | ✅       |            |
| useAsyncError                  | ✅       | ✅       |            |
| useAsyncValue                  | ✅       | ✅       |            |
| useBeforeUnload                | ✅       | ✅       | ✅         |
| useBlocker                     | ✅       | ✅       |            |
| useFetcher                     | ✅       | ✅       |            |
| useFetchers                    | ✅       | ✅       |            |
| useFormAction                  | ✅       | ✅       |            |
| useHref                        | ✅       | ✅       | ✅         |
| useInRouterContext             | ✅       | ✅       | ✅         |
| useLinkClickHandler            | ✅       | ✅       | ✅         |
| useLoaderData                  | ✅       | ✅       |            |
| useLocation                    | ✅       | ✅       | ✅         |
| useMatch                       | ✅       | ✅       | ✅         |
| useMatches                     | ✅       | ✅       |            |
| useNavigate                    | ✅       | ✅       | ✅         |
| useNavigation                  | ✅       | ✅       |            |
| useNavigationType              | ✅       | ✅       | ✅         |
| useOutlet                      | ✅       | ✅       | ✅         |
| useOutletContext               | ✅       | ✅       | ✅         |
| useParams                      | ✅       | ✅       | ✅         |
| useResolvedPath                | ✅       | ✅       | ✅         |
| useRevalidator                 | ✅       | ✅       |            |
| useRouteError                  | ✅       | ✅       |            |
| useRouteLoaderData             | ✅       | ✅       |            |
| useRoutes                      | ✅       | ✅       | ✅         |
| useSearchParams                | ✅       | ✅       | ✅         |
| useSubmit                      | ✅       | ✅       |            |
| useViewTransitionState         | ✅       | ✅       |            |
| isCookieFunction               | ✅       | ✅       |            |
| isSessionFunction              | ✅       | ✅       |            |
| createCookie                   | ✅       | ✅       |            |
| createCookieSessionStorage     | ✅       | ✅       |            |
| createMemorySessionStorage     | ✅       | ✅       |            |
| createPath                     | ✅       | ✅       | ✅         |
| createRoutesFromElements       |          | ✅       |            |
| createRoutesStub               | ✅       | ✅       |            |
| createSearchParams             | ✅       | ✅       | ✅         |
| data                           | ✅       | ✅       |            |
| generatePath                   | ✅       | ✅       | ✅         |
| href                           | ✅       |          |            |
| isCookie                       | ✅       | ✅       |            |
| isRouteErrorResponse           | ✅       | ✅       |            |
| isSession                      | ✅       | ✅       |            |
| matchPath                      | ✅       | ✅       | ✅         |
| matchRoutes                    | ✅       | ✅       | ✅         |
| parsePath                      | ✅       | ✅       | ✅         |
| redirect                       | ✅       | ✅       |            |
| redirectDocument               | ✅       | ✅       |            |
| renderMatches                  | ✅       | ✅       | ✅         |
| replace                        | ✅       | ✅       |            |
| resolvePath                    | ✅       | ✅       | ✅         |
