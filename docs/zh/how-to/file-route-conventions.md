---
title: 文件路由约定
---

# 文件路由约定

[MODES: framework]

<br/>
<br/>

`@react-router/fs-routes` 包启用基于文件约定的路由配置。

## 设置

首先安装 `@react-router/fs-routes` 包：

```shellscript nonumber
npm i @react-router/fs-routes
```

然后在 `app/routes.ts` 文件中使用它来提供路由配置：

```tsx filename=app/routes.ts
import { type RouteConfig } from "@react-router/dev/routes";
import { flatRoutes } from "@react-router/fs-routes";

export default flatRoutes() satisfies RouteConfig;
```

默认情况下，`app/routes` 目录中的任何模块都将成为应用中的路由。
`ignoredRouteFiles` 选项允许你指定不应包含为路由的文件：

```tsx filename=app/routes.ts
import { type RouteConfig } from "@react-router/dev/routes";
import { flatRoutes } from "@react-router/fs-routes";

export default flatRoutes({
  ignoredRouteFiles: ["home.tsx"],
}) satisfies RouteConfig;
```

默认情况下会在 `app/routes` 目录中查找路由，但可以通过 `rootDirectory` 选项配置，该选项相对于你的 app 目录：

```tsx filename=app/routes.ts
import { type RouteConfig } from "@react-router/dev/routes";
import { flatRoutes } from "@react-router/fs-routes";

export default flatRoutes({
  rootDirectory: "file-routes",
}) satisfies RouteConfig;
```

本指南的其余部分将假设你使用默认的 `app/routes` 目录。

## 基本路由

文件名映射到路由的 URL 路径名，除了 `_index.tsx` 是[根路由][root_route]的[索引路由][index_route]。你可以使用 `.js`、`.jsx`、`.ts` 或 `.tsx` 文件扩展名。

```text lines=[3-4]
app/
├── routes/
│   ├── _index.tsx
│   └── about.tsx
└── root.tsx
```

| URL      | 匹配的路由              |
| -------- | ----------------------- |
| `/`      | `app/routes/_index.tsx` |
| `/about` | `app/routes/about.tsx`  |

注意这些路由将在 `app/root.tsx` 的 outlet 中渲染，因为[嵌套路由][nested_routing]。

## 点分隔符

在路由文件名中添加 `.` 将在 URL 中创建 `/`。

```text lines=[5-7]
 app/
├── routes/
│   ├── _index.tsx
│   ├── about.tsx
│   ├── concerts.trending.tsx
│   ├── concerts.salt-lake-city.tsx
│   └── concerts.san-diego.tsx
└── root.tsx
```

| URL                        | 匹配的路由                               |
| -------------------------- | ---------------------------------------- |
| `/`                        | `app/routes/_index.tsx`                  |
| `/about`                   | `app/routes/about.tsx`                   |
| `/concerts/trending`       | `app/routes/concerts.trending.tsx`       |
| `/concerts/salt-lake-city` | `app/routes/concerts.salt-lake-city.tsx` |
| `/concerts/san-diego`      | `app/routes/concerts.san-diego.tsx`      |

点分隔符也会创建嵌套，更多信息请参阅[嵌套部分][nested_routes]。

## 动态片段

通常你的 URL 不是静态的，而是数据驱动的。动态片段允许你匹配 URL 的片段并在代码中使用该值。你用 `$` 前缀创建它们。

```text lines=[5]
 app/
├── routes/
│   ├── _index.tsx
│   ├── about.tsx
│   ├── concerts.$city.tsx
│   └── concerts.trending.tsx
└── root.tsx
```

| URL                        | 匹配的路由                         |
| -------------------------- | ---------------------------------- |
| `/`                        | `app/routes/_index.tsx`            |
| `/about`                   | `app/routes/about.tsx`             |
| `/concerts/trending`       | `app/routes/concerts.trending.tsx` |
| `/concerts/salt-lake-city` | `app/routes/concerts.$city.tsx`    |
| `/concerts/san-diego`      | `app/routes/concerts.$city.tsx`    |

该值将从 URL 解析并传递给各种 API。我们称这些值为"URL 参数"。访问 URL 参数最有用的地方是在 [loaders] 和 [actions] 中。

