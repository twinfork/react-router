---
title: ScrollRestoration
---

# ScrollRestoration

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.ScrollRestoration.html)

在位置更改时模拟浏览器的滚动恢复。应用应该只渲染其中一个，就在 [`Scripts`](../components/Scripts) 组件之前。

```tsx
import { ScrollRestoration } from "react-router";

export default function Root() {
  return (
    <html>
      <body>
        <ScrollRestoration />
        <Scripts />
      </body>
    </html>
  );
}
```

此组件渲染一个内联 `<script>` 以防止滚动闪烁。`nonce` 属性将传递给 script 标签以允许 CSP nonce 使用。

```tsx
<ScrollRestoration nonce={cspNonce} />
```

## 签名

```tsx
function ScrollRestoration({
  getKey,
  storageKey,
  ...props
}: ScrollRestorationProps);
```

## 属性

### getKey

返回用于滚动恢复的键的函数。这对于自定义滚动恢复逻辑很有用，例如仅使用路径名，以便稍后导航到先前路径将恢复滚动。默认为 `location.key`。参见 [`GetScrollRestorationKeyFunction`](https://api.reactrouter.com/v7/interfaces/react_router.GetScrollRestorationKeyFunction.html)。

```tsx
<ScrollRestoration
  getKey={(location, matches) => {
    // 基于唯一位置键恢复（默认行为）
    return location.key;

    // 基于路径名恢复
    return location.pathname;
  }}
/>
```

### nonce

要在 [`<script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script) 元素上渲染的 [`nonce`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/nonce) 属性

### storageKey

用于在 [`sessionStorage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage) 中存储滚动位置的键。默认为 `"react-router-scroll-positions"`。
