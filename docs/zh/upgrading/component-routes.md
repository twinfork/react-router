---
title: 从组件路由采用框架
order: 4
---

# 从组件路由采用框架

如果你使用的是 `<RouterProvider>`，请参阅[从 RouterProvider 采用框架][upgrade-router-provider]。

如果你使用的是 `<Routes>`，这里是正确的地方。

React Router Vite 插件为 React Router 添加了框架功能。本指南将帮助你在应用中采用该插件。如果遇到任何问题，请在 [Twitter](https://x.com/remix_run) 或 [Discord](https://rmx.as/discord) 上寻求帮助。

## 功能

Vite 插件添加了：

- 路由 loader、action 和自动数据重新验证
- 类型安全的路由模块
- 自动路由代码分割
- 跨导航的自动滚动恢复
- 可选的静态预渲染
- 可选的服务器渲染

初始设置需要最多的工作。但是，一旦完成，你可以逐步采用新功能，一次一个路由。

## 先决条件

要使用 Vite 插件，你的项目需要：

- Node.js 20+（如果使用 Node 作为运行时）
- Vite 5+

## 1. 安装 Vite 插件

**👉 安装 React Router Vite 插件**

```shellscript nonumber
npm install -D @react-router/dev
```

**👉 安装运行时适配器**

我们假设你使用 Node 作为运行时。

```shellscript nonumber
npm install @react-router/node
```

**👉 将 React 插件替换为 React Router**

```diff filename=vite.config.ts
-import react from '@vitejs/plugin-react'
+import { reactRouter } from "@react-router/dev/vite";
import { defineConfig } from "vite";


export default defineConfig({
  plugins: [
-    react()
+    reactRouter()
  ],
});
```

## 2. 添加 React Router 配置

**👉 创建 `react-router.config.ts` 文件**

将以下内容添加到项目根目录。在此配置中，你可以告诉 React Router 有关项目的信息，例如在哪里找到应用目录以及暂时不使用 SSR（服务器端渲染）。

```shellscript nonumber
touch react-router.config.ts
```

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  appDirectory: "src",
  ssr: false,
} satisfies Config;
```

## 3. 添加 Root 入口点

在典型的 Vite 应用中，`index.html` 文件是打包的入口点。React Router Vite 插件将入口点移动到 `root.tsx` 文件，这样你就可以使用 React 来渲染应用的外壳，而不是静态 HTML，并最终升级到服务器渲染（如果你想的话）。

**👉 将现有的 `index.html` 移动到 `root.tsx`**

例如，如果你当前的 `index.html` 看起来像这样：

```html filename=index.html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1.0"
    />
    <title>My App</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

你会将该标记移动到 `src/root.tsx` 并删除 `index.html`：

```shellscript nonumber
touch src/root.tsx
```

```tsx filename=src/root.tsx
import {
  Links,
  Meta,
  Outlet,
  Scripts,
  ScrollRestoration,
} from "react-router";

export function Layout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <head>
        <meta charSet="UTF-8" />
        <meta
          name="viewport"
          content="width=device-width, initial-scale=1.0"
        />
        <title>My App</title>
        <Meta />
        <Links />
      </head>
      <body>
        {children}
        <ScrollRestoration />
        <Scripts />
      </body>
    </html>
  );
}

export default function Root() {
  return <Outlet />;
}
```

## 4. 添加客户端入口模块

在典型的 Vite 应用中，`index.html` 文件指向 `src/main.tsx` 作为客户端入口点。React Router 使用名为 `src/entry.client.tsx` 的文件。

**👉 将 `src/entry.client.tsx` 作为入口点**

如果你当前的 `src/main.tsx` 看起来像这样：

```tsx filename=src/main.tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router";
import "./index.css";
import App from "./App";

ReactDOM.createRoot(
  document.getElementById("root")!,
).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>,
);
```

你会将其重命名为 `entry.client.tsx` 并将其更改为：

```tsx filename=src/entry.client.tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { HydratedRouter } from "react-router/dom";
import "./index.css";

ReactDOM.hydrateRoot(
  document,
  <React.StrictMode>
    <HydratedRouter />
  </React.StrictMode>,
);
```

- 使用 `hydrateRoot` 而不是 `createRoot`
- 渲染 `<HydratedRouter>` 而不是你的 `<App/>` 组件
- 注意：我们停止渲染 `<App/>` 组件。我们将在后面的步骤中将其带回，但首先我们想让应用使用新的入口点启动。

