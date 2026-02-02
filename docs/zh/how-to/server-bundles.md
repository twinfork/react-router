---
title: 服务器包
---

# 服务器包

[MODES: framework]

<br/>
<br/>

<docs-warning>这是一个为托管提供商集成设计的高级功能。当将应用程序编译为多个服务器包时，需要在应用程序前面有一个自定义路由层，将请求定向到正确的包。</docs-warning>

React Router 通常将服务器代码构建为导出请求处理程序函数的单个包。但是，在某些情况下，你可能希望将路由树拆分为多个服务器包，每个包为路由子集公开请求处理程序函数。为了提供这种灵活性，[`react-router.config.ts`][react-router-config] 支持 `serverBundles` 选项，这是一个用于将路由分配给不同服务器包的函数。

[`serverBundles` 函数][server-bundles-function]为树中的每个路由调用（除了不可寻址的路由，例如无路径的布局路由），并返回你想要将该路由分配到的服务器包 ID。这些包 ID 将用作服务器构建目录中的目录名称。

对于每个路由，此函数接收一个导致并包括该路由的路由数组，称为路由 `branch`。这允许你为路由树的不同部分创建服务器包。例如，你可以使用它来创建一个包含特定布局路由内所有路由的单独服务器包：

```ts filename=react-router.config.ts lines=[5-13]
import type { Config } from "@react-router/dev/config";

export default {
  // ...
  serverBundles: ({ branch }) => {
    const isAuthenticatedRoute = branch.some((route) =>
      route.id.split("/").includes("_authenticated"),
    );

    return isAuthenticatedRoute
      ? "authenticated"
      : "unauthenticated";
  },
} satisfies Config;
```

`branch` 数组中的每个 `route` 包含以下属性：

- `id` — 此路由的唯一 ID，命名类似于其 `file`，但相对于应用程序目录且不带扩展名，例如 `app/routes/gists.$username.tsx` 将具有 `routes/gists.$username` 的 `id`
- `path` — 此路由用于匹配 URL 路径名的路径
- `file` — 此路由入口点的绝对路径
- `index` — 此路由是否为索引路由

## 构建清单

当构建完成时，React Router 将调用 `buildEnd` 钩子，传递一个 `buildManifest` 对象。如果你需要检查构建清单以确定如何将请求路由到正确的服务器包，这很有用。

```ts filename=react-router.config.ts lines=[5-7]
import type { Config } from "@react-router/dev/config";

export default {
  // ...
  buildEnd: async ({ buildManifest }) => {
    // ...
  },
} satisfies Config;
```

使用服务器包时，构建清单包含以下属性：

- `serverBundles` — 将包 ID 映射到包的 `id` 和 `file` 的对象
- `routeIdToServerBundleId` — 将路由 ID 映射到其服务器包 ID 的对象
- `routes` — 将路由 ID 映射到路由元数据的路由清单。这可用于在 React Router 请求处理程序前面驱动自定义路由层

[react-router-config]: https://api.reactrouter.com/v7/types/_react_router_dev.config.Config.html
[server-bundles-function]: https://api.reactrouter.com/v7/types/_react_router_dev.config.ServerBundlesFunction.html
