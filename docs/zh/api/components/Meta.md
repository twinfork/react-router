---
title: Meta
---

# Meta

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/ssr/components.tsx
-->

[MODES: framework]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.Meta.html)

渲染由路由模块的 [`meta`](../../start/framework/route-module#meta) 导出创建的所有 [`<meta>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta) 标签。您应该在文档的 [`<head>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/head) 内渲染它。

```tsx
import { Meta } from "react-router";

export default function Root() {
  return (
    <html>
      <head>
        <Meta />
      </head>
    </html>
  );
}
```

## 签名

```tsx
function Meta(): React.JSX.Element;
```
