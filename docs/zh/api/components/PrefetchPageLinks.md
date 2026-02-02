---
title: PrefetchPageLinks
---

# PrefetchPageLinks

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/ssr/components.tsx
-->

[MODES: framework]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.PrefetchPageLinks.html)

渲染另一个页面的模块和数据的 [`<link rel=prefetch|modulepreload>`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLLinkElement/rel) 标签，以实现对该页面的即时导航。[`<Link prefetch>`](./Link#prefetch) 在内部使用此功能，但您可以渲染它以出于任何其他原因预取页面。

例如，当用户在搜索字段中输入时，您可以渲染其中一个来预取搜索结果，然后再点击选择。

```tsx
import { PrefetchPageLinks } from "react-router";

<PrefetchPageLinks page="/absolute/path" />;
```

## 签名

```tsx
function PrefetchPageLinks({
  page,
  ...linkProps
}: PageLinkDescriptor);
```

## 属性

### page

要预取的页面的绝对路径，例如 `/absolute/path`。

### linkProps

要传播到 [`<link>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link) 标签的其他属性，例如 [`crossOrigin`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLLinkElement/crossOrigin)、[`integrity`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLLinkElement/integrity)、[`rel`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLLinkElement/rel) 等。
