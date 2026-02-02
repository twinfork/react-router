---
title: 测试
order: 9
---

# 测试

[MODES: framework, data]

## 简介

当组件使用 `useLoaderData`、`<Link>` 等时，它们需要在 React Router 应用的上下文中渲染。`createRoutesStub` 函数创建该上下文以便隔离测试组件。

考虑一个依赖 `useActionData` 的登录表单组件：

```tsx
import { useActionData } from "react-router";

export function LoginForm() {
  const actionData = useActionData();
  const errors = actionData?.errors;
  return (
    <Form method="post">
      <label>
        <input type="text" name="username" />
        {errors?.username && <div>{errors.username}</div>}
      </label>

      <label>
        <input type="password" name="password" />
        {errors?.password && <div>{errors.password}</div>}
      </label>

      <button type="submit">Login</button>
    </Form>
  );
}
```

我们可以使用 `createRoutesStub` 测试这个组件。它接受一个对象数组，这些对象类似于带有 loader、action 和组件的路由模块。

```tsx
import { createRoutesStub } from "react-router";
import {
  render,
  screen,
  waitFor,
} from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { LoginForm } from "./LoginForm";

test("LoginForm renders error messages", async () => {
  const USER_MESSAGE = "Username is required";
  const PASSWORD_MESSAGE = "Password is required";

  const Stub = createRoutesStub([
    {
      path: "/login",
      Component: LoginForm,
      action() {
        return {
          errors: {
            username: USER_MESSAGE,
            password: PASSWORD_MESSAGE,
          },
        };
      },
    },
  ]);

  // 在 "/login" 渲染应用 stub
  render(<Stub initialEntries={["/login"]} />);

  // 模拟交互
  userEvent.click(screen.getByText("Login"));
  await waitFor(() => screen.findByText(USER_MESSAGE));
  await waitFor(() => screen.findByText(PASSWORD_MESSAGE));
});
```

## 与框架模式类型一起使用

需要注意的是，`createRoutesStub` 是为应用中依赖上下文路由信息（即 `loaderData`、`actionData`、`matches`）的可复用组件进行*单元*测试而设计的。这些组件通常通过 Hook（`useLoaderData`、`useActionData`、`useMatches`）或通过从祖先路由组件传递的 props 获取此信息。我们**强烈**建议将 `createRoutesStub` 的使用限制在这些类型的可复用组件的单元测试中。

`createRoutesStub` _不是为_（并且可以说与之不兼容）使用框架模式中可用的 [`Route.*`](../../explanation/type-safety) 类型直接测试路由组件而设计的。这是因为 `Route.*` 类型是从你的实际应用派生的——包括真实的 `loader`/`action` 函数以及路由树结构（定义了 `matches` 类型）。当你使用 `createRoutesStub` 时，你是根据传递给 `createRoutesStub` 的路由树为 `loaderData`、`actionData` 甚至 `matches` 提供存根值。因此，类型不会与 `Route.*` 类型对齐，你在尝试在路由存根中使用路由组件时会遇到类型问题。

```tsx filename=routes/login.tsx
export default function Login({
  actionData,
}: Route.ComponentProps) {
  return <Form method="post">...</Form>;
}
```

```tsx filename=routes/login.test.tsx
import LoginRoute from "./login";

test("LoginRoute renders error messages", async () => {
  const Stub = createRoutesStub([
    {
      path: "/login",
      Component: LoginRoute,
      // ^ ❌ 属性 'matches' 的类型不兼容。
      action() {
        /*...*/
      },
    },
  ]);

  // ...
});
```

如果你尝试这样设置测试，这些类型错误通常是准确的。只要你的存根 `loader`/`action` 函数与你的真实实现匹配，那么 `loaderData`/`actionData` 的类型就会是正确的，但如果它们不同，你的类型就会欺骗你。

`matches` 更复杂，因为你通常不会存根所有祖先路由。在这个例子中，没有 `root` 路由，所以 `matches` 只会包含你的测试路由，而在运行时它会包含根路由和任何其他祖先。没有很好的方法可以自动将类型生成的类型与测试中的运行时类型对齐。

因此，如果你需要测试路由级别的组件，我们建议你通过集成/E2E 测试（Playwright、Cypress 等）针对运行中的应用进行测试，因为当你测试整个路由时，你已经超出了单元测试的范围。

如果你*需要*针对路由编写单元测试，你可以在测试中添加 `@ts-expect-error` 注释来消除 TypeScript 错误：

```tsx
const Stub = createRoutesStub([
  {
    path: "/login",
    // @ts-expect-error: `matches` 在测试代码和应用代码之间不会对齐
    Component: LoginRoute,
    action() {
      /*...*/
    },
  },
]);
```
