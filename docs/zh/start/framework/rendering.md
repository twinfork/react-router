---
title: 渲染策略
order: 4
---

# 渲染策略

[MODES: framework]

## 简介

React Router 中有三种渲染策略：

- 客户端渲染（Client Side Rendering）
- 服务端渲染（Server Side Rendering）
- 静态预渲染（Static Pre-rendering）

## 客户端渲染

当用户在应用中导航时，路由始终是客户端渲染的。如果你想构建单页应用（SPA），请禁用服务端渲染：

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  ssr: false,
} satisfies Config;
```

## 服务端渲染

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  ssr: true,
} satisfies Config;
```

服务端渲染需要支持它的部署环境。虽然这是一个全局设置，但单个路由仍然可以静态预渲染。路由也可以使用 `clientLoader` 进行客户端数据加载，以避免对其 UI 部分进行服务端渲染/获取。

## 静态预渲染

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  // 返回要在构建时预渲染的 URL 列表
  async prerender() {
    return ["/", "/about", "/contact"];
  },
} satisfies Config;
```

预渲染是一个构建时操作，为 URL 列表生成静态 HTML 和客户端导航数据负载。这对于 SEO 和性能很有用，特别是对于没有服务端渲染的部署。预渲染时，路由模块的 loader 用于在构建时获取数据。

---

下一步：[数据加载](./data-loading)
