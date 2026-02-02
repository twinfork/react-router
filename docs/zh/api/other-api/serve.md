---
title: "@react-router/serve"
---

# React Router App Server

React Router 旨在让你拥有自己的服务器，但如果你不想设置服务器，可以使用 React Router App Server。它是一个生产就绪但基础的 Node.js 服务器，使用 [Express][express] 构建。

按照设计，我们不提供自定义 React Router App Server 的选项，因为如果你需要自定义底层的 `express` 服务器，我们更希望你完全管理服务器，而不是创建一个抽象来处理你可能需要的所有可能的自定义。如果你发现需要自定义它，可以[迁移到 `@react-router/express` 适配器][migrate-to-express]。

你可以在 [packages/react-router-serve/cli.ts][rr-serve-code] 中查看底层的 `express` 服务器配置。默认情况下，它使用以下 Express 中间件（请参阅它们的文档了解默认行为）：

- [`compression`][compression]
- [`express.static`][express-static]（因此也包括 [`serve-static`][serve-static]）
- [`morgan`][morgan]

## `HOST` 环境变量

你可以通过 `process.env.HOST` 为你的 Express 应用配置主机名，该值将在启动服务器时传递给内部的 [`app.listen`][express-listen] 方法。

```shellscript nonumber
HOST=127.0.0.1 npx react-router-serve build/index.js
```

```shellscript nonumber
react-router-serve <server-build-path>
# 例如
react-router-serve build/index.js
```

## `PORT` 环境变量

你可以使用环境变量更改服务器的端口。

```shellscript nonumber
PORT=4000 npx react-router-serve build/index.js
```

## 开发环境

根据 `process.env.NODE_ENV`，服务器将以开发或生产模式启动。

`server-build-path` 需要指向 [`react-router.config.ts`][rr-config] 中定义的 `serverBuildPath`。

因为只有构建产物（`build/`、`public/build/`）需要部署到生产环境，所以 `react-router.config.ts` 不能保证在生产环境中可用，因此你需要使用此选项告诉 React Router 你的服务器构建在哪里。

在开发环境中，`react-router-serve` 将通过清除每个请求的 `require` 缓存来确保运行最新的代码。这对你的代码有一些影响，你可能需要注意：

- 模块作用域中的任何值都将被"重置"

  ```tsx lines=[1-3]
  // 这将在每个请求时重置，因为模块缓存被清除了
  // 这将被全新地 require
  const cache = new Map();

  export async function loader({
    params,
  }: Route.LoaderArgs) {
    if (cache.has(params.foo)) {
      return cache.get(params.foo);
    }

    const record = await fakeDb.stuff.find(params.foo);
    cache.set(params.foo, record);
    return record;
  }
  ```

  如果你需要在开发中保留缓存的解决方法，可以在服务器中设置单例。

- 任何**模块副作用**都将保留！这可能会导致问题，但无论如何都应该避免。

  ```tsx lines=[1-4]
  // 这在模块导入时就开始运行
  setInterval(() => {
    console.log(Date.now());
  }, 1000);

  export async function loader() {
    // ...
  }
  ```

  如果你需要以具有这些类型的模块副作用的方式编写代码，你应该设置自己的 [@react-router/express][rr-express] 服务器，并在开发中使用像 [`pm2-dev`][pm2-dev] 或 [`nodemon`][nodemon] 这样的工具在文件更改时重启服务器。

在生产环境中，这不会发生。服务器启动后就结束了。

[rr-express]: ./adapter#react-routerexpress
[express-listen]: https://expressjs.com/en/api.html#app.listen
[rr-config]: ../framework-conventions/react-router.config.ts
[rr-serve-code]: https://github.com/remix-run/react-router/blob/main/packages/react-router-serve/cli.ts
[compression]: https://expressjs.com/en/resources/middleware/compression.html
[express-static]: https://expressjs.com/en/4x/api.html#express.static
[serve-static]: https://expressjs.com/en/resources/middleware/serve-static.html
[morgan]: https://expressjs.com/en/resources/middleware/morgan.html
[express]: https://expressjs.com
[migrate-to-express]: ./adapter#migrating-from-the-react-router-app-server
[pm2-dev]: https://npm.im/pm2-dev
[nodemon]: https://npm.im/nodemon
