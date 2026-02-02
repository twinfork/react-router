---
title: 操作
order: 5
---

# 操作

[MODES: data]

## 定义 Action

数据变更通过在路由对象的 `action` 属性上定义的路由 action 完成。当 action 完成时，页面上的所有 loader 数据都会自动重新验证，以保持 UI 与数据同步，无需编写任何代码来实现。

```tsx
import { createBrowserRouter } from "react-router";
import { someApi } from "./api";

let router = createBrowserRouter([
  {
    path: "/projects/:projectId",
    Component: Project,
    action: async ({ request }) => {
      let formData = await request.formData();
      let title = formData.get("title");
      let project = await someApi.updateProject({ title });
      return project;
    },
  },
]);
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

## 访问 Action 数据

Action 可以返回数据，在路由组件中通过 `useActionData` 可用，或在使用 fetcher 时通过 `fetcher.data` 可用。

```tsx
function Project() {
  let actionData = useActionData();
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

---

下一步：[导航](./navigating)

[fetchers]: ../../how-to/fetchers
