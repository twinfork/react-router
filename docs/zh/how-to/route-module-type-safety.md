---
title: 路由模块类型安全
---

# 路由模块类型安全

[MODES: framework]

<br/>
<br/>

React Router 生成路由特定的类型，为 URL 参数、loader 数据等提供类型推断。
如果你没有从模板开始，本指南将帮助你设置它。

要了解有关 React Router 中类型安全如何工作的更多信息，请查看[类型安全说明](../explanation/type-safety)。

## 1. 将 `.react-router/` 添加到 `.gitignore`

React Router 在应用程序根目录的 `.react-router/` 目录中生成类型。此目录完全由 React Router 管理，应该被 gitignore。

```txt
.react-router/
```

## 2. 在 tsconfig 中包含生成的类型

编辑你的 tsconfig 以让 TypeScript 使用生成的类型。此外，需要配置 `rootDirs`，以便可以将类型作为路由模块的相对兄弟导入。

```json filename=tsconfig.json
{
  "include": [".react-router/types/**/*"],
  "compilerOptions": {
    "rootDirs": [".", "./.react-router/types"]
  }
}
```

如果你为应用程序使用多个 `tsconfig` 文件，你需要在 `include` 应用程序目录的那个文件中进行这些更改。
例如，[`node-custom-server` 模板](https://github.com/remix-run/react-router-templates/tree/390fcec476dd336c810280479688fe893da38713/node-custom-server)包含 `tsconfig.json`、`tsconfig.node.json` 和 `tsconfig.vite.json`。由于 `tsconfig.vite.json` 是[包含应用程序目录](https://github.com/remix-run/react-router-templates/blob/390fcec476dd336c810280479688fe893da38713/node-custom-server/tsconfig.vite.json#L4-L6)的那个，所以它是为路由模块类型安全设置 `.react-router/types` 的那个。

## 3. 在类型检查之前生成类型

如果你想将类型检查作为自己的命令运行 - 例如，作为持续集成管道的一部分 - 你需要确保在运行类型检查*之前*生成类型：

```json
{
  "scripts": {
    "typecheck": "react-router typegen && tsc"
  }
}
```

## 4. 类型化 `AppLoadContext`

## 扩展应用程序 `Context` 类型

要定义应用程序的 `context` 类型，在项目中的 `.ts` 或 `.d.ts` 文件中添加以下内容：

```typescript
import "react-router";
declare module "react-router" {
  interface AppLoadContext {
    // 在此处添加上下文属性
  }
}
```

## 5. 仅类型自动导入（可选）

当自动导入 `Route` 类型助手时，TypeScript 将生成：

```ts filename=app/routes/my-route.tsx
import { Route } from "./+types/my-route";
```

但如果你启用 [verbatimModuleSyntax](https://www.typescriptlang.org/tsconfig/#verbatimModuleSyntax)：

```json filename=tsconfig.json
{
  "compilerOptions": {
    "verbatimModuleSyntax": true
  }
}
```

那么，你也会自动获得导入的 `type` 修饰符：

```ts filename=app/routes/my-route.tsx
import type { Route } from "./+types/my-route";
//     ^^^^
```

这有助于像打包器这样的工具检测可以安全地从包中排除的仅类型模块。

## 结论

React Router 的 Vite 插件应该在你编辑路由配置（`routes.ts`）时自动将类型生成到 `.react-router/types/` 中。
这意味着你只需要运行 `react-router dev`（或你的自定义开发服务器）即可在路由中获得最新的类型。

查看我们的[类型安全说明](../explanation/type-safety)，了解如何将这些类型引入路由的示例。
