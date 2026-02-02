---
title: useNavigate
---

# useNavigate

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useNavigate.html)

返回一个函数，让你可以在浏览器中以编程方式响应用户交互或副作用进行导航。

在 [`action`](../../start/framework/route-module#action)/[`loader`](../../start/framework/route-module#loader) 函数中使用 [`redirect`](../utils/redirect) 通常比使用此 Hook 更好。

返回的函数签名为 `navigate(to, options?)`/`navigate(delta)`，其中：

- `to` 可以是字符串路径、[`To`](https://api.reactrouter.com/v7/types/react_router.To.html) 对象或数字（delta）
- `options` 包含修改导航的选项
  - 这些选项在所有模式（Framework、Data 和 Declarative）中都有效：
    - `relative`：`"route"` 或 `"path"` 用于控制相对路由逻辑
    - `replace`：替换 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 栈中的当前条目
    - `state`：可选的 [`history.state`](https://developer.mozilla.org/en-US/docs/Web/API/History/state)，包含在新的 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html) 中
  - 这些选项仅在 Framework 和 Data 模式中有效：
    - `flushSync`：将 DOM 更新包装在 [`ReactDom.flushSync`](https://react.dev/reference/react-dom/flushSync) 中
    - `preventScrollReset`：导航后不滚动回页面顶部
    - `viewTransition`：为此导航启用 [`document.startViewTransition`](https://developer.mozilla.org/en-US/docs/Web/API/Document/startViewTransition)

```tsx
import { useNavigate } from "react-router";

function SomeComponent() {
  let navigate = useNavigate();
  return <button onClick={() => navigate(-1)}>返回</button>;
}
```

## 签名

```tsx
function useNavigate(): NavigateFunction;
```

## 返回值

用于编程式导航的 navigate 函数

## 示例

### 导航到另一个路径

```tsx
navigate("/some/route");
navigate("/some/route?search=param");
```

### 使用 [`To`](https://api.reactrouter.com/v7/types/react_router.To.html) 对象导航

所有属性都是可选的。

```tsx
navigate({
  pathname: "/some/route",
  search: "?search=param",
  hash: "#hash",
  state: { some: "state" },
});
```

如果你使用 `state`，它将在下一页的 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html) 对象上可用。使用 `useLocation().state` 访问它（参见 [`useLocation`](../hooks/useLocation)）。

### 在历史栈中前进或后退

```tsx
// 后退
// 通常用于关闭模态框
navigate(-1);

// 前进
// 通常用于多步骤向导工作流
navigate(1);
```

使用 `navigate(number)` 时要谨慎。如果你的应用可以加载到一个路由，该路由有一个按钮试图前进/后退，可能没有 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 条目可以前进或后退，或者它可能会去到你不期望的地方（比如不同的域）。

只有在你确定他们在 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 栈中有条目可以导航时才使用此功能。

### 替换历史栈中的当前条目

这将删除 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 栈中的当前条目，用新条目替换它，类似于服务器端重定向。

```tsx
navigate("/some/route", { replace: true });
```

### 防止滚动重置

[MODES: framework, data]

<br/>
<br/>

要防止 [`<ScrollRestoration>`](../components/ScrollRestoration) 重置滚动位置，请使用 `preventScrollReset` 选项。

```tsx
navigate("?some-tab=1", { preventScrollReset: true });
```

例如，如果你在页面中间有一个连接到搜索参数的选项卡界面，并且你不希望在点击选项卡时滚动到顶部。

### 返回类型增强

在内部，当你处于 Declarative 模式与 Data/Framework 模式时，`useNavigate` 使用不同的实现 - 主要区别在于后者能够返回一个在导航之间不改变标识的稳定引用。Data/Framework 模式中的实现还返回一个在导航完成时解析的 [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)。这意味着 `useNavigate` 的返回类型是 `void | Promise<void>`。这是准确的，但可能会根据返回值中的联合类型导致一些红色波浪线：

- 如果你使用 `typescript-eslint`，你可能会看到来自 [`@typescript-eslint/no-floating-promises`](https://typescript-eslint.io/rules/no-floating-promises) 的错误
- 在 Framework/Data 模式中，`React.use(navigate())` 将显示误报 `Argument of type 'void | Promise<void>' is not assignable to parameter of type 'Usable<void>'` 错误

解决这些问题的最简单方法是根据你使用的路由器增强类型：

```ts
// 如果使用 <BrowserRouter>
declare module "react-router" {
  interface NavigateFunction {
    (to: To, options?: NavigateOptions): void;
    (delta: number): void;
  }
}

// 如果使用 <RouterProvider> 或 Framework 模式
declare module "react-router" {
  interface NavigateFunction {
    (to: To, options?: NavigateOptions): Promise<void>;
    (delta: number): Promise<void>;
  }
}
```
