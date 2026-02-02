---
title: entry.client.tsx
order: 4
---

# entry.client.tsx

[MODES: framework]

## 概述

<docs-info>
此文件是可选的
</docs-info>

此文件是浏览器的入口点，负责水合服务器在你的[服务器入口模块][server-entry]中生成的标记

这是在浏览器中运行的第一段代码。你可以在这里初始化任何其他客户端代码，例如客户端库、添加仅客户端提供程序等。

```tsx filename=app/entry.client.tsx
import { startTransition, StrictMode } from "react";
import { hydrateRoot } from "react-dom/client";
import { HydratedRouter } from "react-router/dom";

startTransition(() => {
  hydrateRoot(
    document,
    <StrictMode>
      <HydratedRouter />
    </StrictMode>,
  );
});
```

## 生成 `entry.client.tsx`

默认情况下，React Router 将为你处理在客户端水合应用。你可以使用以下命令显示默认的入口客户端文件：

```shellscript nonumber
npx react-router reveal
```

[server-entry]: ./entry.server.tsx
