---
title: 会话和 Cookies
---

# 会话和 Cookies（Sessions and Cookies）

[MODES: framework, data]

## 会话（Sessions）

会话是网站的重要组成部分，允许服务器识别来自同一人的请求，特别是在涉及服务端表单验证或页面上没有 JavaScript 时。会话是许多允许用户"登录"的网站的基本构建块，包括社交、电子商务、商业和教育网站。

使用 React Router 作为框架时，会话在 `loader` 和 `action` 方法中按路由管理（而不是像 express 中间件那样），使用"会话存储"对象（实现 [`SessionStorage`][session-storage] 接口）。会话存储了解如何解析和生成 cookies，以及如何在数据库或文件系统中存储会话数据。

### 使用会话

这是一个 cookie 会话存储的示例：

```ts filename=app/sessions.server.ts
import { createCookieSessionStorage } from "react-router";

type SessionData = {
  userId: string;
};

type SessionFlashData = {
  error: string;
};

const { getSession, commitSession, destroySession } =
  createCookieSessionStorage<SessionData, SessionFlashData>(
    {
      // 来自 `createCookie` 的 Cookie 或创建 Cookie 的选项
      cookie: {
        name: "__session",

        // 以下都是可选的
        domain: "reactrouter.com",
        // Expires 也可以设置（尽管组合使用时 maxAge 会覆盖它）。
        // 注意不推荐此方法，因为 `new Date` 只在每次服务器部署时创建一个日期，
        // 而不是未来的动态日期！
        //
        // expires: new Date(Date.now() + 60_000),
        httpOnly: true,
        maxAge: 60,
        path: "/",
        sameSite: "lax",
        secrets: ["s3cret1"],
        secure: true,
      },
    },
  );

export { getSession, commitSession, destroySession };
```

我们建议在 `app/sessions.server.ts` 中设置会话存储对象，以便所有需要访问会话数据的路由都可以从同一位置导入。

会话存储对象的输入/输出是 HTTP cookies。`getSession()` 从传入请求的 `Cookie` 头中检索当前会话，`commitSession()`/`destroySession()` 为传出响应提供 `Set-Cookie` 头。

你将在 `loader` 和 `action` 函数中使用这些方法来访问会话。

使用 `getSession` 检索会话后，返回的会话对象有一些方法和属性：

```tsx
export async function action({
  request,
}: ActionFunctionArgs) {
  const session = await getSession(
    request.headers.get("Cookie"),
  );
  session.get("foo");
  session.has("bar");
  // 等等
}
```

有关会话对象上所有可用方法，请参阅 [Session API][session-api]。

### 登录表单示例

登录表单可能看起来像这样：

```tsx filename=app/routes/login.tsx lines=[4-7,12-14,16,22,25,33-35,46,51,56,61]
import { data, redirect } from "react-router";
import type { Route } from "./+types/login";

import {
  getSession,
  commitSession,
} from "../sessions.server";

export async function loader({
  request,
}: Route.LoaderArgs) {
  const session = await getSession(
    request.headers.get("Cookie"),
  );

  if (session.has("userId")) {
    // 如果已登录则重定向到首页。
    return redirect("/");
  }

  return data(
    { error: session.get("error") },
    {
      headers: {
        "Set-Cookie": await commitSession(session),
      },
    },
  );
}

export async function action({
  request,
}: Route.ActionArgs) {
  const session = await getSession(
    request.headers.get("Cookie"),
  );
  const form = await request.formData();
  const username = form.get("username");
  const password = form.get("password");

  const userId = await validateCredentials(
    username,
    password,
  );

  if (userId == null) {
    session.flash("error", "用户名/密码无效");

    // 带错误重定向回登录页面。
    return redirect("/login", {
      headers: {
        "Set-Cookie": await commitSession(session),
      },
    });
  }

  session.set("userId", userId);

  // 登录成功，将他们发送到首页。
  return redirect("/", {
    headers: {
      "Set-Cookie": await commitSession(session),
    },
  });
}

export default function Login({
  loaderData,
}: Route.ComponentProps) {
  const { error } = loaderData;

  return (
    <div>
      {error ? <div className="error">{error}</div> : null}
      <form method="POST">
        <div>
          <p>请登录</p>
        </div>
        <label>
          用户名：
          <input type="text" name="username" />
        </label>
        <label>
          密码： <input type="password" name="password" />
        </label>
      </form>
    </div>
  );
}
```

登出表单可能看起来像这样：

```tsx filename=app/routes/logout.tsx
import {
  getSession,
  destroySession,
} from "../sessions.server";
import type { Route } from "./+types/logout";

export async function action({
  request,
}: Route.ActionArgs) {
  const session = await getSession(
    request.headers.get("Cookie"),
  );
  return redirect("/login", {
    headers: {
      "Set-Cookie": await destroySession(session),
    },
  });
}

export default function LogoutRoute() {
  return (
    <>
      <p>你确定要登出吗？</p>
      <Form method="post">
        <button>登出</button>
      </Form>
      <Link to="/">算了</Link>
    </>
  );
}
```

