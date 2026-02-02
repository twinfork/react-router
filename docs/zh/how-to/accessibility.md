---
title: 无障碍访问
---

# 无障碍访问

React Router 应用中的无障碍访问与 Web 上的无障碍访问大致相同。使用正确的语义化标记并遵循 [Web 内容无障碍指南（WCAG）][wcag] 可以让你完成大部分工作。

React Router 在可能的情况下将某些无障碍实践设为默认，并在无法做到时提供 API 来帮助实现。

## 链接

[MODES: framework, data, declarative]

<br/>
<br/>

[`<Link>` 组件][link]渲染一个标准的锚点标签，这意味着你可以免费从浏览器获得其无障碍行为！

React Router 还提供了 [`<NavLink/>`][navlink]，它的行为与 `<Link>` 相同，但当链接指向当前页面时，它还为辅助技术提供上下文。这对于构建导航菜单或面包屑导航很有用。

## 路由

[MODES: framework]

<br/>
<br/>

如果你在应用中渲染 [`<Scripts>`][scripts]，有一些重要的事项需要考虑，以使客户端路由对用户更加无障碍。

对于传统的多页面网站，我们不需要过多考虑路由变化。你的应用渲染一个锚点标签，浏览器处理其余的事情。如果你的用户禁用了 JavaScript，你的 React Router 应用默认应该已经以这种方式工作！

当 React Router 中的客户端脚本加载后，React Router 接管路由并阻止浏览器的默认行为。React Router 不会对路由变化时的 UI 做任何假设。因此，有一些重要的功能你需要考虑，包括：

- **焦点管理：** 当路由变化时，哪个元素获得焦点？这对键盘用户很重要，对屏幕阅读器用户也很有帮助。
- **实时区域公告：** 屏幕阅读器用户也会从路由变化的公告中受益。根据变化的性质和预期的加载时间，你可能还想在某些过渡状态期间通知他们。

2019 年，[Marcy Sutton 领导并发布了用户研究结果][marcy-sutton-led-and-published-findings-from-user-research]，以帮助开发者构建无障碍的客户端路由体验。

[link]: ../api/components/Link
[navlink]: ../api/components/NavLink
[scripts]: ../api/components/Scripts
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
[marcy-sutton-led-and-published-findings-from-user-research]: https://www.gatsbyjs.com/blog/2019-07-11-user-testing-accessible-client-routing