## 5. 重新整理

在 `root.tsx` 和 `entry.client.tsx` 之间，你可能想在它们之间重新整理一些东西。

一般来说：

- `root.tsx` 包含任何渲染内容，如上下文提供者、布局、样式等
- `entry.client.tsx` 应该尽可能简洁
- 记住*不要*尝试渲染现有的 `<App/>` 组件，我们将在后面的步骤中执行此操作

请注意，你的 `root.tsx` 文件将被静态生成并作为应用的入口点提供，因此只有该模块需要与服务器渲染兼容。这是你遇到大部分麻烦的地方。

## 6. 设置路由

React Router Vite 插件使用 `routes.ts` 文件来配置路由。现在我们将添加一个简单的 catchall 路由来启动。

**👉 设置 `catchall.tsx` 路由**

```shellscript nonumber
touch src/routes.ts src/catchall.tsx
```

```ts filename=src/routes.ts
import {
  type RouteConfig,
  route,
} from "@react-router/dev/routes";

export default [
  // * 匹配所有 URL，? 使其可选，因此它也会匹配 /
  route("*?", "catchall.tsx"),
] satisfies RouteConfig;
```

**👉 渲染占位符路由**

最终我们将用原始的 `App` 组件替换它，但现在我们只渲染一些简单的东西以确保我们可以启动应用。

```tsx filename=src/catchall.tsx
export default function Component() {
  return <div>Hello, world!</div>;
}
```

[查看我们关于配置路由的指南][configuring-routes]以了解更多关于 `routes.ts` 文件的信息。

## 7. 启动应用

此时，你应该能够启动应用并看到根布局。

**👉 添加 `dev` 脚本并运行应用**

```json filename=package.json
"scripts": {
  "dev": "react-router dev"
}
```

现在在继续之前确保你可以启动应用：

```shellscript
npm run dev
```

你可能想将 `.react-router/` 添加到 `.gitignore` 文件中，以避免在仓库中跟踪不必要的文件。

```txt
.react-router/
```

你可以查看[类型安全][type-safety]以了解如何完全设置和使用自动生成的参数、loader 数据等的类型安全。

## 8. 渲染应用

要返回渲染应用，我们将更新之前设置的"catchall"路由，该路由匹配所有 URL，以便现有的 `<Routes>` 有机会渲染。

**👉 更新 catchall 路由以渲染应用**

```tsx filename=src/catchall.tsx
import App from "./App";

export default function Component() {
  return <App />;
}
```

你的应用应该重新出现在屏幕上并像往常一样工作！

## 9. 将路由迁移到路由模块

你现在可以逐步将路由迁移到路由模块。

给定一个现有的路由，如下所示：

```tsx filename=src/App.tsx
// ...
import About from "./containers/About";

export default function App() {
  return (
    <Routes>
      <Route path="/about" element={<About />} />
    </Routes>
  );
}
```

**👉 将路由定义添加到 `routes.ts`**

```tsx filename=src/routes.ts
import {
  type RouteConfig,
  route,
} from "@react-router/dev/routes";

export default [
  route("/about", "./pages/about.tsx"),
  route("*?", "catchall.tsx"),
] satisfies RouteConfig;
```

**👉 添加路由模块**

编辑路由模块以使用[路由模块 API][route-modules]：

```tsx filename=src/pages/about.tsx
export async function clientLoader() {
  // 你现在可以在这里获取数据
  return {
    title: "About page",
  };
}

export default function Component({ loaderData }) {
  return <h1>{loaderData.title}</h1>;
}
```

查看[类型安全][type-safety]以设置参数、loader 数据等的自动生成类型安全。

你迁移的前几个路由是最困难的，因为你经常必须以与以前略有不同的方式访问各种抽象（例如在 loader 中而不是从 Hook 或上下文中）。但是一旦处理了最棘手的部分，你就会进入增量节奏。

## 启用 SSR 和/或预渲染

如果你想启用服务器渲染和静态预渲染，可以使用打包器插件中的 `ssr` 和 `prerender` 选项。对于 SSR，你还需要将服务器构建部署到服务器。

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  ssr: true,
  async prerender() {
    return ["/", "/about", "/contact"];
  },
} satisfies Config;
```

[upgrade-router-provider]: ./router-provider
[configuring-routes]: ../start/framework/routing
[route-modules]: ../start/framework/route-module
[type-safety]: ../how-to/route-module-type-safety