<docs-warning>重要的是在 `action` 中而不是 `loader` 中执行登出（或任何变更操作）。否则你会让用户面临[跨站请求伪造][csrf]攻击。</docs-warning>

### 会话注意事项

由于嵌套路由的存在，可以调用多个 loaders 来构建单个页面。当使用 `session.flash()` 或 `session.unset()` 时，你需要确保请求中没有其他 loaders 想要读取它，否则你会遇到竞态条件。通常如果你使用 flash，你会希望有一个单独的 loader 来读取它，如果另一个 loader 想要 flash 消息，为该 loader 使用不同的键。

### 创建自定义会话存储

如果需要，React Router 可以轻松地将会话存储在你自己的数据库中。[`createSessionStorage()`][create-session-storage] API 需要一个 `cookie`（用于创建 cookie 的选项，参见 [cookies][cookies]）和一组用于管理会话数据的创建、读取、更新和删除（CRUD）方法。cookie 用于持久化会话 ID。

- `createData` 将在初始会话创建时从 `commitSession` 调用，当 cookie 中不存在会话 ID 时
- `readData` 将在 cookie 中存在会话 ID 时从 `getSession` 调用
- `updateData` 将在 cookie 中已存在会话 ID 时从 `commitSession` 调用
- `deleteData` 从 `destroySession` 调用

以下示例展示了如何使用通用数据库客户端执行此操作：

```ts
import { createSessionStorage } from "react-router";

function createDatabaseSessionStorage({
  cookie,
  host,
  port,
}) {
  // 配置你的数据库客户端...
  const db = createDatabaseClient(host, port);

  return createSessionStorage({
    cookie,
    async createData(data, expires) {
      // `expires` 是一个日期，在此之后数据应被视为无效。
      // 你可以用它以某种方式使数据失效或
      // 自动从数据库中清除此记录。
      const id = await db.insert(data);
      return id;
    },
    async readData(id) {
      return (await db.select(id)) || null;
    },
    async updateData(id, data, expires) {
      await db.update(id, data);
    },
    async deleteData(id) {
      await db.delete(id);
    },
  });
}
```

然后你可以这样使用它：

```ts
const { getSession, commitSession, destroySession } =
  createDatabaseSessionStorage({
    host: "localhost",
    port: 1234,
    cookie: {
      name: "__session",
      sameSite: "lax",
    },
  });
```

`createData` 和 `updateData` 的 `expires` 参数与 cookie 本身过期且不再有效的 `Date` 相同。你可以使用此信息自动从数据库中清除会话记录以节省空间，或确保你不会为旧的、过期的 cookies 返回任何数据。

### 其他会话工具

如果需要，还有其他几个会话工具可用：

- [`isSession`][is-session]
- [`createMemorySessionStorage`][create-memory-session-storage]
- [`createSession`][create-session]（自定义存储）
- [`createFileSessionStorage`][create-file-session-storage]（node）
- [`createWorkersKVSessionStorage`][create-workers-kv-session-storage]（Cloudflare Workers）
- [`createArcTableSessionStorage`][create-arc-table-session-storage]（architect，Amazon DynamoDB）

## Cookies

[cookie][cookie] 是服务器在 HTTP 响应中发送给用户的一小段信息，用户的浏览器会在后续请求中发送回来。这种技术是许多交互式网站的基本构建块，它添加了状态，以便你可以构建身份验证（参见[会话][sessions]）、购物车、用户偏好以及许多其他需要记住谁"已登录"的功能。

React Router 的 [`Cookie` 接口][cookie-api]为 cookie 元数据提供了一个逻辑的、可重用的容器。

### 使用 cookies

虽然你可以手动创建这些 cookies，但更常见的是使用[会话存储][sessions]。

在 React Router 中，你通常会在 `loader` 和/或 `action` 函数中使用 cookies，因为这些是你需要读取和写入数据的地方。

假设你的电子商务网站上有一个横幅，提示用户查看你目前正在促销的商品。横幅横跨首页顶部，并包含一个按钮，允许用户关闭横幅，这样他们至少在一周内不会再看到它。

首先，创建一个 cookie：

```ts filename=app/cookies.server.ts
import { createCookie } from "react-router";

export const userPrefs = createCookie("user-prefs", {
  maxAge: 604_800, // 一周
});
```

然后，你可以 `import` cookie 并在 `loader` 和/或 `action` 中使用它。在这种情况下，`loader` 只是检查用户偏好的值，以便你可以在组件中使用它来决定是否渲染横幅。当点击按钮时，`<form>` 调用服务器上的 `action` 并重新加载没有横幅的页面。

### 用户偏好示例

