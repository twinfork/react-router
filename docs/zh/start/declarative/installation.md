---
title: 安装
order: 1
---

# 安装

[MODES: declarative]

## 简介

你可以从 Vite 的 React 模板开始并选择 "React"，或者以你喜欢的方式启动应用程序。

```shellscript nonumber
npx create-vite@latest
```

接下来从 npm 安装 React Router：

```shellscript nonumber
npm i react-router
```

最后，在你的应用程序周围渲染一个 `<BrowserRouter>`：

```tsx lines=[3,9-11]
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router";
import App from "./app";

const root = document.getElementById("root");

ReactDOM.createRoot(root).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>,
);
```

---

下一步：[路由](./routing)
