---
title: 预渲染
---

# 预渲染

[MODES: framework]

<br/>
<br/>

预渲染允许你通过在构建时而不是运行时渲染页面来加快静态内容的页面加载速度。

## 配置

预渲染通过 `react-router.config.ts` 中的 `prerender` 配置启用。

最简单的配置是布尔值 `true`，它将根据 `routes.ts` 预渲染应用程序的所有静态路径：

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  prerender: true,
} satisfies Config;
```

布尔值 `true` 不会包含任何动态路径（即 `/blog/:slug`），因为参数值未知。

要配置包括动态值的特定路径，你可以指定路径数组：

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

let slugs = getPostSlugs();

export default {
  prerender: [
    "/",
    "/blog",
    ...slugs.map((s) => `/blog/${s}`),
  ],
} satisfies Config;
```

如果你需要执行更复杂和/或异步逻辑来确定路径，你还可以提供一个返回路径数组的函数。此函数为你提供一个 `getStaticPaths` 方法，你可以使用它来避免手动添加应用程序中的所有静态路径：

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  async prerender({ getStaticPaths }) {
    let slugs = await getPostSlugsFromCMS();
    return [
      ...getStaticPaths(), // "/" 和 "/blog"
      ...slugs.map((s) => `/blog/${s}`),
    ];
  },
} satisfies Config;
```

### 并发（不稳定）

<docs-warning>此 API 是实验性的，可能在次要/补丁版本中发生破坏性更改。请谨慎使用，并**非常**密切关注发布说明中的相关更改。</docs-warning>

默认情况下，页面一次预渲染一个路径。你可以启用并发以并行预渲染多个路径，这在许多情况下可以加快构建时间。你应该尝试为你的应用程序提供最佳性能的值。

要指定并发，将你的 `prerender` 配置移到 `prerender.paths` 字段中，你可以在 `prerender.unstable_concurrency` 中指定并发：

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

let slugs = getPostSlugs();

export default {
  prerender: {
    paths: [
      "/",
      "/blog",
      ...slugs.map((s) => `/blog/${s}`),
    ],
    unstable_concurrency: 4,
  },
} satisfies Config;
```

## 使用/不使用运行时服务器的预渲染

预渲染可以根据 `ssr` 配置值以两种方式使用：

- 与 `ssr:true`（默认值）的运行时 SSR 服务器一起使用
- 使用 `ssr:false` 部署到静态文件服务器

### 使用 `ssr:true` 预渲染

当使用 `ssr:true` 预渲染时，你表示你仍将拥有运行时服务器，但你选择预渲染某些路径以获得更快的响应时间。

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  // 可以省略 - 默认为 true
  ssr: true,
  prerender: ["/", "/blog", "/blog/popular-post"],
} satisfies Config;
```

#### 数据加载和预渲染

预渲染没有额外的应用程序 API。正在预渲染的路由使用与服务器渲染相同的路由 `loader` 函数：

```tsx
export async function loader({ request, params }) {
  let post = await getPost(params.slug);
  return post;
}

export function Post({ loaderData }) {
  return <div>{loaderData.title}</div>;
}
```

构建不是将请求发送到已部署服务器上的路由，而是创建一个 `new Request()` 并像服务器一样通过你的应用程序运行它。

在服务器渲染时，对尚未预渲染的路径的请求将照常进行服务器渲染。

#### 静态文件输出

渲染结果将写入你的 `build/client` 目录。你会注意到每个路径有两个文件：

- `[url].html` 用于初始文档请求的 HTML 文件
- `[url].data` 用于客户端导航浏览器请求的文件

构建的输出将指示预渲染了哪些文件：

```sh
> react-router build
vite v5.2.11 building for production...
...
vite v5.2.11 building SSR bundle for production...
...
Prerender: Generated build/client/index.html
Prerender: Generated build/client/blog.data
Prerender: Generated build/client/blog/index.html
Prerender: Generated build/client/blog/my-first-post.data
Prerender: Generated build/client/blog/my-first-post/index.html
...
```

在开发期间，预渲染不会将渲染结果保存到公共目录，这仅在 `react-router build` 时发生。

### 使用 `ssr:false` 预渲染

上述示例假设你正在部署运行时服务器，但正在预渲染一些静态页面以避免访问服务器，从而实现更快的加载。

要禁用运行时 SSR 并配置预渲染以从静态文件服务器提供服务，你可以设置 `ssr:false` 配置标志：

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  ssr: false, // 禁用运行时服务器渲染
  prerender: true, // 预渲染所有静态路由
} satisfies Config;
```