```tsx filename=app/routes/home.tsx lines=[4,9-11,18-20,29]
import { Link, Form, redirect } from "react-router";
import type { Route } from "./+types/home";

import { userPrefs } from "../cookies.server";

export async function loader({
  request,
}: Route.LoaderArgs) {
  const cookieHeader = request.headers.get("Cookie");
  const cookie =
    (await userPrefs.parse(cookieHeader)) || {};
  return { showBanner: cookie.showBanner };
}

export async function action({
  request,
}: Route.ActionArgs) {
  const cookieHeader = request.headers.get("Cookie");
  const cookie =
    (await userPrefs.parse(cookieHeader)) || {};
  const bodyParams = await request.formData();

  if (bodyParams.get("bannerVisibility") === "hidden") {
    cookie.showBanner = false;
  }

  return redirect("/", {
    headers: {
      "Set-Cookie": await userPrefs.serialize(cookie),
    },
  });
}

export default function Home({
  loaderData,
}: Route.ComponentProps) {
  return (
    <div>
      {loaderData.showBanner ? (
        <div>
          <Link to="/sale">不要错过我们的促销！</Link>
          <Form method="post">
            <input
              type="hidden"
              name="bannerVisibility"
              value="hidden"
            />
            <button type="submit">隐藏</button>
          </Form>
        </div>
      ) : null}
      <h1>欢迎！</h1>
    </div>
  );
}
```

### Cookie 属性

Cookies 有[几个属性][cookie-attrs]控制它们何时过期、如何访问以及发送到哪里。这些属性中的任何一个都可以在 `createCookie(name, options)` 中指定，或者在生成 `Set-Cookie` 头时在 `serialize()` 期间指定。

```ts
const cookie = createCookie("user-prefs", {
  // 这些是此 cookie 的默认值。
  path: "/",
  sameSite: "lax",
  httpOnly: true,
  secure: true,
  expires: new Date(Date.now() + 60_000),
  maxAge: 60,
});

// 你可以使用默认值：
cookie.serialize(userPrefs);

// 或根据需要覆盖单个值：
cookie.serialize(userPrefs, { sameSite: "strict" });
```

请阅读[有关这些属性的更多信息][cookie-attrs]以更好地了解它们的作用。

### 签名 cookies

可以对 cookie 进行签名，以便在收到时自动验证其内容。由于伪造 HTTP 头相对容易，这对于你不希望有人能够伪造的任何信息（如身份验证信息，参见[会话][sessions]）来说是个好主意。

要签名 cookie，在首次创建 cookie 时提供一个或多个 `secrets`：

```ts
const cookie = createCookie("user-prefs", {
  secrets: ["s3cret1"],
});
```

具有一个或多个 `secrets` 的 cookies 将以确保 cookie 完整性的方式存储和验证。

可以通过将新密钥添加到 `secrets` 数组的前面来轮换密钥。使用旧密钥签名的 cookies 仍将在 `cookie.parse()` 中成功解码，最新的密钥（数组中的第一个）将始终用于签名在 `cookie.serialize()` 中创建的传出 cookies。

```ts filename=app/cookies.server.ts
export const cookie = createCookie("user-prefs", {
  secrets: ["n3wsecr3t", "olds3cret"],
});
```

```tsx filename=app/routes/my-route.tsx
import { data } from "react-router";
import { cookie } from "../cookies.server";
import type { Route } from "./+types/my-route";

export async function loader({
  request,
}: Route.LoaderArgs) {
  const oldCookie = request.headers.get("Cookie");
  // oldCookie 可能是用 "olds3cret" 签名的，但仍然可以正常解析
  const value = await cookie.parse(oldCookie);

  return data("...", {
    headers: {
      // Set-Cookie 用 "n3wsecr3t" 签名
      "Set-Cookie": await cookie.serialize(value),
    },
  });
}
```

### 其他 cookie 工具

如果需要，还有其他几个 cookie 工具可用：

- [`isCookie`][is-cookie]
- [`createCookie`][create-cookie]

要了解有关每个属性的更多信息，请参阅 [MDN Set-Cookie 文档][cookie-attrs]。

[csrf]: https://developer.mozilla.org/en-US/docs/Glossary/CSRF
[cookies]: #cookies
[sessions]: #sessions
[session-storage]: https://api.reactrouter.com/v7/interfaces/react_router.SessionStorage
[session-api]: https://api.reactrouter.com/v7/interfaces/react_router.Session
[is-session]: https://api.reactrouter.com/v7/functions/react_router.isSession
[cookie-api]: https://api.reactrouter.com/v7/interfaces/react_router.Cookie
[create-session-storage]: https://api.reactrouter.com/v7/functions/react_router.createSessionStorage
[create-session]: https://api.reactrouter.com/v7/functions/react_router.createSession
[create-memory-session-storage]: https://api.reactrouter.com/v7/functions/react_router.createMemorySessionStorage
[create-file-session-storage]: https://api.reactrouter.com/v7/functions/_react_router_node.createFileSessionStorage
[create-workers-kv-session-storage]: https://api.reactrouter.com/v7/functions/_react_router_cloudflare.createWorkersKVSessionStorage
[create-arc-table-session-storage]: https://api.reactrouter.com/v7/functions/_react_router_architect.createArcTableSessionStorage
[cookie]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies
[cookie-attrs]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#attributes
[is-cookie]: https://api.reactrouter.com/v7/functions/react_router.isCookie
[create-cookie]: https://api.reactrouter.com/v7/functions/react_router.createCookie