```tsx
export async function loader({ params }) {
  return fakeDb.getAllConcertsForCity(params.city);
}
```

你会注意到 `params` 对象上的属性名直接映射到你的文件名：`$city.tsx` 变成 `params.city`。

路由可以有多个动态片段，如 `concerts.$city.$date`，两者都可以通过名称在 params 对象上访问：

```tsx
export async function loader({ params }) {
  return fake.db.getConcerts({
    date: params.date,
    city: params.city,
  });
}
```

更多信息请参阅[路由指南][routing_guide]。

## 嵌套路由

嵌套路由是将 URL 片段与组件层次结构和数据耦合的一般概念。你可以在[路由指南][nested_routing]中阅读更多内容。

你用[点分隔符][dot_delimiters]创建嵌套路由。如果 `.` 之前的文件名与另一个路由文件名匹配，它会自动成为匹配父级的子路由。考虑这些路由：

```text lines=[5-8]
 app/
├── routes/
│   ├── _index.tsx
│   ├── about.tsx
│   ├── concerts._index.tsx
│   ├── concerts.$city.tsx
│   ├── concerts.trending.tsx
│   └── concerts.tsx
└── root.tsx
```

所有以 `app/routes/concerts.` 开头的路由都将是 `app/routes/concerts.tsx` 的子路由，并在[父路由的 outlet][nested_routing] 中渲染。

| URL                        | 匹配的路由                         | 布局                      |
| -------------------------- | ---------------------------------- | ------------------------- |
| `/`                        | `app/routes/_index.tsx`            | `app/root.tsx`            |
| `/about`                   | `app/routes/about.tsx`             | `app/root.tsx`            |
| `/concerts`                | `app/routes/concerts._index.tsx`   | `app/routes/concerts.tsx` |
| `/concerts/trending`       | `app/routes/concerts.trending.tsx` | `app/routes/concerts.tsx` |
| `/concerts/salt-lake-city` | `app/routes/concerts.$city.tsx`    | `app/routes/concerts.tsx` |

注意当你添加嵌套路由时，通常需要添加一个索引路由，这样当用户直接访问父 URL 时，父级的 outlet 中会渲染一些内容。

例如，如果 URL 是 `/concerts/salt-lake-city`，那么 UI 层次结构将如下所示：

```tsx
<Root>
  <Concerts>
    <City />
  </Concerts>
</Root>
```

## 没有布局嵌套的嵌套 URL

有时你希望 URL 是嵌套的，但不想要自动的布局嵌套。你可以在父片段上使用尾部下划线来退出嵌套：

```text lines=[8]
 app/
├── routes/
│   ├── _index.tsx
│   ├── about.tsx
│   ├── concerts.$city.tsx
│   ├── concerts.trending.tsx
│   ├── concerts.tsx
│   └── concerts_.mine.tsx
└── root.tsx
```

| URL                        | 匹配的路由                         | 布局                      |
| -------------------------- | ---------------------------------- | ------------------------- |
| `/`                        | `app/routes/_index.tsx`            | `app/root.tsx`            |
| `/about`                   | `app/routes/about.tsx`             | `app/root.tsx`            |
| `/concerts/mine`           | `app/routes/concerts_.mine.tsx`    | `app/root.tsx`            |
| `/concerts/trending`       | `app/routes/concerts.trending.tsx` | `app/routes/concerts.tsx` |
| `/concerts/salt-lake-city` | `app/routes/concerts.$city.tsx`    | `app/routes/concerts.tsx` |

注意 `/concerts/mine` 不再嵌套在 `app/routes/concerts.tsx` 中，而是 `app/root.tsx`。`尾部下划线_` 创建一个路径片段，但不创建布局嵌套。

把 `尾部下划线_` 想象成父级签名末尾的长笔画，把你从遗嘱中划掉，将后面的片段从布局嵌套中移除。

## 没有嵌套 URL 的嵌套布局

我们称这些为<a name="pathless-routes"><b>无路径路由</b></a>

