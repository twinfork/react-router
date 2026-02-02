---
title: "@react-router/dev (CLI)"
---

# React Router CLI

React Router CLI 来自 `@react-router/dev` 包。确保它在你的 `package.json` 的 `devDependencies` 中，这样它就不会被部署到你的服务器上。

要获取可用命令和标志的完整列表，请运行：

```shellscript nonumber
npx @react-router/dev -h
```

## `react-router build`

使用 [Vite][vite] 为生产环境构建你的应用。此命令会将 `process.env.NODE_ENV` 设置为 `production` 并压缩输出以供部署。

```shellscript nonumber
react-router build
```

| 标志                  | 描述                                | 类型                                                | 默认值      |
| --------------------- | ----------------------------------- | --------------------------------------------------- | ----------- |
| `--assetsInlineLimit` | 静态资源 base64 内联阈值（字节）    | `number`                                            | `4096`      |
| `--clearScreen`       | 允许/禁用日志记录时清除屏幕         | `boolean`                                           |             |
| `--config`, `-c`      | 使用指定的配置文件                  | `string`                                            |             |
| `--emptyOutDir`       | 当 outDir 在根目录外时强制清空它    | `boolean`                                           |             |
| `--logLevel`, `-l`    | 使用指定的日志级别                  | `"info" \| "warn" \| "error" \| "silent" \| string` |             |
| `--minify`            | 启用/禁用压缩，或指定要使用的压缩器 | `boolean \| "terser" \| "esbuild"`                  | `"esbuild"` |
| `--mode`, `-m`        | 设置环境模式                        | `string`                                            |             |
| `--profile`           | 启动内置的 Node.js 检查器           |                                                     |             |
| `--sourcemapClient`   | 为客户端构建输出 source maps        | `boolean \| "inline" \| "hidden"`                   | `false`     |
| `--sourcemapServer`   | 为服务器构建输出 source maps        | `boolean \| "inline" \| "hidden"`                   | `false`     |

## `react-router dev`

使用 HMR 和热数据重新验证（HDR）在开发模式下运行你的应用，由 [Vite][vite] 提供支持。

```shellscript nonumber
react-router dev
```

<docs-info>

什么是"热数据重新验证"？

与 HMR 类似，HDR 是一种无需刷新页面即可热更新应用的方式。
这样，在应用编辑时可以保持应用状态。
HMR 处理客户端代码更新，例如当你更改应用中的组件、标记或样式时。
同样，HDR 处理服务器端代码更新。

这意味着每当你对当前页面（或当前页面依赖的任何代码）进行更改时，React Router 将从你的 [loaders][loaders] 重新获取数据。
这样，你的应用始终与最新的代码更改保持同步，无论是客户端还是服务器端。

</docs-info>

| 标志               | 描述                         | 类型                                                | 默认值 |
| ------------------ | ---------------------------- | --------------------------------------------------- | ------ |
| `--clearScreen`    | 允许/禁用日志记录时清除屏幕  | `boolean`                                           |        |
| `--config`, `-c`   | 使用指定的配置文件           | `string`                                            |        |
| `--cors`           | 启用 CORS                    | `boolean`                                           |        |
| `--force`          | 强制优化器忽略缓存并重新打包 | `boolean`                                           |        |
| `--host`           | 指定主机名                   | `string`                                            |        |
| `--logLevel`, `-l` | 使用指定的日志级别           | `"info" \| "warn" \| "error" \| "silent" \| string` |        |
| `--mode`, `-m`     | 设置环境模式                 | `string`                                            |        |
| `--open`           | 启动时打开浏览器             | `boolean \| string`                                 |        |
| `--port`           | 指定端口                     | `number`                                            |        |
| `--profile`        | 启动内置的 Node.js 检查器    |                                                     |        |
| `--strictPort`     | 如果指定的端口已被使用则退出 | `boolean`                                           |        |

## `react-router reveal`

React Router 默认处理应用程序的入口点。

如果你想控制这些入口点，可以运行 `npx react-router reveal` 在你的 `app` 目录中生成 [`entry.client.tsx`][entry-client] 和 [`entry.server.tsx`][entry-server] 文件。当这些文件存在时，React Router 将使用它们而不是默认值。

```shellscript nonumber
npx react-router reveal
```

| 标志              | 描述                   | 类型      | 默认值  |
| ----------------- | ---------------------- | --------- | ------- |
| `--config`, `-c`  | 使用指定的配置文件     | `string`  |         |
| `--mode`, `-m`    | 设置环境模式           | `string`  |         |
| `--no-typescript` | 生成纯 JavaScript 文件 | `boolean` | `false` |
| `--typescript`    | 生成 TypeScript 文件   | `boolean` | `true`  |

## `react-router routes`

将应用中的路由打印到终端。

```shellscript nonumber
react-router routes
```

默认情况下，你的路由树将采用 JSX 格式。你也可以使用 `--json` 标志以 JSON 格式获取路由。

```shellscript nonumber
react-router routes --json
```

| 标志             | 描述                 | 类型      | 默认值  |
| ---------------- | -------------------- | --------- | ------- |
| `--config`, `-c` | 使用指定的配置文件   | `string`  |         |
| `--json`         | 以 JSON 格式输出路由 | `boolean` | `false` |
| `--mode`, `-m`   | 设置环境模式         | `string`  |         |

## `react-router typegen`

为你的路由生成 TypeScript 类型。这在开发过程中会自动发生，但你可以在需要时手动运行它，例如，在运行 `tsc` 之前在 CI 中生成类型。有关更多信息，请参见[类型安全][type-safety]。

```shellscript nonumber
react-router typegen
```

| 标志             | 描述               | 类型      | 默认值  |
| ---------------- | ------------------ | --------- | ------- |
| `--config`, `-c` | 使用指定的配置文件 | `string`  |         |
| `--mode`, `-m`   | 设置环境模式       | `string`  |         |
| `--watch`        | 监听更改           | `boolean` | `false` |

[loaders]: ../../start/framework/data-loading
[vite]: https://vite.dev
[entry-server]: ../framework-conventions/entry.server.tsx
[entry-client]: ../framework-conventions/entry.client.tsx
[type-safety]: ../../explanation/type-safety
