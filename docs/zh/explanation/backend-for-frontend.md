---
title: 前端的后端
---

# 前端的后端（Backend For Frontend）

[MODES: framework]

<br/>
<br/>

虽然 React Router 可以作为你的全栈应用程序，但它也完美适配"前端的后端"架构。

BFF 策略采用一个 Web 服务器，其职责范围是服务前端 Web 应用并将其连接到所需的服务：你的数据库、邮件服务、任务队列、现有的后端 API（REST、GraphQL）等。你的 UI 不是直接从浏览器集成到这些服务，而是连接到 BFF，由 BFF 连接到你的服务。

成熟的应用程序已经有大量用 Ruby、Elixir、PHP 等编写的后端应用代码，没有理由为了获得 React Router 的好处而将所有代码迁移到服务端 JavaScript 运行时。相反，你可以将 React Router 应用作为前端的后端。

你可以直接在 loaders 和 actions 中使用 `fetch` 访问你的后端。

```tsx lines=[7,13,17]
import escapeHtml from "escape-html";

export async function loader() {
  const apiUrl = "https://api.example.com/some-data.json";
  const res = await fetch(apiUrl, {
    headers: {
      Authorization: `Bearer ${process.env.API_TOKEN}`,
    },
  });

  const data = await res.json();

  const prunedData = data.map((record) => {
    return {
      id: record.id,
      title: record.title,
      formattedBody: escapeHtml(record.content),
    };
  });
  return { prunedData };
}
```

与直接从浏览器获取相比，这种方法有几个好处。上面高亮的行展示了你可以：

1. 简化第三方集成，将令牌和密钥保留在客户端包之外
2. 精简数据以减少网络传输的 kB 数，显著加速你的应用
3. 将大量代码从浏览器包移到服务器，如 `escapeHtml`，这会加速你的应用。此外，将代码移到服务器通常使代码更易于维护，因为服务端代码不需要担心异步操作的 UI 状态

再次强调，React Router 可以通过服务端 JavaScript API 直接与数据库和其他服务通信，作为你唯一的服务器使用，但它也完美地作为前端的后端工作。继续保留你现有的 API 服务器用于应用逻辑，让 React Router 将 UI 连接到它。