有时你想与一组路由共享布局，而不向 URL 添加任何路径片段。一个常见的例子是一组认证路由，它们与公共页面或登录后的应用体验有不同的页眉/页脚。你可以用 `前导下划线_` 来做到这一点。

```text lines=[3-5]
 app/
├── routes/
│   ├── _auth.login.tsx
│   ├── _auth.register.tsx
│   ├── _auth.tsx
│   ├── _index.tsx
│   ├── concerts.$city.tsx
│   └── concerts.tsx
└── root.tsx
```

| URL                        | 匹配的路由                      | 布局                      |
| -------------------------- | ------------------------------- | ------------------------- |
| `/`                        | `app/routes/_index.tsx`         | `app/root.tsx`            |
| `/login`                   | `app/routes/_auth.login.tsx`    | `app/routes/_auth.tsx`    |
| `/register`                | `app/routes/_auth.register.tsx` | `app/routes/_auth.tsx`    |
| `/concerts`                | `app/routes/concerts.tsx`       | `app/routes/concerts.tsx` |
| `/concerts/salt-lake-city` | `app/routes/concerts.$city.tsx` | `app/routes/concerts.tsx` |

把 `前导下划线_` 想象成你拉在文件名上的毯子，将文件名从 URL 中隐藏。

## 可选片段

用括号包裹路由片段将使该片段变为可选。

```text lines=[3-5]
 app/
├── routes/
│   ├── ($lang)._index.tsx
│   ├── ($lang).$productId.tsx
│   └── ($lang).categories.tsx
└── root.tsx
```

| URL                        | 匹配的路由                          |
| -------------------------- | ----------------------------------- |
| `/`                        | `app/routes/($lang)._index.tsx`     |
| `/categories`              | `app/routes/($lang).categories.tsx` |
| `/en/categories`           | `app/routes/($lang).categories.tsx` |
| `/fr/categories`           | `app/routes/($lang).categories.tsx` |
| `/american-flag-speedo`    | `app/routes/($lang)._index.tsx`     |
| `/en/american-flag-speedo` | `app/routes/($lang).$productId.tsx` |
| `/fr/american-flag-speedo` | `app/routes/($lang).$productId.tsx` |

你可能想知道为什么 `/american-flag-speedo` 匹配的是 `($lang)._index.tsx` 路由而不是 `($lang).$productId.tsx`。这是因为当你有一个可选的动态参数片段后跟另一个动态参数时，无法可靠地确定像 `/american-flag-speedo` 这样的单片段 URL 应该匹配 `/:lang` 还是 `/:productId`。可选片段会急切匹配，因此它会匹配 `/:lang`。如果你有这种设置，建议在 `($lang)._index.tsx` 加载器中查看 `params.lang`，如果 `params.lang` 不是有效的语言代码，则重定向到当前/默认语言的 `/:lang/american-flag-speedo`。

## Splat 路由

虽然[动态片段][dynamic_segments]匹配单个路径片段（URL 中两个 `/` 之间的内容），但 splat 路由会匹配 URL 的其余部分，包括斜杠。

```text lines=[4,6]
 app/
├── routes/
│   ├── _index.tsx
│   ├── $.tsx
│   ├── about.tsx
│   └── files.$.tsx
└── root.tsx
```

| URL                                          | 匹配的路由               |
| -------------------------------------------- | ------------------------ |
| `/`                                          | `app/routes/_index.tsx`  |
| `/about`                                     | `app/routes/about.tsx`   |
| `/beef/and/cheese`                           | `app/routes/$.tsx`       |
| `/files`                                     | `app/routes/files.$.tsx` |
| `/files/talks/react-conf_old.pdf`            | `app/routes/files.$.tsx` |
| `/files/talks/react-conf_final.pdf`          | `app/routes/files.$.tsx` |
| `/files/talks/react-conf-FINAL-MAY_2024.pdf` | `app/routes/files.$.tsx` |

与动态路由参数类似，你可以在 splat 路由的 `params` 上使用 `"*"` 键访问匹配路径的值。

```tsx filename=app/routes/files.$.tsx
export async function loader({ params }) {
  const filePath = params["*"];
  return fake.getFileInfo(filePath);
}
```

## 捕获所有路由

