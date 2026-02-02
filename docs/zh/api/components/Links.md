---
title: Links
---

# Links

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/ssr/components.tsx
-->

[MODES: framework]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.Links.html)

渲染由路由模块的 [`links`](../../start/framework/route-module#links) 导出创建的所有 [`<link>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link) 标签。您应该在文档的 [`<head>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/head) 内渲染它。

```tsx
import { Links } from "react-router";

export default function Root() {
  return (
    <html>
      <head>
        <Links />
      </head>
      <body></body>
    </html>
  );
}
```

## 签名

```tsx
function Links({ nonce }: LinksProps): React.JSX.Element;
```

## 属性

### nonce

要在 [`<link>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link) 元素上渲染的 [`nonce`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/nonce) 属性
