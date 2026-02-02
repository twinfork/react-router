---
title: React 服务器组件
unstable: true
---

# React 服务器组件

[MODES: framework, data]

<br/>
<br/>

<docs-warning>React 服务器组件支持是实验性的，可能在次要/补丁版本中发生破坏性更改。请谨慎使用，并**非常**密切关注发布说明中的相关更改。</docs-warning>

React 服务器组件（RSC）通常指的是 React 自版本 19 以来提供的架构和一组 API。

来自文档：

> 服务器组件是一种新型组件，在打包之前提前渲染，在与客户端应用程序或 SSR 服务器分离的环境中。
>
> <cite>- [React "服务器组件"文档][react-server-components-doc]</cite>

React Router 提供了一组用于与 RSC 兼容的打包器集成的 API，允许你在 React Router 应用程序中利用[服务器组件][react-server-components-doc]和[服务器函数][react-server-functions-doc]。

如果你不熟悉这些 React 功能，我们建议在使用 React Router 的 RSC API 之前阅读官方[服务器组件文档][react-server-components-doc]。

RSC 支持在框架模式和数据模式中都可用。有关这些之间概念差异的更多信息，请参阅["选择模式"][picking-a-mode]。但是，请注意，RSC 和非 RSC 模式之间的 API 和功能有所不同，本指南将更详细地介绍。

## 快速开始

最快的入门方式是使用我们的模板之一。

这些模板已经配置了 React Router RSC API，为你提供开箱即用的功能，例如：

- 服务器组件路由
- 服务器端渲染（SSR）
- 客户端组件（通过 [`"use client"`][use-client-docs] 指令）
- 服务器函数（通过 [`"use server"`][use-server-docs] 指令）

### RSC 框架模式模板

[RSC 框架模式模板][framework-rsc-template]使用不稳定的 React Router RSC Vite 插件以及实验性的 [`@vitejs/plugin-rsc` 插件][vite-plugin-rsc]。

```shellscript
npx create-react-router@latest --template remix-run/react-router-templates/unstable_rsc-framework-mode
```

### RSC 数据模式模板

[Vite RSC 数据模式模板][vite-rsc-template]使用实验性的 Vite `@vitejs/plugin-rsc` 插件。

```shellscript
npx create-react-router@latest --template remix-run/react-router-templates/unstable_rsc-data-mode-vite
```

## RSC 框架模式

RSC 框架模式中的大多数 API 和功能与非 RSC 框架模式相同，因此本指南将重点介绍差异。

### 新的 React Router RSC Vite 插件

RSC 框架模式使用与非 RSC 框架模式不同的 Vite 插件，目前导出为 `unstable_reactRouterRSC`。

这个新的 Vite 插件还对实验性的 `@vitejs/plugin-rsc` 插件有对等依赖。请注意，`@vitejs/plugin-rsc` 插件应该放在 Vite 配置中 React Router RSC 插件之后。

```tsx filename=vite.config.ts
import { defineConfig } from "vite";
import { unstable_reactRouterRSC as reactRouterRSC } from "@react-router/dev/vite";
import rsc from "@vitejs/plugin-rsc";

export default defineConfig({
  plugins: [reactRouterRSC(), rsc()],
});
```

### 从 Loader/Action 返回 React 元素

在 RSC 框架模式下，loader 和 action 现在可以返回 React 元素以及其他数据。这些元素只会在服务器上渲染。

```tsx
import type { Route } from "./+types/route";

export async function loader() {
  return {
    message: "来自服务器的消息！",
    element: <p>来自服务器的元素！</p>,
  };
}

export default function Route({
  loaderData,
}: Route.ComponentProps) {
  return (
    <>
      <h1>{loaderData.message}</h1>
      {loaderData.element}
    </>
  );
}
```

### 服务器组件路由

如果路由导出 `ServerComponent` 而不是典型的 `default` 组件导出，此组件以及其他路由组件（`ErrorBoundary`、`HydrateFallback`、`Layout`）将是服务器组件而不是通常的客户端组件。

```tsx
import type { Route } from "./+types/route";
import { Outlet } from "react-router";
import { getMessage } from "./message";

export async function loader() {
  return {
    message: await getMessage(),
  };
}

export function ServerComponent({
  loaderData,
}: Route.ComponentProps) {
  return (
    <>
      <h1>服务器组件路由</h1>
      <p>来自服务器的消息：{loaderData.message}</p>
      <Outlet />
    </>
  );
}
```

[picking-a-mode]: ../start/modes
[react-server-components-doc]: https://react.dev/reference/rsc/server-components
[react-server-functions-doc]: https://react.dev/reference/rsc/server-functions
[use-client-docs]: https://react.dev/reference/rsc/use-client
[use-server-docs]: https://react.dev/reference/rsc/use-server
[vite-plugin-rsc]: https://github.com/vitejs/vite-plugin-react/tree/main/packages/plugin-rsc
[framework-rsc-template]: https://github.com/remix-run/react-router-templates/tree/main/unstable_rsc-framework-mode
[vite-rsc-template]: https://github.com/remix-run/react-router-templates/tree/main/unstable_rsc-data-mode-vite
