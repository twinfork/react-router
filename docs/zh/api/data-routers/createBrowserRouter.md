---
title: createBrowserRouter
---

# createBrowserRouter

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.createBrowserRouter.html)

创建一个新的 [data router](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html)，通过 [`history.pushState`](https://developer.mozilla.org/en-US/docs/Web/API/History/pushState) 和 [`history.replaceState`](https://developer.mozilla.org/en-US/docs/Web/API/History/replaceState) 管理应用程序路径。

## 签名

```tsx
function createBrowserRouter(
  routes: RouteObject[],
  opts?: DOMRouterOpts,
): DataRouter;
```

## 参数

### routes

应用程序路由

### opts.basename

应用程序的基础路径。

### opts.dataStrategy

覆盖并行运行 loaders 的默认数据策略 - 有关更多信息，请参见[文档](../../how-to/data-strategy)。

```tsx
let router = createBrowserRouter(routes, {
  async dataStrategy({
    matches,
    request,
    runClientMiddleware,
  }) {
    const matchesToLoad = matches.filter((m) =>
      m.shouldCallHandler(),
    );

    const results: Record<string, DataStrategyResult> = {};
    await runClientMiddleware(() =>
      Promise.all(
        matchesToLoad.map(async (match) => {
          results[match.route.id] = await match.resolve();
        }),
      ),
    );
    return results;
  },
});
```

### opts.future

为路由启用的 future 标志。

### opts.getContext

返回 [`RouterContextProvider`](../utils/RouterContextProvider) 实例的函数，该实例作为 `context` 参数提供给客户端 [`action`](../../start/data/route-object#action)、[`loader`](../../start/data/route-object#loader) 和 [middleware](../../how-to/middleware)。此函数在每次导航或 fetcher 调用时被调用以生成新的 `context` 实例。

```tsx
import {
  createContext,
  RouterContextProvider,
} from "react-router";

const apiClientContext = createContext<APIClient>();

function createBrowserRouter(routes, {
  getContext() {
    let context = new RouterContextProvider();
    context.set(apiClientContext, getApiClient());
    return context;
  }
})
```

### opts.hydrationData

在服务器渲染并选择退出自动水合时，`hydrationData` 选项允许你从服务器渲染传入水合数据。这几乎总是来自 [`StaticHandler`](https://api.reactrouter.com/v7/interfaces/react_router.StaticHandler.html) 的 `query` 方法返回的 [`StaticHandlerContext`](https://api.reactrouter.com/v7/interfaces/react_router.StaticHandlerContext.html) 值的数据子集：

```tsx
const router = createBrowserRouter(routes, {
  hydrationData: {
    loaderData: {
      // [routeId]: serverLoaderData
    },
    // 也可能包括 `errors` 和/或 `actionData`
  },
});
```

**部分水合数据**

你几乎总是会包含一组完整的 `loaderData` 来水合服务器渲染的应用。但在高级用例中（例如 Framework 模式的 [`clientLoader`](../../start/framework/route-module#clientLoader)），你可能只想为在服务器上加载/渲染的某些路由包含 `loaderData`。这允许你水合某些路由（例如应用布局/外壳），同时显示 `HydrateFallback` 组件并在水合期间为其他路由运行 [`loader`](../../start/data/route-object#loader)。

路由 [`loader`](../../start/data/route-object#loader) 将在两种情况下在水合期间运行：

1.  未提供水合数据
    在这些情况下，`HydrateFallback` 组件将在初始水合时渲染
2.  `loader.hydrate` 属性设置为 `true`
    这允许你即使在初始水合时没有渲染回退也运行 [`loader`](../../start/data/route-object#loader)（即，用水合数据填充缓存）

```tsx
const router = createBrowserRouter(
  [
    {
      id: "root",
      loader: rootLoader,
      Component: Root,
      children: [
        {
          id: "index",
          loader: indexLoader,
          HydrateFallback: IndexSkeleton,
          Component: Index,
        },
      ],
    },
  ],
  {
    hydrationData: {
      loaderData: {
        root: "ROOT DATA",
        // 未提供 index 数据
      },
    },
  },
);
```

### opts.unstable_instrumentations

仪器对象数组，允许你在路由初始化之前（以及通过 `route.lazy` 或 `patchRoutesOnNavigation` 随后添加的任何路由）对路由和单个路由进行仪器化。这主要用于可观察性，例如使用日志记录和/或性能跟踪包装导航、获取以及路由 loaders/actions/middlewares。有关更多信息，请参见[文档](../../how-to/instrumentation)。

```tsx
let router = createBrowserRouter(routes, {
  unstable_instrumentations: [logging],
});

let logging = {
  router({ instrument }) {
    instrument({
      navigate: (impl, info) =>
        logExecution(`navigate ${info.to}`, impl),
      fetch: (impl, info) =>
        logExecution(`fetch ${info.to}`, impl),
    });
  },
  route({ instrument, id }) {
    instrument({
      middleware: (impl, info) =>
        logExecution(
          `middleware ${info.request.url} (route ${id})`,
          impl,
        ),
      loader: (impl, info) =>
        logExecution(
          `loader ${info.request.url} (route ${id})`,
          impl,
        ),
      action: (impl, info) =>
        logExecution(
          `action ${info.request.url} (route ${id})`,
          impl,
        ),
    });
  },
};

async function logExecution(
  label: string,
  impl: () => Promise<void>,
) {
  let start = performance.now();
  console.log(`start ${label}`);
  await impl();
  let duration = Math.round(performance.now() - start);
  console.log(`end ${label} (${duration}ms)`);
}
```

### opts.patchRoutesOnNavigation

在导航时延迟定义路由树的部分。参见 [`PatchRoutesOnNavigationFunction`](https://api.reactrouter.com/v7/types/react_router.PatchRoutesOnNavigationFunction.html)。

默认情况下，React Router 希望你通过 `createBrowserRouter(routes)` 预先提供完整的路由树。这允许 React Router 执行同步路由匹配、执行 loaders，然后以最优化的方式渲染路由组件，而不会引入瀑布流。权衡是你的初始 JS 包定义上更大 - 这可能会随着应用程序的增长而减慢应用程序启动时间。

为了解决这个问题，我们在 [v6.9.0](https://github.com/remix-run/react-router/blob/main/CHANGELOG.md#v690) 中引入了 [`route.lazy`](../../start/data/route-object#lazy)，它允许你延迟加载路由实现（[`loader`](../../start/data/route-object#loader)、[`Component`](../../start/data/route-object#Component) 等），同时仍然预先提供路由定义方面（`path`、`index` 等）。这是一个很好的中间地带。React Router 仍然预先知道你的路由定义（轻量级部分）并可以执行同步路由匹配，但然后延迟加载任何路由实现方面（较重的部分），直到实际导航到该路由。

在某些情况下，即使这样也不够。对于大型应用程序，预先提供所有路由定义可能会非常昂贵。此外，在某些微前端或模块联邦架构中，甚至可能无法预先提供所有路由定义。

这就是 `patchRoutesOnNavigation` 的用武之地（[RFC](https://github.com/remix-run/react-router/discussions/11113)）。此 API 用于高级用例，在这些用例中，你无法预先提供完整的路由树，需要一种在运行时延迟"发现"路由树部分的方法。此功能通常被称为["战争迷雾"](https://en.wikipedia.org/wiki/Fog_of_war)，因为类似于视频游戏在你移动时扩展"世界" - 路由将在用户在应用程序中导航时扩展其路由树 - 但最终只会加载用户访问的树的部分。

每当 React Router 无法匹配 `path` 时，就会调用 `patchRoutesOnNavigation`。参数包括 `path`、任何部分 `matches` 以及一个 `patch` 函数，你可以调用它在特定位置将新路由修补到树中。此方法在 `GET` 请求的导航的 `loading` 部分期间执行，在非 `GET` 请求的导航的 `submitting` 部分期间执行。

<details>
  <summary><b>示例 <code>patchRoutesOnNavigation</code> 用例</b></summary>

**将子路由修补到现有路由中**

```tsx
const router = createBrowserRouter(
  [
    {
      id: "root",
      path: "/",
      Component: RootComponent,
    },
  ],
  {
    async patchRoutesOnNavigation({ patch, path }) {
      if (path === "/a") {
        // 加载/修补 `a` 路由作为 id 为 `root` 的路由的子路由
        let route = await getARoute();
        //  ^ { path: 'a', Component: A }
        patch("root", [route]);
      }
    },
  },
);
```

在上面的示例中，如果用户点击到 `/a` 的链接，React Router 最初不会匹配任何路由，并将使用 `path = "/a"` 和包含根路由匹配的 `matches` 数组调用 `patchRoutesOnNavigation`。通过调用 `patch('root', [route])`，新路由将作为 `root` 路由的子路由添加到路由树中，React Router 将对更新的路由执行匹配。这次它将成功匹配 `/a` 路径，导航将成功完成。

**修补新的根级路由**

如果你需要将新路由修补到树的顶部（即它没有父路由），可以将 `null` 作为 `routeId` 传递：

```tsx
const router = createBrowserRouter(
  [
    {
      id: "root",
      path: "/",
      Component: RootComponent,
    },
  ],
  {
    async patchRoutesOnNavigation({ patch, path }) {
      if (path === "/root-sibling") {
        // 加载/修补 `/root-sibling` 路由作为根路由的兄弟路由
        let route = await getRootSiblingRoute();
        //  ^ { path: '/root-sibling', Component: RootSibling }
        patch(null, [route]);
      }
    },
  },
);
```

**异步修补子树**

你还可以执行异步匹配以延迟获取应用程序的整个部分：

```tsx
let router = createBrowserRouter(
  [
    {
      path: "/",
      Component: Home,
    },
  ],
  {
    async patchRoutesOnNavigation({ patch, path }) {
      if (path.startsWith("/dashboard")) {
        let children = await import("./dashboard");
        patch(null, children);
      }
      if (path.startsWith("/account")) {
        let children = await import("./account");
        patch(null, children);
      }
    },
  },
);
```

<docs-info>如果正在进行的 `patchRoutesOnNavigation` 执行被后续导航中断，则中断执行中的任何剩余 `patch` 调用都不会更新路由树，因为操作已取消。</docs-info>

**将路由发现与路由定义共置**

如果你不想执行自己的伪匹配，可以利用部分 `matches` 数组和路由上的 [`handle`](../../start/data/route-object#handle) 字段来保持子路由定义共置：

```tsx
let router = createBrowserRouter(
  [
    {
      path: "/",
      Component: Home,
    },
    {
      path: "/dashboard",
      children: [
        {
          // 如果我们想在关键路由中包含 /dashboard，我们需要
          // 也包含它的索引路由，因为 patchRoutesOnNavigation 不会
          // 在导航到 `/dashboard` 时被调用，因为它将成功
          // 匹配 `/dashboard` 父路由
          index: true,
          // ...
        },
      ],
      handle: {
        lazyChildren: () => import("./dashboard"),
      },
    },
    {
      path: "/account",
      children: [
        {
          index: true,
          // ...
        },
      ],
      handle: {
        lazyChildren: () => import("./account"),
      },
    },
  ],
  {
    async patchRoutesOnNavigation({ matches, patch }) {
      let leafRoute = matches[matches.length - 1]?.route;
      if (leafRoute?.handle?.lazyChildren) {
        let children =
          await leafRoute.handle.lazyChildren();
        patch(leafRoute.id, children);
      }
    },
  },
);
```

**关于带参数的路由的说明**

因为 React Router 使用排名路由来找到给定路径的最佳匹配，所以当在任何给定时间点只知道部分路由树时，会引入一个有趣的歧义。如果我们匹配一个完全静态的路由，例如 `path: "/about/contact-us"`，那么我们知道我们找到了正确的匹配，因为它完全由静态 URL 段组成。因此，我们不需要费心询问任何其他可能得分更高的路由。

但是，带参数（动态或 splat）的路由不能做出这种假设，因为可能存在尚未发现的得分更高的路由。考虑一个完整的路由树，例如：

```tsx
// 假设这是你的应用的完整路由树
const routes = [
  {
    path: "/",
    Component: Home,
  },
  {
    id: "blog",
    path: "/blog",
    Component: BlogLayout,
    children: [
      { path: "new", Component: NewPost },
      { path: ":slug", Component: BlogPost },
    ],
  },
];
```

然后假设我们想使用 `patchRoutesOnNavigation` 在用户导航时填充它：

```tsx
// 仅从索引路由开始
const router = createBrowserRouter(
  [
    {
      path: "/",
      Component: Home,
    },
  ],
  {
    async patchRoutesOnNavigation({ patch, path }) {
      if (path === "/blog/new") {
        patch("blog", [
          {
            path: "new",
            Component: NewPost,
          },
        ]);
      } else if (path.startsWith("/blog")) {
        patch("blog", [
          {
            path: ":slug",
            Component: BlogPost,
          },
        ]);
      }
    },
  },
);
```

如果用户首先访问博客文章（即 `/blog/my-post`），我们会修补 `:slug` 路由。然后，如果用户导航到 `/blog/new` 以撰写新文章，我们会匹配 `/blog/:slug`，但这不是正确的匹配！我们需要调用 `patchRoutesOnNavigation`，以防存在我们尚未发现的得分更高的路由，在这种情况下确实存在。

因此，每当 React Router 匹配包含至少一个参数的路径时，它将调用 `patchRoutesOnNavigation` 并再次匹配路由，以确认它找到了最佳匹配。

如果你的 `patchRoutesOnNavigation` 实现很昂贵或对后端服务器进行副作用 [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/fetch) 调用，你可能需要考虑跟踪以前看到的路由，以避免在你知道已经找到正确路由的情况下过度获取。这通常可以像维护一个小的先前 `path` 值缓存一样简单，你已经为这些值修补了正确的路由：

```tsx
let discoveredRoutes = new Set();

const router = createBrowserRouter(routes, {
  async patchRoutesOnNavigation({ patch, path }) {
    if (discoveredRoutes.has(path)) {
      // 我们以前见过这个，所以没有什么要修补的，我们可以让路由
      // 使用它已经知道的路由
      return;
    }

    discoveredRoutes.add(path);

    // ... 相应地修补路由
  },
});
```

</details>

### opts.window

[`Window`](https://developer.mozilla.org/en-US/docs/Web/API/Window) 对象覆盖。默认为全局 `window` 实例。

## 返回值

一个初始化的 [data router](https://api.reactrouter.com/v7/interfaces/react_router.DataRouter.html)，传递给 [`<RouterProvider>`](../data-routers/RouterProvider)
