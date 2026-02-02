---
title: 渐进增强
---

# 渐进增强（Progressive Enhancement）

[MODES: framework]

<br/>
<br/>

> 渐进增强是一种 Web 设计策略，它首先强调 Web 内容，允许每个人访问网页的基本内容和功能，同时拥有额外浏览器功能或更快互联网访问的用户可以获得增强版本。
>
> <cite>- [Wikipedia][wikipedia]</cite>

当使用 React Router 与服务端渲染（框架模式的默认设置）时，你可以自动利用渐进增强的好处。

## 为什么渐进增强很重要

这个短语由 Steven Champeon 和 Nick Finck 在 2003 年创造，出现在不同浏览器对 CSS 和 JavaScript 支持各异的时代，许多用户实际上在禁用 JavaScript 的情况下浏览网页。

今天，我们很幸运能够为一个更加一致的 Web 开发，大多数用户都启用了 JavaScript。

然而，我们仍然相信 React Router 中渐进增强的核心原则。它能带来快速且有弹性的应用程序，以及简单的开发工作流程。

**性能**：虽然很容易认为只有 5% 的用户有慢速连接，但现实是 100% 的用户在 5% 的时间里都有慢速连接。

**弹性**：在 JavaScript 加载完成之前，每个人都禁用了 JavaScript。

**简单性**：使用 React Router 以渐进增强的方式构建应用实际上比构建传统 SPA 更简单。

## 性能

服务端渲染允许你的应用比典型的[单页应用（SPA）][spa]并行执行更多操作，使初始加载体验和后续导航更快。

典型的 SPA 发送一个空白文档，只有在 JavaScript 加载后才开始工作：

```
HTML        |---|
JavaScript      |---------|
Data                      |---------------|
                            页面渲染完成 👆
```

React Router 应用可以在请求到达服务器的那一刻开始工作，并流式传输响应，以便浏览器可以并行开始下载 JavaScript、其他资源和数据：

```
               👇 第一个字节
HTML        |---|-----------|
JavaScript      |---------|
Data        |---------------|
              页面渲染完成 👆
```

## 弹性和可访问性

虽然你的用户可能不会在禁用 JavaScript 的情况下浏览网页，但在 JavaScript 加载完成之前，每个人都在没有 JavaScript 的情况下使用网站。React Router 通过构建在 HTML 之上来拥抱渐进增强，允许你以无需 JavaScript 即可工作的方式构建应用，然后在其上层叠加 JavaScript 来增强体验。

最简单的情况是 `<Link to="/account">`。这些渲染一个 `<a href="/account">` 标签，无需 JavaScript 即可工作。当 JavaScript 加载后，React Router 将拦截点击并使用客户端路由处理导航。这让你对用户体验有更多控制，而不是只在浏览器标签中旋转图标——但无论哪种方式都能工作。

现在考虑一个简单的添加到购物车按钮：

```tsx
export function AddToCart({ id }) {
  return (
    <Form method="post" action="/add-to-cart">
      <input type="hidden" name="id" value={id} />
      <button type="submit">添加到购物车</button>
    </Form>
  );
}
```

无论 JavaScript 是否已加载都无关紧要，这个按钮都会将产品添加到购物车。

当 JavaScript 加载后，React Router 将拦截表单提交并在客户端处理它。这允许你添加自己的待处理 UI 或其他客户端行为。

## 简单性

当你开始依赖 Web 的基本功能如 HTML 和 URL 时，你会发现你对客户端状态和状态管理的需求大大减少。

考虑之前的按钮，代码没有根本性的改变，我们可以添加一些客户端行为：

```tsx lines=[1,4,7,10-12,14]
import { useFetcher } from "react-router";

export function AddToCart({ id }) {
  const fetcher = useFetcher();

  return (
    <fetcher.Form method="post" action="/add-to-cart">
      <input name="id" value={id} />
      <button type="submit">
        {fetcher.state === "submitting"
          ? "添加中..."
          : "添加到购物车"}
      </button>
    </fetcher.Form>
  );
}
```

当 JavaScript 正在加载时，此功能继续以与之前完全相同的方式工作，但一旦 JavaScript 加载：

- `useFetcher` 不再像 `<Form>` 那样导致导航，所以用户可以留在同一页面继续购物
- 应用代码决定待处理 UI，而不是浏览器标签中旋转的图标

这不是关于以两种不同的方式构建它——一次用于 JavaScript，一次不用——而是关于迭代构建。从功能的最简单版本开始并发布；然后迭代到增强的用户体验。

用户不仅会获得渐进增强的体验，应用开发人员也可以"渐进增强"UI，而无需更改功能的基本设计。

另一个渐进增强带来简单性的例子是 URL。当你从 URL 开始时，你不需要担心客户端状态管理。你可以只使用 URL 作为 UI 的真实来源。

```tsx
export function SearchBox() {
  return (
    <Form method="get" action="/search">
      <input type="search" name="query" />
      <SearchIcon />
    </Form>
  );
}
```

这个组件不需要任何状态管理。它只是渲染一个提交到 `/search` 的表单。当 JavaScript 加载后，React Router 将拦截表单提交并在客户端处理它。这是下一次迭代：

```tsx lines=[1,4-6,11]
import { useNavigation } from "react-router";

export function SearchBox() {
  const navigation = useNavigation();
  const isSearching =
    navigation.location.pathname === "/search";

  return (
    <Form method="get" action="/search">
      <input type="search" name="query" />
      {isSearching ? <Spinner /> : <SearchIcon />}
    </Form>
  );
}
```

架构没有根本性的改变，只是对用户和代码的渐进增强。

另请参阅：[状态管理][state_management]

[wikipedia]: https://en.wikipedia.org/wiki/Progressive_enhancement
[spa]: ../how-to/spa
[state_management]: ./state-management
