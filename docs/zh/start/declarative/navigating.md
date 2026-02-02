---
title: 导航
order: 3
---

# 导航

[MODES: declarative]

## 简介

用户使用 `<Link>`、`<NavLink>` 和 `useNavigate` 在你的应用中导航。

## NavLink

此组件用于需要渲染活动状态的导航链接。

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

每当 `NavLink` 处于活动状态时，它会自动有一个 `.active` class 名称，便于使用 CSS 进行样式设置：

```css
a.active {
  color: red;
}
```

它还在 `className`、`style` 和 `children` 上有回调 props，带有活动状态用于内联样式或条件渲染：

```tsx
// className
<NavLink
  to="/messages"
  className={({ isActive }) =>
    isActive ? "text-red-500" : "text-black"
  }
>
  Messages
</NavLink>
```

```tsx
// style
<NavLink
  to="/messages"
  style={({ isActive }) => ({
    color: isActive ? "red" : "black",
  })}
>
  Messages
</NavLink>
```

```tsx
// children
<NavLink to="/message">
  {({ isActive }) => (
    <span className={isActive ? "active" : ""}>
      {isActive ? "👉" : ""} Tasks
    </span>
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

## useNavigate

此 Hook 允许程序员在用户没有交互的情况下将用户导航到新页面。

对于正常导航，最好使用 `Link` 或 `NavLink`。它们提供更好的默认用户体验，如键盘事件、无障碍标签、"在新窗口中打开"、右键上下文菜单等。

将 `useNavigate` 的使用保留在用户*没有*交互但你需要导航的情况下，例如：

- 表单提交完成后
- 在不活动后将他们登出
- 定时 UI，如测验等

```tsx
import { useNavigate } from "react-router";

export function LoginPage() {
  let navigate = useNavigate();

  return (
    <>
      <MyHeader />
      <MyLoginForm
        onSuccess={() => {
          navigate("/dashboard");
        }}
      />
      <MyFooter />
    </>
  );
}
```

---

下一步：[URL 值](./url-values)
