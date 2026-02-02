---
title: Form vs. fetcher
---

# Form vs. fetcher

[MODES: framework, data]

## 概述

在 React Router 中开发提供了丰富的工具集，这些工具有时在功能上会重叠，给新手造成一种模糊感。在 React Router 中有效开发的关键是理解每个工具的细微差别和适当的用例。本文档旨在阐明何时以及为什么使用特定的 API。

## 重点 API

- [`<Form>`][form-component]
- [`useFetcher`][use-fetcher]
- [`useNavigation`][use-navigation]

理解这些 API 的区别和交集对于高效和有效的 React Router 开发至关重要。

## URL 考虑因素

在这些工具之间选择的主要标准是你是否希望 URL 改变：

- **希望 URL 改变**：在页面之间导航或转换时，或在某些操作（如创建或删除记录）之后。这确保用户的浏览器历史准确反映他们在应用程序中的旅程。
  - **预期行为**：在许多情况下，当用户点击后退按钮时，他们应该被带到上一页。其他时候，历史条目可能被替换，但 URL 更改仍然很重要。

- **不希望 URL 改变**：对于不会显著改变当前视图的上下文或主要内容的操作。这可能包括更新单个字段或不需要新 URL 或页面重载的次要数据操作。这也适用于使用 fetchers 加载数据的情况，如弹出框、组合框等。

### 当 URL 应该改变时

这些操作通常反映用户上下文或状态的重大变化：

- **创建新记录**：创建新记录后，通常会将用户重定向到专门用于该新记录的页面，他们可以在那里查看或进一步修改它。

- **删除记录**：如果用户在专门用于特定记录的页面上并决定删除它，逻辑上的下一步是将他们重定向到通用页面，如所有记录的列表。

对于这些情况，开发人员应考虑使用 [`<Form>`][form-component] 和 [`useNavigation`][use-navigation] 的组合。这些工具可以协调处理表单提交、调用特定操作、通过组件 props 检索与操作相关的数据，以及分别管理导航。

### 当 URL 不应该改变时

这些操作通常更微妙，不需要用户进行上下文切换：

- **更新单个字段**：也许用户想要更改列表中项目的名称或更新记录的特定属性。这个操作很小，不需要新页面或 URL。

- **从列表中删除记录**：在列表视图中，如果用户删除一个项目，他们可能期望留在列表视图中，只是该项目不再在列表中。

- **在列表视图中创建记录**：向列表添加新项目时，用户通常希望留在该上下文中，看到他们的新项目添加到列表中，而不需要完整的页面转换。

- **为弹出框或组合框加载数据**：为弹出框或组合框加载数据时，用户的上下文保持不变。数据在后台加载并显示在一个小的、自包含的 UI 元素中。

对于这些操作，[`useFetcher`][use-fetcher] 是首选 API。它功能多样，结合了这些 API 的功能，非常适合 URL 应保持不变的任务。

## API 比较

如你所见，这两组 API 有很多相似之处：

| 导航/URL API              | Fetcher API          |
| ------------------------- | -------------------- |
| `<Form>`                  | `<fetcher.Form>`     |
| `actionData`（组件 prop） | `fetcher.data`       |
| `navigation.state`        | `fetcher.state`      |
| `navigation.formAction`   | `fetcher.formAction` |
| `navigation.formData`     | `fetcher.formData`   |

## 示例

### 创建新记录

```tsx filename=app/pages/new-recipe.tsx lines=[16,23-24,29]
import {
  Form,
  redirect,
  useNavigation,
} from "react-router";
import type { Route } from "./+types/new-recipe";

export async function action({
  request,
}: Route.ActionArgs) {
  const formData = await request.formData();
  const errors = await validateRecipeFormData(formData);
  if (errors) {
    return { errors };
  }
  const recipe = await db.recipes.create(formData);
  return redirect(`/recipes/${recipe.id}`);
}

export function NewRecipe({
  actionData,
}: Route.ComponentProps) {
  const { errors } = actionData || {};
  const navigation = useNavigation();
  const isSubmitting =
    navigation.formAction === "/recipes/new";

  return (
    <Form method="post">
      <label>
        标题：
        <input name="title" />
        {errors?.title ? <span>{errors.title}</span> : null}
      </label>
      <label>
        配料：
        <textarea name="ingredients" />
        {errors?.ingredients ? (
          <span>{errors.ingredients}</span>
        ) : null}
      </label>
      <label>
        步骤：
        <textarea name="directions" />
        {errors?.directions ? (
          <span>{errors.directions}</span>
        ) : null}
      </label>
      <button type="submit">
        {isSubmitting ? "保存中..." : "创建食谱"}
      </button>
    </Form>
  );
}
```

该示例利用 [`<Form>`][form-component]、组件 props 和 [`useNavigation`][use-navigation] 来促进直观的记录创建过程。

使用 `<Form>` 确保直接和逻辑的导航。创建记录后，用户自然被引导到新食谱的唯一 URL，强化了他们操作的结果。

组件 props 桥接服务器和客户端，提供关于提交问题的即时反馈。这种快速响应使用户能够毫无阻碍地纠正任何错误。

最后，`useNavigation` 动态反映表单的提交状态。这种微妙的 UI 变化，如切换按钮的标签，向用户保证他们的操作正在被处理。

