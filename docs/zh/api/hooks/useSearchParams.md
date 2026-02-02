---
title: useSearchParams
---

# useSearchParams

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useSearchParams.html)

返回当前 URL 的 [`URLSearchParams`](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams) 和更新它们的函数的元组。设置搜索参数会导致导航。

```tsx
import { useSearchParams } from "react-router";

export function SomeComponent() {
  const [searchParams, setSearchParams] = useSearchParams();
  // ...
}
```

### `setSearchParams` 函数

元组的第二个元素是可用于更新搜索参数的函数。它接受与 `defaultInit` 相同的类型，并将导航到新 URL。

```tsx
let [searchParams, setSearchParams] = useSearchParams();

// 搜索参数字符串
setSearchParams("?tab=1");

// 简写对象
setSearchParams({ tab: "1" });

// 对象键可以是数组，用于键上的多个值
setSearchParams({ brand: ["nike", "reebok"] });

// 元组数组
setSearchParams([["tab", "1"]]);

// `URLSearchParams` 对象
setSearchParams(new URLSearchParams("?tab=1"));
```

它还支持类似 React 的 [`setState`](https://react.dev/reference/react/useState#setstate) 的函数回调：

```tsx
setSearchParams((searchParams) => {
  searchParams.set("tab", "2");
  return searchParams;
});
```

<docs-warning>`setSearchParams` 的函数回调版本不支持 React 的 `setState` 实现的[队列](https://react.dev/reference/react/useState#setstate-parameters)逻辑。在同一 tick 中多次调用 `setSearchParams` 不会基于先前的值构建。如果你需要此行为，可以手动使用 `setState`。</docs-warning>

### 注意事项

请注意，`searchParams` 是一个稳定的引用，因此你可以可靠地将其用作 React 的 [`useEffect`](https://react.dev/reference/react/useEffect) Hook 中的依赖项。

```tsx
useEffect(() => {
  console.log(searchParams.get("tab"));
}, [searchParams]);
```

但是，这也意味着它是可变的。如果你在不调用 `setSearchParams` 的情况下更改对象，如果其他状态导致组件重新渲染，其值将在渲染之间更改，并且 URL 不会反映这些值。

## 签名

```tsx
function useSearchParams(
  defaultInit?: URLSearchParamsInit,
): [URLSearchParams, SetURLSearchParams];
```

## 参数

### defaultInit

你可以使用默认值初始化搜索参数，但它**不会**在首次渲染时更改 URL。

```tsx
// 搜索参数字符串
useSearchParams("?tab=1");

// 简写对象
useSearchParams({ tab: "1" });

// 对象键可以是数组，用于键上的多个值
useSearchParams({ brand: ["nike", "reebok"] });

// 元组数组
useSearchParams([["tab", "1"]]);

// `URLSearchParams` 对象
useSearchParams(new URLSearchParams("?tab=1"));
```

## 返回值

当前 [`URLSearchParams`](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams) 和更新它们的函数的元组。
