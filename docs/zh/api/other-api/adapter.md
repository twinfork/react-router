---
title: "@react-router/{adapter}"
---

# 服务器适配器

## 官方适配器

惯用的 React Router 应用通常可以部署到任何地方，因为 React Router 通过适配器将服务器的请求/响应适配到 [Web Fetch API][web-fetch-api]。我们维护了几个适配器：

- `@react-router/architect`
- `@react-router/cloudflare`
- `@react-router/express`

这些适配器被导入到你的服务器入口中，不在 React Router 应用本身中使用。

如果你使用 `npx create-react-router@latest` 初始化应用时选择了内置的 [React Router App Server][rr-serve]（`@react-router/serve`）以外的选项，你会注意到一个 `server/index.js` 文件，它导入并使用这些适配器之一。

<docs-info>如果你使用内置的 React Router App Server，则不需要与此 API 交互</docs-info>

每个适配器都有相同的 API。将来，我们可能会有特定于你要部署的平台的辅助工具。

## `@react-router/express`

[参考文档 ↗](https://api.reactrouter.com/v7/modules/_react_router_express.html)

以下是使用 [Express][express] 的示例：

```ts lines=[1-3,11-22]
const {
  createRequestHandler,
} = require("@react-router/express");
const express = require("express");

const app = express();

// 需要处理所有动词（GET、POST 等）
app.all(
  "*",
  createRequestHandler({
    // `react-router build` 和 `react-router dev` 将文件输出到 build 目录，
    // 你需要将该 build 传递给请求处理程序
    build: require("./build"),

    // 在这里返回任何你想要的内容，以便在你的
    // loaders 和 actions 中作为 `context` 可用。这是你可以在
    // 服务器和 React Router 之间架起桥梁的地方
    getLoadContext(req, res) {
      return {};
    },
  }),
);
```

### 从 React Router App Server 迁移

如果你使用 [React Router App Server][rr-serve] 启动了应用，但发现你想控制 Express 服务器并自定义它，从 `@react-router/serve` 迁移应该相当简单。

你可以参考 [Express 模板][express-template]作为参考，但以下是你需要进行的主要更改：

**1. 更新依赖**

```shellscript nonumber
npm uninstall @react-router/serve
npm install @react-router/express compression express morgan cross-env
npm install --save-dev @types/express @types/express-serve-static-core @types/morgan
```

**2. 添加服务器**

在 `server/app.ts` 中创建你的 React Router Express 服务器：

```ts filename=server/app.ts
import "react-router";
import { createRequestHandler } from "@react-router/express";
import express from "express";

export const app = express();

app.use(
  createRequestHandler({
    build: () =>
      import("virtual:react-router/server-build"),
  }),
);
```

将 [`server.js`][express-template-server-js] 复制到你的应用中。这是我们推荐的样板设置，允许相同的服务器代码运行应用的开发和生产构建。这里使用两个单独的文件，以便主 Express 服务器代码可以用 TypeScript（`server/app.ts`）编写，并由 React Router 编译到你的服务器构建中，然后通过 `node server.js` 执行。

**3. 更新 `vite.config.ts` 以编译服务器**

```tsx filename=vite.config.ts lines=[6-10]
import { reactRouter } from "@react-router/dev/vite";
import { defineConfig } from "vite";
import tsconfigPaths from "vite-tsconfig-paths";

export default defineConfig(({ isSsrBuild }) => ({
  build: {
    rollupOptions: isSsrBuild
      ? { input: "./server/app.ts" }
      : undefined,
  },
  plugins: [reactRouter(), tsconfigPaths()],
}));
```

**4. 更新 `package.json` 脚本**

更新 `dev` 和 `start` 脚本以使用你的新 Express 服务器：

```json filename=package.json
{
  // ...
  "scripts": {
    "dev": "cross-env NODE_ENV=development node server.js",
    "start": "node server.js"
    // ...
  }
  // ...
}
```

## `@react-router/cloudflare`

[参考文档 ↗](https://api.reactrouter.com/v7/modules/_react_router_cloudflare.html)

以下是使用 Cloudflare 的示例：

```ts
import { createRequestHandler } from "react-router";

declare module "react-router" {
  export interface AppLoadContext {
    cloudflare: {
      env: Env;
      ctx: ExecutionContext;
    };
  }
}

const requestHandler = createRequestHandler(
  () => import("virtual:react-router/server-build"),
  import.meta.env.MODE,
);

export default {
  async fetch(request, env, ctx) {
    return requestHandler(request, {
      cloudflare: { env, ctx },
    });
  },
} satisfies ExportedHandler<Env>;
```

## `@react-router/node`

虽然不是像上面那样的直接"适配器"，但此包包含用于处理基于 Node 的适配器的实用工具。

[参考文档 ↗](https://api.reactrouter.com/v7/modules/_react_router_node.html)

### Node 版本支持

React Router 在任何给定时间点正式支持**活跃**和**维护**的 [Node LTS 版本][node-releases]。对生命周期结束的 Node 版本的支持将在 React Router 次要版本中删除。

[express]: https://expressjs.com
[node-releases]: https://nodejs.org/en/about/previous-releases
[web-fetch-api]: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
[rr-serve]: ./serve
[express-template]: https://github.com/remix-run/react-router-templates/tree/main/node-custom-server
[express-template-server-js]: https://github.com/remix-run/react-router-templates/blob/main/node-custom-server/server.js
