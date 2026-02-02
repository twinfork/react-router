---
title: Future 标志
order: 1
---

# Future 标志和弃用

本指南将引导你完成在 React Router 应用中采用 future 标志的过程。通过遵循此策略，你将能够以最少的更改升级到 React Router 的下一个主要版本。要了解更多关于 future 标志的信息，请参阅 [API 开发策略](../community/api-development-strategy)。

我们强烈建议你在每一步之后进行提交并发布，而不是一次性完成所有操作。大多数标志可以按任何顺序采用，但有例外情况如下所述。

## 更新到最新的 v7.x

首先更新到 v7.x 的最新次要版本以获得最新的 future 标志。在升级时，你可能会看到许多弃用警告，我们将在下面介绍。

👉 更新到最新的 v7

```sh
npm install react-router@7 @react-router/{dev,node,etc.}@7
```

## `future.v8_middleware`

[MODES: framework]

<br/>
<br/>

**背景**

中间件允许你在匹配路径的 [`Response`][Response] 生成之前和之后运行代码。这使得身份验证、日志记录、错误处理和数据预处理等常见模式能够以可重用的方式实现。请参阅[文档](../how-to/middleware)了解更多信息。

👉 **启用标志**

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  future: {
    v8_middleware: true,
  },
} satisfies Config;
```

**更新你的代码**

如果你使用的是 `react-router-serve`，则不需要对代码进行任何更新。

只有在 `loader` 和 `action` 函数中使用 `context` 参数时，才需要更新代码。这仅适用于你有一个带有 `getLoadContext` 函数的自定义服务器的情况。请参阅有关中间件 [`getLoadContext` 更改](../how-to/middleware#changes-to-getloadcontextapploadcontext)的文档以及[迁移到新 API](../how-to/middleware#migration-from-apploadcontext) 的说明。

## `future.v8_splitRouteModules`

[MODES: framework]

<br/>
<br/>

**背景**

此功能启用将客户端路由导出（`clientLoader`、`clientAction`、`clientMiddleware`、`HydrateFallback`）拆分为可以独立于路由组件加载的单独块。这允许在组件代码仍在下载时获取和执行这些导出，从而提高客户端数据加载的性能。

这可以设置为 `true` 以选择加入行为，或设置为 `"enforce"` 以要求所有路由都是可拆分的（这将导致由于共享代码而无法拆分的路由的构建失败）。

👉 **启用标志**

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  future: {
    v8_splitRouteModules: true,
  },
} satisfies Config;
```

**更新你的代码**

不需要更改代码。这是一个优化功能，一旦启用就会自动工作。

## `future.v8_viteEnvironmentApi`

[MODES: framework]

<br/>
<br/>

**背景**

这启用了对实验性 Vite Environment API 的支持，该 API 提供了一种更灵活和强大的方式来配置 Vite 环境。这仅在使用 Vite 6+ 时可用。

👉 **启用标志**

```ts filename=react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  future: {
    v8_viteEnvironmentApi: true,
  },
} satisfies Config;
```

**更新你的代码**

除非你有需要为 [Environment API][vite-environment] 更新的自定义 Vite 配置，否则不需要更改代码。大多数用户不需要进行任何更改。

[Response]: https://developer.mozilla.org/en-US/docs/Web/API/Response
[vite-environment]: https://vite.dev/guide/api-environment