要创建一个匹配所有未匹配其他定义路由的请求的路由（例如 404 页面），在你的 routes 目录中创建一个名为 `$.tsx` 的文件：

| URL                            | 匹配的路由              |
| ------------------------------ | ----------------------- |
| `/`                            | `app/routes/_index.tsx` |
| `/about`                       | `app/routes/about.tsx`  |
| `/any-invalid-path-will-match` | `app/routes/$.tsx`      |

默认情况下，匹配的路由将返回 200 响应，因此请确保修改你的捕获所有路由以返回 404：

```tsx filename=app/routes/$.tsx
export async function loader() {
  return data({}, 404);
}
```

## 转义特殊字符

如果你想让这些路由约定使用的特殊字符之一实际成为 URL 的一部分，你可以用 `[]` 字符转义约定。这对于在 URL 中包含扩展名的[资源路由][resource_routes]特别有用。

| 文件名                              | URL                 |
| ----------------------------------- | ------------------- |
| `app/routes/sitemap[.]xml.tsx`      | `/sitemap.xml`      |
| `app/routes/[sitemap.xml].tsx`      | `/sitemap.xml`      |
| `app/routes/weird-url.[_index].tsx` | `/weird-url/_index` |
| `app/routes/dolla-bills-[$].tsx`    | `/dolla-bills-$`    |
| `app/routes/[[so-weird]].tsx`       | `/[so-weird]`       |
| `app/routes/reports.$id[.pdf].ts`   | `/reports/123.pdf`  |

## 用于组织的文件夹

路由也可以是文件夹，里面有一个 `route.tsx` 文件定义路由模块。文件夹中的其余文件不会成为路由。这允许你将代码组织在使用它们的路由附近，而不是在其他文件夹中重复功能名称。

文件夹内的文件对路由路径没有意义，路由路径完全由文件夹名称定义。

考虑这些路由：

```text
 app/
├── routes/
│   ├── _landing._index.tsx
│   ├── _landing.about.tsx
│   ├── _landing.tsx
│   ├── app._index.tsx
│   ├── app.projects.tsx
│   ├── app.tsx
│   └── app_.projects.$id.roadmap.tsx
└── root.tsx
```

其中一些或全部可以是包含自己 `route` 模块的文件夹。

```text
app/
├── routes/
│   ├── _landing._index/
│   │   ├── route.tsx
│   │   └── scroll-experience.tsx
│   ├── _landing.about/
│   │   ├── employee-profile-card.tsx
│   │   ├── get-employee-data.server.ts
│   │   ├── route.tsx
│   │   └── team-photo.jpg
│   ├── _landing/
│   │   ├── footer.tsx
│   │   ├── header.tsx
│   │   └── route.tsx
│   ├── app._index/
│   │   ├── route.tsx
│   │   └── stats.tsx
│   ├── app.projects/
│   │   ├── get-projects.server.ts
│   │   ├── project-buttons.tsx
│   │   ├── project-card.tsx
│   │   └── route.tsx
│   ├── app/
│   │   ├── footer.tsx
│   │   ├── primary-nav.tsx
│   │   └── route.tsx
│   ├── app_.projects.$id.roadmap/
│   │   ├── chart.tsx
│   │   ├── route.tsx
│   │   └── update-timeline.server.ts
│   └── contact-us.tsx
└── root.tsx
```

注意当你将路由模块转换为文件夹时，路由模块变成 `folder/route.tsx`，文件夹中的所有其他模块都不会成为路由。例如：

```
# 这些是同一个路由：
app/routes/app.tsx
app/routes/app/route.tsx

# 这些也是
app/routes/app._index.tsx
app/routes/app._index/route.tsx
```

[route-config-file]: ../start/framework/routing#configuring-routes
[loaders]: ../start/framework/data-loading
[actions]: ../start/framework/actions
[routing_guide]: ../start/framework/routing
[root_route]: ../start/framework/route-module
[index_route]: ../start/framework/routing#index-routes
[nested_routing]: ../start/framework/routing#nested-routes
[nested_routes]: #nested-routes
[dot_delimiters]: #dot-delimiters
[dynamic_segments]: #dynamic-segments
[resource_routes]: ../how-to/resource-routes