结合起来，这些 API 提供了结构化导航和反馈的平衡组合。

### 更新记录

现在考虑我们正在查看一个食谱列表，每个项目上都有删除按钮。当用户点击删除按钮时，我们想从数据库中删除食谱并从列表中移除它，而不离开列表。

首先，考虑获取页面上食谱列表的基本路由设置：

```tsx filename=app/pages/recipes.tsx
import type { Route } from "./+types/recipes";

export async function loader({
  request,
}: Route.LoaderArgs) {
  return {
    recipes: await db.recipes.findAll({ limit: 30 }),
  };
}

export default function Recipes({
  loaderData,
}: Route.ComponentProps) {
  const { recipes } = loaderData;
  return (
    <ul>
      {recipes.map((recipe) => (
        <RecipeListItem key={recipe.id} recipe={recipe} />
      ))}
    </ul>
  );
}
```

现在我们来看删除食谱的 action 和渲染列表中每个食谱的组件。

```tsx filename=app/pages/recipes.tsx lines=[10,21,27]
import { useFetcher } from "react-router";
import type { Recipe } from "./recipe.server";
import type { Route } from "./+types/recipes";

export async function action({
  request,
}: Route.ActionArgs) {
  const formData = await request.formData();
  const id = formData.get("id");
  await db.recipes.delete(id);
  return { ok: true };
}

export default function Recipes() {
  return (
    // ...
    // 无关紧要，某处使用了 <RecipeListItem />
  )
}

function RecipeListItem({ recipe }: { recipe: Recipe }) {
  const fetcher = useFetcher();
  const isDeleting = fetcher.state !== "idle";

  return (
    <li>
      <h2>{recipe.title}</h2>
      <fetcher.Form method="post">
        <input type="hidden" name="id" value={recipe.id} />
        <button disabled={isDeleting} type="submit">
          {isDeleting ? "删除中..." : "删除"}
        </button>
      </fetcher.Form>
    </li>
  );
}
```

在这个场景中使用 [`useFetcher`][use-fetcher] 非常合适。我们不想导航离开或刷新整个页面，而是想要就地更新。当用户删除食谱时，`action` 被调用，fetcher 管理相应的状态转换。

这里的关键优势是上下文的维护。删除完成后，用户留在列表上。fetcher 的状态管理能力被利用来提供实时反馈：它在 `"删除中..."` 和 `"删除"` 之间切换，清楚地指示正在进行的过程。

此外，每个 `fetcher` 都有自主管理自己状态的能力，单个列表项上的操作变得独立，确保一个项目上的操作不会影响其他项目（尽管页面数据的重新验证是一个共同关注点，在[网络并发管理][network-concurrency-management]中有介绍）。

本质上，`useFetcher` 为不需要 URL 或导航更改的操作提供了无缝机制，通过提供实时反馈和上下文保留来增强用户体验。

### 标记文章为已读

想象你想在当前用户在页面上待了一段时间并滚动到底部后，标记文章已被阅读。你可以创建一个看起来像这样的 hook：

```tsx
import { useFetcher } from "react-router";

function useMarkAsRead({ articleId, userId }) {
  const marker = useFetcher();

  useSpentSomeTimeHereAndScrolledToTheBottom(() => {
    marker.submit(
      { userId },
      {
        action: `/article/${articleId}/mark-as-read`,
        method: "post",
      },
    );
  });
}
```

### 用户头像详情弹出框

每当你显示用户头像时，你可以添加一个悬停效果，从 loader 获取数据并在弹出框中显示。

```tsx filename=app/pages/user-details.tsx
import { useState, useEffect } from "react";
import { useFetcher } from "react-router";
import type { Route } from "./+types/user-details";

export async function loader({ params }: Route.LoaderArgs) {
  return await fakeDb.user.find({
    where: { id: params.id },
  });
}

type LoaderData = Route.ComponentProps["loaderData"];

function UserAvatar({ partialUser }) {
  const userDetails = useFetcher<LoaderData>();
  const [showDetails, setShowDetails] = useState(false);

  useEffect(() => {
    if (
      showDetails &&
      userDetails.state === "idle" &&
      !userDetails.data
    ) {
      userDetails.load(`/user-details/${partialUser.id}`);
    }
  }, [showDetails, userDetails, partialUser.id]);

  return (
    <div
      onMouseEnter={() => setShowDetails(true)}
      onMouseLeave={() => setShowDetails(false)}
    >
      <img src={partialUser.profileImageUrl} />
      {showDetails ? (
        userDetails.state === "idle" && userDetails.data ? (
          <UserPopup user={userDetails.data} />
        ) : (
          <UserPopupLoading />
        )
      ) : null}
    </div>
  );
}
```

## 总结

React Router 提供了一系列工具来满足各种开发需求。虽然某些功能可能看起来重叠，但每个工具都是针对特定场景设计的。通过理解 `<Form>`、`useFetcher` 和 `useNavigation` 的复杂性和理想应用，以及数据如何通过组件 props 流动，开发人员可以创建更直观、响应更快、更用户友好的 Web 应用程序。

[form-component]: ../api/components/Form
[use-fetcher]: ../api/hooks/useFetcher
[use-navigation]: ../api/hooks/useNavigation
[network-concurrency-management]: ./concurrency
