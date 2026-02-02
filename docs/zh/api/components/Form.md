---
title: Form
---

# Form

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.Form.html)

一个渐进增强的 HTML [`<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form)，通过 [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/fetch) 将数据提交到 action，激活 [`useNavigation`](../hooks/useNavigation) 中的待处理状态，从而实现超越基本 HTML [`<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) 的高级用户界面。表单的 `action` 完成后，页面上的所有数据会自动重新验证以保持 UI 与数据同步。

因为它使用 HTML 表单 API，服务器渲染的页面在 JavaScript 加载之前就具有基本级别的交互性。浏览器管理提交以及待处理状态（如旋转的网站图标），而不是 React Router 管理提交。JavaScript 加载后，React Router 接管，实现 Web 应用程序用户体验。

`Form` 最适合应该更改 URL 或以其他方式向浏览器历史堆栈添加条目的提交。对于不应操作浏览器 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 堆栈的表单，请使用 [`<fetcher.Form>`](https://api.reactrouter.com/v7/types/react_router.FetcherWithComponents.html#Form)。

```tsx
import { Form } from "react-router";

function NewEvent() {
  return (
    <Form action="/events" method="post">
      <input name="title" type="text" />
      <input name="description" type="text" />
    </Form>
  );
}
```

## 属性

### action

提交表单数据的 URL。如果为 `undefined`，则默认为上下文中最近的路由。

### discover

定义表单的[懒加载路由发现](../../explanation/lazy-route-discovery)行为。

- **render** — 默认，在表单渲染时发现路由
- **none** — 不急切发现，仅在提交表单时发现

```tsx
<Form /> // 默认（"render"）
<Form discover="render" />
<Form discover="none" />
```

### encType

用于表单提交的编码类型。

```tsx
<Form encType="application/x-www-form-urlencoded"/>  // 默认
<Form encType="multipart/form-data"/>
<Form encType="text/plain"/>
```

### fetcherKey

当使用 `navigate={false}` 时指示要使用的特定 fetcherKey，以便您可以在不同组件中通过 [`useFetcher`](../hooks/useFetcher) 获取 fetcher 的状态。

### method

表单提交时使用的 HTTP 动词。支持 `"delete"`、`"get"`、`"patch"`、`"post"` 和 `"put"`。

原生 [`<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) 仅支持 `"get"` 和 `"post"`，如果您想支持渐进增强，请避免使用其他动词

### navigate

当为 `false` 时，跳过导航并通过内部 fetcher 提交。这本质上是 [`useFetcher`](../hooks/useFetcher) + `<fetcher.Form>` 的简写，适用于您不关心此组件中的结果数据的情况。

### onSubmit

表单提交时调用的函数。如果您调用 [`event.preventDefault()`](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault)，则此表单将不执行任何操作。

### preventScrollReset

使用 `<ScrollRestoration>` 组件时，防止在导航完成时将滚动位置重置到视口顶部

### relative

确定表单 action 是相对于路由层次结构还是路径名。如果您想选择退出路由层次结构导航并希望基于斜杠分隔的 URL 段进行路由，请使用此选项。参见 [`RelativeRoutingType`](https://api.reactrouter.com/v7/types/react_router.RelativeRoutingType.html)。

### reloadDocument

强制完整的文档导航，而不是客户端路由和数据获取。

### replace

当表单导航时替换浏览器 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 堆栈中的当前条目。如果您不希望用户能够"返回"到带有表单的页面，请使用此选项。

### state

要添加到此导航的 [`History`](https://developer.mozilla.org/en-US/docs/Web/API/History) 堆栈条目的状态对象

### viewTransition

为此导航启用[视图过渡](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API)。要在过渡期间应用特定样式，请参见 [`useViewTransitionState`](../hooks/useViewTransitionState)。

### unstable_defaultShouldRevalidate

指定此提交后的默认重新验证行为

如果活动路由上不存在 `shouldRevalidate` 函数，则将直接使用此值。否则，它将传递到 `shouldRevalidate` 中，以便路由可以对重新验证做出最终决定。当更新搜索参数并且您不想触发重新验证时，这可能很有用。

默认情况下（未指定时），加载器将根据路由器的标准重新验证行为进行重新验证。
