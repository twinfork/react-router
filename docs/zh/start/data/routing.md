---
title: 路由
order: 2
---

# 路由

[MODES: data]

## 配置路由

路由作为 `createBrowserRouter` 的第一个参数进行配置。至少需要一个路径和组件：

```tsx
import { createBrowserRouter } from "react-router";

function Root() {
  return <h1>Hello world</h1>;
}

const router = createBrowserRouter([
  { path: "/", Component: Root },
]);
```

这是一个更大的路由配置示例：

```ts filename=app/routes.ts
createBrowserRouter([
  {
    path: "/",
    Component: Root,
    children: [
      { index: true, Component: Home },
      { path: "about", Component: About },
      {
        path: "auth",
        Component: AuthLayout,
        children: [
          { path: "login", Component: Login },
          { path: "register", Component: Register },
        ],
      },
      {
        path: "concerts",
        children: [
          { index: true, Component: ConcertsHome },
          { path: ":city", Component: ConcertsCity },
          { path: "trending", Component: ConcertsTrending },
        ],
      },
    ],
  },
]);
```

## 路由对象

路由对象定义了路由除路径和组件之外的行为，如数据加载和操作。我们将在[路由对象指南](./route-object)中详细介绍，这里是一个 loader 的快速示例。

```tsx filename=app/team.tsx
import {
  createBrowserRouter,
  useLoaderData,
} from "react-router";

createBrowserRouter([
  {
    path: "/teams/:teamId",
    loader: async ({ params }) => {
      let team = await fetchTeam(params.teamId);
      return { name: team.name };
    },
    Component: Team,
  },
]);

function Team() {
  let data = useLoaderData();
  return <h1>{data.name}</h1>;
}
```

## 嵌套路由

路由可以通过 `children` 嵌套在父路由内部。

```ts filename=app/routes.ts
createBrowserRouter([
  {
    path: "/dashboard",
    Component: Dashboard,
    children: [
      { index: true, Component: Home },
      { path: "settings", Component: Settings },
    ],
  },
]);
```

父路由的路径会自动包含在子路由中，所以这个配置会创建 `"/dashboard"` 和 `"/dashboard/settings"` 两个 URL。

子路由通过父路由中的 `<Outlet/>` 渲染。

```tsx filename=app/dashboard.tsx
import { Outlet } from "react-router";

export default function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      {/* 将是 <Home> 或 <Settings> */}
      <Outlet />
    </div>
  );
}
```

## 布局路由

在路由中省略 `path` 会为其子路由创建新的[嵌套路由](#嵌套路由)，而不会向 URL 添加任何段。

```tsx lines=[3,16]
createBrowserRouter([
  {
    // 此父路由没有 path，只有组件
    Component: MarketingLayout,
    children: [
      { index: true, Component: Home },
      { path: "contact", Component: Contact },
    ],
  },

  {
    path: "projects",
    children: [
      { index: true, Component: ProjectsHome },
      {
        // 同样，没有 path，只有布局组件
        Component: ProjectLayout,
        children: [
          { path: ":pid", Component: Project },
          { path: ":pid/edit", Component: EditProject },
        ],
      },
    ],
  },
]);
```

注意：

- `Home` 和 `Contact` 将渲染到 `MarketingLayout` 的出口中
- `Project` 和 `EditProject` 将渲染到 `ProjectLayout` 的出口中，而 `ProjectsHome` 不会

## 索引路由

索引路由通过在没有路径的路由对象上设置 `index: true` 来定义。

```ts
{ index: true, Component: Home }
```

索引路由在其父路由的 URL 处渲染到父路由的 [Outlet][outlet] 中（类似于默认子路由）。

```ts lines=[4,5,10,11]
import { createBrowserRouter } from "react-router";

createBrowserRouter([
  // 在 "/" 渲染
  { index: true, Component: Home },
  {
    Component: Dashboard,
    path: "/dashboard",
    children: [
      // 在 "/dashboard" 渲染
      { index: true, Component: DashboardHome },
      { path: "settings", Component: DashboardSettings },
    ],
  },
]);
```

注意索引路由不能有子路由。

## 前缀路由

只有路径没有组件的路由会创建一组带有路径前缀的路由。

```tsx lines=[3]
createBrowserRouter([
  {
    // 没有组件，只有路径
    path: "/projects",
    children: [
      { index: true, Component: ProjectsHome },
      { path: ":pid", Component: Project },
      { path: ":pid/edit", Component: EditProject },
    ],
  },
]);
```

这会创建 `/projects`、`/projects/:pid` 和 `/projects/:pid/edit` 路由，而不引入布局组件。

## 动态段

如果路径段以 `:` 开头，它就变成了"动态段"。当路由匹配 URL 时，动态段将从 URL 中解析出来，并作为 `params` 提供给其他路由器 API。

```ts lines=[2]
{
  path: "teams/:teamId",
  loader: async ({ params }) => {
    // params 在 loader/action 中可用
    let team = await fetchTeam(params.teamId);
    return { name: team.name };
  },
  Component: Team,
}
```

```tsx
import { useParams } from "react-router";

function Team() {
  // params 在组件中通过 useParams 可用
  let params = useParams();
  // ...
}
```

你可以在一个路由路径中有多个动态段：

```ts
{
  path: "c/:categoryId/p/:productId";
}
```

##可选段

你可以通过在段末尾添加 `?` 使路由段变为可选。

```ts
{
  path: ":lang?/categories";
}
```

你也可以有可选的静态段：

```ts
{
  path: "users/:userId/edit?";
}
```

## 通配符

也称为"捕获所有"和"星号"段。如果路由路径模式以 `/*` 结尾，它将匹配 `/` 后面的任何字符，包括其他 `/` 字符。

```ts
{
  path: "files/*";
  loader: async ({ params }) => {
    params["*"]; // 将包含 files/ 之后的剩余 URL
  };
}
```

你可以解构 `*`，只需要给它分配一个新名称。常用的名称是 `splat`：

```tsx
const { "*": splat } = params;
```

---

下一步：[路由对象](./route-object)

[outlet]: https://api.reactrouter.com/v7/functions/react_router.Outlet.html

```

```
