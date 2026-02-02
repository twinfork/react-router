---
title: API 开发策略
---

# API 开发策略

React Router 是你应用的基础。我们希望确保升级到新的主要版本尽可能顺利，同时仍然允许我们随着 React 生态系统的发展调整和增强行为和 API。

我们的策略和动机在我们的 [Future Flags][future-flags-blog-post] 博客文章和我们的[开放治理模型][governance]中有更详细的讨论。

## Future Flags

当 API 以破坏性方式更改时，它会在 future flag 中引入。这允许你在它成为下一个主要版本的默认设置之前，一次选择加入一个更改。

- 不启用 future flag，你的应用不会有任何变化
- 启用 flag 会更改该功能的行为

所有当前的 future flags 都记录在 [Future Flags 指南](../upgrading/future)中，以帮助你保持最新。

## Unstable Flags

Unstable flags 用于仍在设计和开发中的功能，并提供给我们的用户以帮助我们做对。

不建议在生产环境中使用 unstable flags：

- 它们会在没有警告和升级路径的情况下更改
- 它们会有 bug
- 它们没有文档
- 它们可能会被完全废弃

当你选择加入 unstable flag 时，你正在成为项目的贡献者，而不是用户。我们感谢你的帮助，但请注意新的角色！

因为 unstable flags 是实验性的，不保证会保留，所以我们在 SemVer 补丁版本中发布它们，因为它们不是新的*稳定*/*文档化*的 API。当 unstable flag 稳定为 Future Flag 时，将在 SemVer 次要版本中发布，并将被正确记录并添加到 [Future Flags 指南](../upgrading/future)中。

要了解当前的 unstable flags，请关注 [CHANGELOG](../start/changelog)。

### 新功能流程示例

新功能的决策流程如下所示：

<img width="400" src="https://reactrouter.com/_docs/feature-flowchart.png" alt="如何引入新功能的决策流程图" />

[future-flags-blog-post]: https://remix.run/blog/future-flags
[governance]: https://github.com/remix-run/react-router/blob/main/GOVERNANCE.md#new-feature-process
