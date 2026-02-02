---
title: react-router.config.ts
order: 3
---

# react-router.config.ts

[MODES: framework]

## 概述

<docs-info>
此文件是可选的
</docs-info>

[参考文档 ↗](https://api.reactrouter.com/v7/types/_react_router_dev.config.Config.html)

React Router 框架配置文件，允许你自定义 React Router 应用程序的各个方面，如服务器端渲染、目录位置和构建设置。

```tsx filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  appDirectory: "app",
  buildDirectory: "build",
  ssr: true,
  prerender: ["/", "/about"],
} satisfies Config;
```

## 选项

### `appDirectory`

相对于根目录的 `app` 目录路径。默认为 `"app"`。

```tsx filename=react-router.config.ts
export default {
  appDirectory: "src",
} satisfies Config;
```

### `basename`

React Router 应用基础路径。默认为 `"/"`。

```tsx filename=react-router.config.ts
export default {
  basename: "/my-app",
} satisfies Config;
```

### `buildDirectory`

相对于项目的构建目录路径。默认为 `"build"`。

```tsx filename=react-router.config.ts
export default {
  buildDirectory: "dist",
} satisfies Config;
```

### `buildEnd`

在完整的 React Router 构建完成后调用的函数。

```tsx filename=react-router.config.ts
export default {
  buildEnd: async ({
    buildManifest,
    reactRouterConfig,
    viteConfig,
  }) => {
    // 自定义构建逻辑
    console.log("构建完成！");
  },
} satisfies Config;
```

### `future`

启用的 future 标志，用于选择加入即将推出的功能。

有关更多信息，请参见 [Future Flags][future-flags]。

```tsx filename=react-router.config.ts
export default {
  future: {
    // 在这里启用 future 标志
  },
} satisfies Config;
```

### `prerender`

在构建时预渲染为 HTML 文件的 URL 数组。也可以是返回数组的函数，以动态生成 URL。

有关更多信息，请参见[预渲染][pre-rendering]。

```tsx filename=react-router.config.ts
export default {
  // 静态数组
  prerender: ["/", "/about", "/contact"],

  // 或动态函数
  prerender: async ({ getStaticPaths }) => {
    const paths = await getStaticPaths();
    return ["/", ...paths];
  },
} satisfies Config;
```

### `presets`

React Router 插件配置预设数组，以简化与其他平台和工具的集成。

有关更多信息，请参见[预设][presets]。

```tsx filename=react-router.config.ts
export default {
  presets: [
    // 在这里添加预设
  ],
} satisfies Config;
```

### `routeDiscovery`

配置客户端如何发现和加载路由。默认为 `mode: "lazy"`，`manifestPath: "/__manifest"`。

**选项：**

- `mode: "lazy"` - 路由在用户导航时发现（默认）
  - `manifestPath` - 使用 `lazy` 模式时清单请求的自定义路径
- `mode: "initial"` - 所有路由都包含在初始清单中

```tsx filename=react-router.config.ts
export default {
  // 启用延迟路由发现（默认）
  routeDiscovery: {
    mode: "lazy",
    manifestPath: "/__manifest",
  },

  // 使用自定义清单路径
  routeDiscovery: {
    mode: "lazy",
    manifestPath: "/custom-manifest",
  },

  // 禁用延迟发现并最初包含所有路由
  routeDiscovery: { mode: "initial" },
} satisfies Config;
```

有关更多信息，请参见[延迟路由发现][lazy-route-discovery]。

### `serverBuildFile`

服务器构建输出的文件名。此文件应以 `.js` 扩展名结尾，并应部署到你的服务器。默认为 `"index.js"`。

```tsx filename=react-router.config.ts
export default {
  serverBuildFile: "server.js",
} satisfies Config;
```

### `serverBundles`

用于将路由分配给不同服务器包的函数。此函数应返回一个服务器包 ID，该 ID 将用作服务器构建目录中包的目录名。

有关更多信息，请参见[服务器包][server-bundles]。

```tsx filename=react-router.config.ts
export default {
  serverBundles: ({ branch }) => {
    // 根据路由分支返回包 ID
    return branch.some((route) => route.id === "admin")
      ? "admin"
      : "main";
  },
} satisfies Config;
```

### `serverModuleFormat`

服务器构建的输出格式。默认为 `"esm"`。

```tsx filename=react-router.config.ts
export default {
  serverModuleFormat: "cjs", // 或 "esm"
} satisfies Config;
```

### `ssr`

如果为 `true`，React Router 将服务器渲染你的应用程序。

如果为 `false`，React Router 将预渲染你的应用程序并将其保存为 `index.html` 文件以及你的资源，以便你的应用程序可以作为 SPA 部署而无需服务器渲染。有关更多信息，请参见["SPA 模式"][spa-mode]。

默认为 `true`。

```tsx filename=react-router.config.ts
export default {
  ssr: false, // 禁用服务器端渲染
} satisfies Config;
```

[future-flags]: ../../upgrading/future
[presets]: ../../how-to/presets
[server-bundles]: ../../how-to/server-bundles
[pre-rendering]: ../../how-to/pre-rendering
[spa-mode]: ../../how-to/spa
[lazy-route-discovery]: ../../explanation/lazy-route-discovery
