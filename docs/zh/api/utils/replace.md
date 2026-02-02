---
title: replace
---

# replace

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/router/utils.ts
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.replace.html)

一个重定向 [`Response`](https://developer.mozilla.org/en-US/docs/Web/API/Response)，将对客户端导航重定向执行 [`history.replaceState`](https://developer.mozilla.org/en-US/docs/Web/API/History/replaceState) 而不是 [`history.pushState`](https://developer.mozilla.org/en-US/docs/Web/API/History/pushState)。设置状态码和 [`Location`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Location) 标头。默认为 [`302 Found`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302)。

```tsx
import { replace } from "react-router";

export async function loader() {
  return replace("/new-location");
}
```

## 参数

### url

要重定向到的 URL。

### init

要包含在响应中的状态码或 `ResponseInit` 对象。

## 返回值

带有重定向状态和 [`Location`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Location) 标头的 [`Response`](https://developer.mozilla.org/en-US/docs/Web/API/Response) 对象。
