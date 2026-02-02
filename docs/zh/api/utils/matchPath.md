---
title: matchPath
---

# matchPath

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/router/utils.ts
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.matchPath.html)

对 URL 路径名执行模式匹配并返回有关匹配的信息。

## 签名

```tsx
function matchPath<
  ParamKey extends ParamParseKey<Path>,
  Path extends string,
>(
  pattern: PathPattern<Path> | Path,
  pathname: string,
): PathMatch<ParamKey> | null;
```

## 参数

### pattern

要与 URL 路径名匹配的模式。这可以是字符串或 [`PathPattern`](https://api.reactrouter.com/v7/interfaces/react_router.PathPattern.html) 对象。如果提供字符串，它将被视为 `caseSensitive` 设置为 `false` 且 `end` 设置为 `true` 的模式。

### pathname

要与模式匹配的 URL 路径名。

## 返回值

如果模式与路径名匹配，则返回路径匹配对象，如果不匹配则返回 `null`。
