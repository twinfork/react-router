---
title: useMatch
---

# useMatch

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useMatch.html)

如果给定的模式与当前 URL 匹配，则返回 [`PathMatch`](https://api.reactrouter.com/v7/interfaces/react_router.PathMatch.html) 对象。这对于需要知道"活动"状态的组件很有用，例如 [`<NavLink>`](../components/NavLink)。

## 签名

```tsx
function useMatch<
  ParamKey extends ParamParseKey<Path>,
  Path extends string,
>(
  pattern: PathPattern<Path> | Path,
): PathMatch<ParamKey> | null;
```

## 参数

### pattern

要与当前 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html) 匹配的模式

## 返回值

如果模式匹配则返回路径匹配对象，否则返回 `null`
