---
title: Markdown 元素
hidden: true
---

# Markdown 元素

这是用于测试所有可能存在的不同类型的 markdown。每当我发现存在样式边缘情况时，我都会将其添加到此文档中。这是我对需要在不同上下文中设置样式的所有不同类型元素的视觉回归形式。

## 标题

大小为 4、5 和 6 的标题都被同等对待。如果我们开始编写需要这些标题的文章，我们应该重新评估我们的生活。

# 标题 1

## 标题 2

### 标题 3

#### 标题 4

##### 标题 5

###### 标题 6

## 表格

| 语法 | 描述 |
| ---- | ---- |
| 行 1 | 列 2 |
| 行 2 | 列 2 |
| 行 3 | 列 2 |

## 标注

标注可以与 `<docs-*>` 元素一起使用。它们专门用于在文档的正常流程之外引起对信息片段的特别关注。

这些元素支持三种变体：

1. `<docs-info>` - 用于一般信息的标注。
2. `<docs-warning>` - 用于警告读者他们应该知道的事情。
3. `<docs-error>` - 用于告诉用户他们不应该做某事。

示例：

<docs-info>带有 `..` 的 `<Link to>` 与普通的 `<a href>` 在当前 URL 以 `/` 结尾时的行为不同。`<Link to>` 忽略尾部斜杠，并为每个 `..` 删除一个 URL 段。但是当当前 URL 以 `/` 结尾与不以 `/` 结尾时，`<a href>` 值对 `..` 的处理方式不同。</docs-info>

<docs-warning>`useMatches` 仅适用于像 [`createBrowserRouter`][createbrowserrouter] 这样的数据路由器，因为它们预先知道完整的路由树，并且可以提供所有当前匹配项。此外，`useMatches` 不会匹配到任何后代路由树，因为路由器不知道后代路由。</docs-warning>

<docs-error>不要这样做</docs-error>

<docs-info>这个标记有点难看，因为（目前）这些都必须在 `<docs-*>` 元素内部，没有任何换行符*但是*这些内部可能有图像。<img src="https://picsum.photos/480/270" width="480" height="270" /></docs-info>

注意：也许这些的语义不太正确。在文档的情况下，可能还有其他有意义的名词，例如：

- `<docs-info>` 可以变成 `<docs-tip>`
- `<docs-warning>` 可以变成 `<docs-important>`
- `<docs-error>` 可以变成 `<docs-warning>` 或 `<docs-danger>`

## 引用块

这是一个包含多行和样式的 `<blockquote>`：

> 这是我的引用。
>
> 它可以有[链接]($link)、**粗体文本**、_斜体文本_，甚至 `<code>`，所有这些都应该被考虑在内。哦，不要忘记列表：
>
> - 列表项 1
> - 列表项 2
> - 列表项 3
>
> 无序的，或有序的：
>
> 1. 列表项
> 2. 另一个列表项
> 3. 又一个列表项

## 列表

这是一个链接列表，其中一些是代码：

- 这是我的第一个列表项
- [这是我的第二个列表项，它是一个链接][$link]
- 这是我的第三个项目，它有 `<code>` 和[`<LinkedCode>` 与文本混合][$link]

不要忘记没有 `href` 的 `<a>` 标签的正确样式：<a>就像这里的这个链接</a>。

然后是 `<dl>` 列表：

<dl>
  <dt>React</dt>
  <dd>以特定方式响应或表现某事</dd>
  <dt>Router</dt>
  <dd>将数据包转发到计算机网络适当部分的设备。</dd>
  <dt>Library</dt>
  <dd>包含书籍、期刊集合的建筑物或房间，有时还包括供人们阅读、借阅或参考的电影和录制的音乐。</dd>
  <dd>通常可用的程序和软件包的集合，通常加载并存储在磁盘上以供立即使用。</dd>
</dl>

## 代码

普通代码：

```tsx
<WhateverRouter initialEntries={["/events/123"]}>
  <Route path="/" element={<Root />} loader={rootLoader}>
    <Route
      path="events/:id"
      element={<Event />}
      loader={eventLoader}
    />
  </Route>
</WhateverRouter>
```

带有多个高亮行：

```tsx lines=[1-2,5]
<WhateverRouter initialEntries={["/events/123"]}>
  <Route path="/" element={<Root />} loader={rootLoader}>
    <Route
      path="events/:id"
      element={<Event />}
      loader={eventLoader}
    />
  </Route>
</WhateverRouter>
```

带有文件名：

```tsx filename=src/main.jsx
<WhateverRouter initialEntries={["/events/123"]}>
  <Route path="/" element={<Root />} loader={rootLoader}>
    <Route
      path="events/:id"
      element={<Event />}
      loader={eventLoader}
    />
  </Route>
</WhateverRouter>
```

错误代码：

```tsx bad
<WhateverRouter initialEntries={["/events/123"]}>
  <Route path="/" element={<Root />} loader={rootLoader}>
    <Route
      path="events/:id"
      element={<Event />}
      loader={eventLoader}
    />
  </Route>
</WhateverRouter>
```

带有高亮行和文件名的错误代码：

```tsx filename=src/main.jsx bad lines=[2-5]
<WhateverRouter initialEntries={["/events/123"]}>
  <Routes>
    <Route path="/" element={<Root />} loader={rootLoader}>
      <Route
        path="events/:id"
        element={<Event />}
        loader={eventLoader}
      />
    </Route>
  </Routes>
</WhateverRouter>
```

溢出的行：

```html
<!-- 你的应用的其他 HTML 放在这里 -->
<!-- prettier-ignore -->
<script src="https://unpkg.com/react@>=16.8/umd/react.development.js" crossorigin></script>
```

---

[$link]: https://www.youtube.com/watch?v=dQw4w9WgXcQ
[createbrowserrouter]: ./routers/create-browser-router
