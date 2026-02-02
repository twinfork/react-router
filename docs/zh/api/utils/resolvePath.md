---
title: resolvePath
---

# resolvePath

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/router/utils.ts
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.resolvePath.html)

返回相对于给定路径名解析的 [`Path`](https://api.reactrouter.com/v7/interfaces/react_router.Path.html) 对象。

## 签名

```tsx
function resolvePath(to: To, fromPathname = "/"): Path;
```

## 参数

### to

要解析的路径，可以是字符串或部分 [`Path`](https://api.reactrouter.com/v7/interfaces/react_router.Path.html) 对象。

### fromPathname

要从中解析路径的路径名。默认为 `/`。

## 返回值

具有已解析的 pathname、search 和 hash 的 [`Path`](https://api.reactrouter.com/v7/interfaces/react_router.Path.html) 对象。
