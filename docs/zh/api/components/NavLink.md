---
title: NavLink
---

# NavLink

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.NavLink.html)

包装 [`<Link>`](../components/Link)，为活动和待处理状态添加额外的样式属性。

- 根据链接的 `active` 和 `pending` 状态自动将类应用于链接，参见 [`NavLinkProps.className`](https://api.reactrouter.com/v7/interfaces/react_router.NavLinkProps.html#className)
  - 注意 `pending` 仅在 Framework 和 Data 模式下可用。
- 当链接处于活动状态时，自动将 `aria-current="page"` 应用于链接。参见 MDN 上的 [`aria-current`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-current)。
- 状态还可通过 className、style 和 children 渲染属性获得。参见 [`NavLinkRenderProps`](https://api.reactrouter.com/v7/types/react_router.NavLinkRenderProps.html)。

```tsx
<NavLink to="/message">消息</NavLink>

// 使用渲染属性
<NavLink
  to="/messages"
  className={({ isActive, isPending }) =>
    isPending ? "pending" : isActive ? "active" : ""
  }
>
  消息
</NavLink>
```

## 属性

### caseSensitive

[modes: framework, data, declarative]

更改匹配逻辑使其区分大小写：

| 链接                                         | URL           | isActive |
| -------------------------------------------- | ------------- | -------- |
| `<NavLink to="/SpOnGe-bOB" />`               | `/sponge-bob` | true     |
| `<NavLink to="/SpOnGe-bOB" caseSensitive />` | `/sponge-bob` | false    |

### children

[modes: framework, data, declarative]

可以是常规的 React children 或接收包含链接的 `active` 和 `pending` 状态的对象的函数。

```tsx
<NavLink to="/tasks">
  {({ isActive }) => (
    <span className={isActive ? "active" : ""}>任务</span>
  )}
</NavLink>
```

### className

[modes: framework, data, declarative]

类会自动应用于与状态对应的 `NavLink`。

```css
a.active {
  color: red;
}
a.pending {
  color: blue;
}
a.transitioning {
  view-transition-name: my-transition;
}
```

或者您可以指定一个接收 [`NavLinkRenderProps`](https://api.reactrouter.com/v7/types/react_router.NavLinkRenderProps.html) 并返回 `className` 的函数：

```tsx
<NavLink
  className={({ isActive, isPending }) =>
    isActive
      ? "my-active-class"
      : isPending
        ? "my-pending-class"
        : ""
  }
/>
```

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

### end

[modes: framework, data, declarative]

更改 `active` 和 `pending` 状态的匹配逻辑，仅匹配到 [`NavLinkProps.to`](https://api.reactrouter.com/v7/interfaces/react_router.NavLinkProps.html#to) 的"末尾"。如果 URL 更长，它将不再被视为活动。

| 链接                          | URL          | isActive |
| ----------------------------- | ------------ | -------- |
| `<NavLink to="/tasks" />`     | `/tasks`     | true     |
| `<NavLink to="/tasks" />`     | `/tasks/123` | true     |
| `<NavLink to="/tasks" end />` | `/tasks`     | true     |
| `<NavLink to="/tasks" end />` | `/tasks/123` | false    |

`<NavLink to="/">` 是一个特殊情况，因为*每个* URL 都匹配 `/`。为了避免默认情况下匹配每个路由，它实际上忽略了 `end` 属性，仅在您位于根路由时匹配。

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

### style

[modes: framework, data, declarative]

样式也可以通过接收 [`NavLinkRenderProps`](https://api.reactrouter.com/v7/types/react_router.NavLinkRenderProps.html) 并返回样式的函数动态应用：

```tsx
<NavLink to="/tasks" style={{ color: "red" }} />
<NavLink to="/tasks" style={({ isActive, isPending }) => ({
  color:
    isActive ? "red" :
    isPending ? "blue" : "black"
})} />
```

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
