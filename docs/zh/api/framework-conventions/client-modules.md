---
title: .client modules
---

# `.client` 模块

[MODES: framework]

## 概述

你可能有一个在浏览器中使用模块副作用的文件或依赖项。你可以在文件名上使用 `*.client.ts` 或将文件嵌套在 `.client` 目录中，以强制将它们排除在服务器包之外。

```ts filename=feature-check.client.ts
// 这会破坏服务器
export const supportsVibrationAPI =
  "vibrate" in window.navigator;
```

请注意，从此模块导出的值在服务器上都将是 `undefined`，因此使用它们的唯一地方是在 [`useEffect`][use_effect] 和用户事件（如点击处理程序）中。

```ts
import { supportsVibrationAPI } from "./feature-check.client.ts";

console.log(supportsVibrationAPI);
// 服务器: undefined
// 客户端: true | false
```

<docs-info>

如果你需要更复杂的控制来决定客户端/服务器包中包含什么，请查看 [`vite-env-only` 插件](https://github.com/pcattori/vite-env-only)。

</docs-info>

## 使用模式

### 单个文件

通过在文件名中添加 `.client` 将单个文件标记为仅客户端：

```txt
app/
├── utils.client.ts        👈 仅客户端文件
├── feature-detection.client.ts
└── root.tsx
```

### 客户端目录

通过在目录名中使用 `.client` 将整个目录标记为仅客户端：

```txt
app/
├── .client/               👈 整个目录仅客户端
│   ├── analytics.ts
│   ├── feature-detection.ts
│   └── browser-utils.ts
├── components/
└── root.tsx
```

## 示例

### 浏览器功能检测

```ts filename=app/utils/browser.client.ts
export const canUseDOM = typeof window !== "undefined";

export const hasWebGL = !!window.WebGLRenderingContext;

export const supportsVibrationAPI =
  "vibrate" in window.navigator;
```

### 仅客户端库

```ts filename=app/analytics.client.ts
// 这会在服务器上破坏
import { track } from "some-browser-only-analytics-lib";

export function trackEvent(eventName: string, data: any) {
  track(eventName, data);
}
```

### 使用客户端模块

```tsx filename=app/routes/dashboard.tsx
import { useEffect } from "react";
import {
  canUseDOM,
  supportsLocalStorage,
  supportsVibrationAPI,
} from "../utils/browser.client.ts";
import { trackEvent } from "../analytics.client.ts";

export default function Dashboard() {
  useEffect(() => {
    // 这些值在服务器上是 undefined
    if (canUseDOM && supportsVibrationAPI) {
      console.log("设备支持振动");
    }

    // 安全的 localStorage 使用
    const savedTheme =
      supportsLocalStorage.getItem("theme");
    if (savedTheme) {
      document.body.className = savedTheme;
    }

    trackEvent("dashboard_viewed", {
      timestamp: Date.now(),
    });
  }, []);

  return <div>仪表板</div>;
}
```

[use_effect]: https://react.dev/reference/react/useEffect
