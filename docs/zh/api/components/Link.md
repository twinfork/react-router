---
title: Link
---

# Link

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.Link.html)

一个渐进增强的 [`<a href>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a) 包装器，用于启用客户端路由导航。

```tsx
import { Link } from "react-router";

<Link to="/dashboard">仪表板</Link>;

<Link
  to={{
    pathname: "/some/path",
    search: "?query=string",
    hash: "#hash",
  }}
/>;
```

## 属性

### discover

[modes: framework]

定义链接的[懒加载路由发现](../../explanation/lazy-route-discovery)行为。

- **render** — 默认，在链接渲染时发现路由
- **none** — 不急切发现，仅在点击链接时发现

```tsx
<Link /> // 默认（"render"）
<Link discover="render" />
<Link discover="none" />
```

### prefetch

[modes: framework]

定义链接的数据和模块预取行为。

```tsx
<Link /> // 默认
<Link prefetch="none" />
<Link prefetch="intent" />
<Link prefetch="render" />
<Link prefetch="viewport" />
```

- **none** — 默认，不预取
- **intent** — 当用户悬停或聚焦链接时预取
- **render** — 当链接渲染时预取
- **viewport** — 当链接在视口中时预取，对移动设备非常有用

预取是通过 HTML [`<link rel="prefetch">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link) 标签完成的。它们插入在链接之后。

```tsx
<a href="..." />
<a href="..." />
<link rel="prefetch" /> // 可能有条件地渲染
```

因此，如果您使用 `nav :last-child`，您需要使用 `nav :last-of-type`，以便样式不会有条件地从最后一个链接上脱落（以及任何其他类似的选择器）。

### preventScrollReset

[modes: framework, data]

当点击链接且应用使用 [`ScrollRestoration`](../components/ScrollRestoration) 时，防止滚动位置重置到窗口顶部。这仅防止新位置将滚动重置到顶部，对于后退/前进按钮导航，滚动位置将被恢复。

```tsx
<Link to="?tab=one" preventScrollReset />
```

### relative

[modes: framework, data, declarative]

定义链接的相对路径行为。

```tsx
<Link to=".." /> // 默认："route"
<Link relative="route" />
<Link relative="path" />
```

考虑一个路由层次结构，其中父路由模式是 `"blog"`，子路由模式是 `"blog/:slug/edit"`。

- **route** — 默认，相对于路由模式解析链接。在上面的示例中，相对链接 `".."` 将删除 `:slug/edit` 两个段，回到 `"/blog"`。
- **path** — 相对于路径，因此 `".."` 只会删除一个 URL 段，到 `"/blog/:slug"`

请注意，索引路由和布局路由没有路径，因此它们不包含在相对路径计算中。

### reloadDocument

[modes: framework, data, declarative]

点击链接时将使用文档导航而不是客户端路由：浏览器将正常处理过渡（就像它是一个 [`<a href>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a)）。

```tsx
<Link to="/logout" reloadDocument />
```

### replace

[modes: framework, data, declarative]

替换 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 堆栈中的当前条目，而不是将新条目推送到其上。

```tsx
<Link replace />
```

```
# 具有这样的历史堆栈
A -> B

# 正常链接点击推送新条目
A -> B -> C

# 但使用 `replace`，B 被 C 替换
A -> C
```

### state

[modes: framework, data, declarative]

向下一个位置添加持久的客户端路由状态。

```tsx
<Link to="/somewhere/else" state={{ some: "value" }} />
```

位置状态从 `location` 访问。

```tsx
function SomeComp() {
  const location = useLocation();
  location.state; // { some: "value" }
}
```

此状态在服务器上不可访问，因为它是在 [`history.state`](https://developer.mozilla.org/en-US/docs/Web/API/History/state) 之上实现的

### to

[modes: framework, data, declarative]

可以是字符串或部分 [`Path`](https://api.reactrouter.com/v7/interfaces/react_router.Path.html)：

```tsx
<Link to="/some/path" />

<Link
  to={{
    pathname: "/some/path",
    search: "?query=string",
    hash: "#hash",
  }}
/>
```

### viewTransition

[modes: framework, data]

为此导航启用[视图过渡](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API)。

```jsx
<Link to={to} viewTransition>
  点击我
</Link>
```

要为过渡应用特定样式，请参见 [`useViewTransitionState`](../hooks/useViewTransitionState)

### unstable_defaultShouldRevalidate

[modes: framework, data, declarative]

指定导航的默认重新验证行为。

```tsx
<Link
  to="/some/path"
  unstable_defaultShouldRevalidate={false}
/>
```

如果活动路由上不存在 `shouldRevalidate` 函数，则将直接使用此值。否则，它将传递到 `shouldRevalidate` 中，以便路由可以对重新验证做出最终决定。当更新搜索参数并且您不想触发重新验证时，这可能很有用。

默认情况下（未指定时），加载器将根据路由器的标准重新验证行为进行重新验证。
