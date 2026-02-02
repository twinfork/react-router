---
title: Scripts
---

# Scripts

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/ssr/components.tsx
-->

[MODES: framework]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.Scripts.html)

渲染应用的客户端运行时。它应该在文档的 [`<body>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/body) 内渲染。

如果是服务器渲染，您可以省略 `<Scripts/>`，应用将作为传统 Web 应用运行，不使用 JavaScript，仅依赖 HTML 和浏览器行为。

```tsx
import { Scripts } from "react-router";

export default function Root() {
  return (
    <html>
      <head />
      <body>
        <Scripts />
      </body>
    </html>
  );
}
```

## 签名

```tsx
function Scripts(
  scriptProps: ScriptsProps,
): React.JSX.Element | null;
```

## 属性

### scriptProps

要传播到 [`<script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script) 标签的其他属性，例如 [`crossOrigin`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLScriptElement/crossOrigin)、[`nonce`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/nonce) 等。
