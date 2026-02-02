---
title: 导航
order: 6
---

# 导航

[MODES: framework]

## 简介

用户使用 `<Link>`、`<NavLink>`、`<Form>`、`redirect` 和 `useNavigate` 在你的应用中导航。

## NavLink

此组件用于需要渲染活动和等待状态的导航链接。

```tsx
import { NavLink } from "react-router";

export function MyAppNav() {
  return (
    <nav>
      <NavLink to="/" end>
        Home
      </NavLink>
      <NavLink to="/trending" end>
        Trending Concerts
      </NavLink>
      <NavLink to="/concerts">All Concerts</NavLink>
      <NavLink to="/account">Account</NavLink>
    </nav>
  );
}
```

`NavLink` 为不同状态渲染默认的 class 名称，便于使用 CSS 进行样式设置：

```css
a.active {
  color: red;
}

a.pending {
  animate: pulse 1s infinite;
}

a.transitioning {
  /* css transition 正在运行 */
}
```

它还在 `className`、`style` 和 `children` 上有回调 props，带有状态用于内联样式或条件渲染：

```tsx
// className
<NavLink
  to="/messages"
  className={({ isActive, isPending, isTransitioning }) =>
    [
      isPending ? "pending" : "",
      isActive ? "active" : "",
      isTransitioning ? "transitioning" : "",
    ].join(" ")
  }
>
  Messages
</NavLink>
```

```tsx
// style
<NavLink
  to="/messages"
  style={({ isActive, isPending, isTransitioning }) => {
    return {
      fontWeight: isActive ? "bold" : "",
      color: isPending ? "red" : "black",
      viewTransitionName: isTransitioning ? "slide" : "",
    };
  }}
>
  Messages
</NavLink>
```

```tsx
// children
<NavLink to="/tasks">
  {({ isActive, isPending, isTransitioning }) => (
    <span className={isActive ? "active" : ""}>Tasks</span>
  )}
</NavLink>
```

## Link

当链接不需要活动样式时使用 `<Link>`：

```tsx
import { Link } from "react-router";

export function LoggedOutMessage() {
  return (
    <p>
      You've been logged out.{" "}
      <Link to="/login">Login again</Link>
    </p>
  );
}
```

## Form

Form 组件可用于使用用户提供的 `URLSearchParams` 进行导航。

```tsx
<Form action="/search">
  <input type="text" name="q" />
</Form>
```

如果用户在输入框中输入 "journey" 并提交，他们将导航到：

```
/search?q=journey
```

带有 `<Form method="post" />` 的表单也会导航到 action prop，但会将数据作为 `FormData` 而不是 `URLSearchParams` 提交。然而，更常见的是使用 `useFetcher()` 来 POST 表单数据。参见[使用 Fetcher](../../how-to/fetchers)。

## redirect

在路由 loader 和 action 内部，你可以返回 `redirect` 到另一个 URL。

```tsx
import { redirect } from "react-router";

export async function loader({ request }) {
  let user = await getUser(request);
  if (!user) {
    return redirect("/login");
  }
  return { userName: user.name };
}
```

在创建新记录后重定向到它是很常见的：

```tsx
import { redirect } from "react-router";

export async function action({ request }) {
  let formData = await request.formData();
  let project = await createProject(formData);
  return redirect(`/projects/${project.id}`);
}
```

## useNavigate

此 Hook 允许程序员在用户没有交互的情况下将用户导航到新页面。应该不常使用此 Hook。建议尽可能使用本指南中的其他 API。

将 `useNavigate` 的使用保留在用户*没有*交互但你需要导航的情况下，例如：

- 在不活动后将他们登出
- 定时 UI，如测验等

```tsx
import { useNavigate } from "react-router";

export function useLogoutAfterInactivity() {
  let navigate = useNavigate();

  useFakeInactivityHook(() => {
    navigate("/logout");
  });
}
```

---

下一步：[等待状态 UI](./pending-ui)
