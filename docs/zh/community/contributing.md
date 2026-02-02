---
title: 贡献指南
---

# 为 React Router 做贡献

感谢你的贡献，你太棒了！

在开源领域，有许多不同类型的贡献可以做出，所有这些都是有价值的。以下是一些指南，可以帮助你准备贡献。

## 开放治理模型

在继续之前，请阅读开放治理[博客文章](https://remix.run/blog/rr-governance)和[文档](https://github.com/remix-run/react-router/blob/main/GOVERNANCE.md)，了解我们如何处理 React Router 中的错误/问题/功能提案。

## 设置

在你可以为代码库做出贡献之前，你需要 fork 这个仓库。根据你所做的贡献类型，这看起来会有所不同：

- 所有新功能、错误修复或**任何涉及 `react-router` 代码的内容**都应该从 `dev` 分支分出并合并到该分支
- 仅涉及文档的更改可以从 `main` 分支分出并合并到该分支

以下步骤将帮助你设置以向此仓库贡献更改：

1. Fork 仓库（点击[此页面](https://github.com/remix-run/react-router)右上角的 <kbd>Fork</kbd> 按钮）
2. 在本地克隆你的 fork

   ```bash
   # 在终端中，cd 到你想要克隆的父目录，然后
   git clone https://github.com/<your_github_username>/react-router.git
   cd react-router

   # 如果你要进行*任何*代码更改，请确保切换到 dev 分支
   git checkout dev
   ```

3. 安装依赖并构建。React Router 使用 [pnpm](https://pnpm.io)，所以你也应该使用它。如果你使用 `npm` 安装，将会生成不必要的 `package-lock.json` 文件。

## 认为你发现了一个 Bug？

请遵循问题模板并提供一个**最小化**且**可运行**的复现。最好是一个带有[失败测试](https://github.com/remix-run/react-router/blob/dev/integration/bug-report-test.ts)的 pull request。其次是一个指向 [StackBlitz](https://reactrouter.com/new)、CodeSandbox 或 GitHub 仓库的链接，展示该 bug。

## 问题没有得到关注？

如果你需要修复一个 bug 但没有人修复它，你最好的选择是提供一个修复并创建一个 [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)。开源代码属于我们所有人，推动它前进是我们所有人的责任。

## 提议新的或更改的 API？

⚠️ _请不要从新功能的 PR 开始。_

新功能需要经过[开放治理模型](https://github.com/remix-run/react-router/blob/main/GOVERNANCE.md#new-feature-process)中概述的流程，可以通过在 GitHub 上开启一个[提案讨论](https://github.com/remix-run/react-router/discussions/new?category=proposals)来开始。请提供深思熟虑的评论和一些示例代码，展示你想在应用中使用 React Router 做什么。如果你能先向我们展示当前 API 的限制，然后再得出关于需要更改和/或添加什么的结论，这将有助于对话。

我们从经验中了解到，小型 API 通常更好，所以除非当前 API 有明显的限制，否则我们可能会有点不愿意添加新内容。话虽如此，我们总是渴望听到我们之前没有考虑过的情况，所以请不要害羞！:)

## 添加示例？

示例可以直接添加到 `main` 分支。从你本地克隆的 `main` 创建一个分支。完成后，创建一个 pull request 并概述你的示例。

## 创建 Pull Request？

Pull request 只需要两个或更多协作者的批准即可合并；当 PR 作者是协作者时，这算作一个。

<docs-warning>在 GitHub 中创建 PR 时，请确保将 base 设置为正确的分支。如果你提交的 PR 涉及任何代码，这应该是 `dev` 分支。你在 GitHub 中创建 PR 时，在"Compare changes"标题下方的下拉菜单中设置 base：<img src="https://raw.githubusercontent.com/remix-run/react-router/main/static/base-branch.png" alt="" width="460" height="350" /></docs-warning>

### 测试

所有修复 bug 或添加功能的提交都需要一个或多个测试。

<docs-error>不要合并没有测试的代码！</docs-error>

### 文档 + 示例

所有更改或添加 API 的提交都必须在 pull request 中完成，该 pull request 还要更新所有相关的示例和文档。

文档位于 `docs` 目录中。一旦更改进入 `main` 分支，它们将自动发布到文档站点。

如果你想预览更改在文档站点上的外观，请克隆 [`react-router-website` 仓库](https://github.com/remix-run/react-router-website)并按照 `README.md` 中的说明在本地查看你的更改。

## 开发

### 包

React Router 使用 monorepo 来托管多个包的代码。这些包位于 `packages` 目录中。

我们使用 [pnpm workspaces](https://pnpm.io/workspaces/) 来管理依赖项的安装和运行各种脚本。要安装所有内容，请确保你已[安装 pnpm](https://pnpm.io/installation)，然后从仓库根目录运行 `pnpm install`。

### 构建

从根目录调用 `pnpm build` 将运行构建，这应该只需要几秒钟。一起构建所有包很重要，因为各个包之间存在依赖关系。

### 测试

在运行测试之前，你需要运行构建。构建后，从根目录运行 `pnpm test` 将运行**每个**包的测试。如果你想运行特定包的测试，使用 `pnpm test packages/<package-name>/`：

```bash
# 测试所有包
pnpm test

# 仅测试 @react-router/dev
pnpm test packages/react-router-dev/
```

## 仓库分支

此仓库为不同目的维护单独的分支。它们看起来像这样：

```
- main   > 最新版本和当前文档
- dev    > 稳定版本之间正在积极开发的代码
- v6     > 特定主要版本的最新代码
```

可能还有其他用于各种功能和实验的分支，但所有的魔法都发生在这些分支上。

## 发布

有关发布流程的概述，请参阅 [DEVELOPMENT.md](https://github.com/remix-run/react-router/blob/main/DEVELOPMENT.md)。
