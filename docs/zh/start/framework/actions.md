---
title: 操作
order: 6
---

# 操作

[MODES: framework]

## 简介

数据变更通过路由 action 完成。当 action 完成时，页面上的所有 loader 数据都会自动重新验证，以保持 UI 与数据同步，无需编写任何代码来实现。

使用 `action` 定义的路由 action 仅在服务器上调用，而使用 `clientAction` 定义的 action 在浏览器中运行。

## 客户端 Action

客户端 action 仅在浏览器中运行，当两者都定义时，它优先于服务器 action。

```tsx filename=app/project.tsx
// route('/projects/:projectId', './project.tsx')
import type { Route } from "./+types/project";
import { Form } from "react-router";
import { someApi } from "./api";

export async function clientAction({
  request,
}: Route.ClientActionArgs) {
  let formData = await request.formData();
  let title = formData.get("title");
  let project = await someApi.updateProject({ title });
  return project;
}

export default function Project({
  actionData,
}: Route.ComponentProps) {
  return (
    <div>
      <h1>Project</h1>
      <Form method="post">
        <input type="text" name="title" />
        <button type="submit">Submit</button>
      </Form>
      {actionData ? (
        <p>{actionData.title} updated</p>
      ) : null}
    </div>
  );
}
```

## 服务器 Action

服务器 action 仅在服务器上运行，并从客户端包中移除。

```tsx filename=app/project.tsx
// route('/projects/:projectId', './project.tsx')
import type { Route } from "./+types/project";
import { Form } from "react-router";
import { fakeDb } from "../db";

export async function action({
  request,
}: Route.ActionArgs) {
  let formData = await request.formData();
  let title = formData.get("title");
  let project = await fakeDb.updateProject({ title });
  return project;
}

export default function Project({
  actionData,
}: Route.ComponentProps) {
  return (
    <div>
      <h1>Project</h1>
      <Form method="post">
        <input type="text" name="title" />
        <button type="submit">Submit</button>
      </Form>
      {actionData ? (
        <p>{actionData.title} updated</p>
      ) : null}
    </div>
  );
}
```

## 调用 Action

Action 通过 `<Form>` 声明式调用，通过 `useSubmit`（或 `<fetcher.Form>` 和 `fetcher.submit`）命令式调用，通过引用路由的路径和 "post" 方法。

### 使用 Form 调用 action

```tsx
import { Form } from "react-router";

function SomeComponent() {
  return (
    <Form action="/projects/123" method="post">
      <input type="text" name="title" />
      <button type="submit">Submit</button>
    </Form>
  );
}
```

这将导致导航，并在浏览器历史记录中添加新条目。

### 使用 useSubmit 调用 action

你可以使用 `useSubmit` 命令式地向 action 提交表单数据。

```tsx
import { useCallback } from "react";
import { useSubmit } from "react-router";
import { useFakeTimer } from "fake-lib";

function useQuizTimer() {
  let submit = useSubmit();

  let cb = useCallback(() => {
    submit(
      { quizTimedOut: true },
      { action: "/end-quiz", method: "post" },
    );
  }, []);

  let tenMinutes = 10 * 60 * 1000;
  useFakeTimer(tenMinutes, cb);
}
```

这将导致导航，并在浏览器历史记录中添加新条目。

### 使用 fetcher 调用 action

Fetcher 允许你向 action（和 loader）提交数据而不导致导航（浏览器历史记录中没有新条目）。

```tsx
import { useFetcher } from "react-router";

function Task() {
  let fetcher = useFetcher();
  let busy = fetcher.state !== "idle";

  return (
    <fetcher.Form method="post" action="/update-task/123">
      <input type="text" name="title" />
      <button type="submit">
        {busy ? "Saving..." : "Save"}
      </button>
    </fetcher.Form>
  );
}
```

它们也有命令式的 `submit` 方法。

```tsx
fetcher.submit(
  { title: "New Title" },
  { action: "/update-task/123", method: "post" },
);
```

有关更多信息，请参阅[使用 Fetcher][fetchers] 指南。

---

下一步：[导航](./navigating)

[fetchers]: ../../how-to/fetchers
[data]: ../../api/react-router/data