如果你指定 `ssr:false` 而没有 `prerender` 配置，React Router 将其称为 [SPA 模式](./spa)。在 SPA 模式下，我们渲染一个能够为应用程序的*任何*路径进行水合的单个 HTML 文件。它可以做到这一点，因为它只将 `root` 路由渲染到 HTML 文件中，然后在浏览器中水合期间根据浏览器 URL 确定要加载哪些子路由。这意味着你可以在根路由上使用 `loader`，但不能在任何其他路由上使用，因为我们在浏览器中水合之前不知道要加载哪些路由。

如果你想使用 `ssr:false` 预渲染路径，这些匹配的路由*可以*有 loader，因为我们将为这些路径预渲染所有匹配的路由，而不仅仅是根路由。当设置 `ssr:false` 时，你不能在任何路由中包含 `actions` 或 `headers` 函数，因为没有运行时服务器来运行它们。

#### 使用 SPA 回退预渲染

如果你想要 `ssr:false` 但不想预渲染*所有*路由 - 那也没问题！你可能有一些路径需要预渲染的性能/SEO 优势，但其他页面使用 SPA 就可以了。

你也可以使用配置选项的组合来做到这一点 - 只需将你的 `prerender` 配置限制为你想要预渲染的路径，React Router 还将输出一个"SPA 回退"HTML 文件，可以提供给水合任何其他路径（使用与 [SPA 模式](./spa) 相同的方法）。

这将写入以下路径之一：

- `build/client/index.html` - 如果 `/` 路径未预渲染
- `build/client/__spa-fallback.html` - 如果 `/` 路径已预渲染

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  ssr: false,

  // SPA 回退将写入 build/client/index.html
  prerender: ["/about-us"],

  // SPA 回退将写入 build/client/__spa-fallback.html
  prerender: ["/", "/about-us"],
} satisfies Config;
```

你可以配置部署服务器为任何否则会 404 的路径提供此文件。一些主机默认执行此操作，但其他主机不会。例如，主机可能支持 `_redirects` 文件来执行此操作：

```
# 如果你没有预渲染 `/` 路由
/*    /index.html   200

# 如果你预渲染了 `/` 路由
/*    /__spa-fallback.html   200
```

如果你在应用程序的有效路由上遇到 404，很可能需要配置你的主机。

这是如何使用 [`sirv-cli`](https://www.npmjs.com/package/sirv-cli#user-content-single-page-applications) 工具执行此操作的另一个示例：

```sh
# 如果你没有预渲染 `/` 路由
sirv-cli build/client --single index.html

# 如果你预渲染了 `/` 路由
sirv-cli build/client --single __spa-fallback.html
```

#### 无效导出

当使用 `ssr:false` 预渲染时，如果你有无效导出，React Router 将在构建时报错，以帮助防止一些容易被忽视的错误。

- 所有路由中都禁止使用 `headers`/`action` 函数，因为没有运行时服务器来运行它们
- 当使用没有 `prerender` 配置的 `ssr:false`（SPA 模式）时，仅允许在根路由上使用 `loader`
- 当使用带有 `prerender` 配置的 `ssr:false` 时，允许在 `prerender` 路径匹配的任何路由上使用 `loader`
  - 如果你在具有子路由的预渲染路由上使用 `loader`，你需要确保父级 `loaderData` 可以在运行时正确确定，方法是：
    - 预渲染所有子路由，以便可以在构建时为每个子路由路径调用父级 `loader` 并渲染到 `.data` 文件中，或
    - 在父级上使用 `clientLoader`，可以在运行时为未预渲染的子路径调用
