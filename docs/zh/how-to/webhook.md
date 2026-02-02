---
title: Webhook
# 可以快速制作一个关于创建 webhook 的操作指南，这是从另一个文档复制粘贴的，需要先审查
hidden: true
---

# Webhook

资源路由可用于处理 webhook。例如，你可以创建一个 webhook，当新提交推送到仓库时接收来自 GitHub 的通知：

```tsx
import type { Route } from "./+types/github";

import crypto from "node:crypto";

export const action = async ({
  request,
}: Route.ActionArgs) => {
  if (request.method !== "POST") {
    return Response.json(
      { message: "Method not allowed" },
      {
        status: 405,
      },
    );
  }
  const payload = await request.json();

  /* 验证 webhook */
  const signature = request.headers.get(
    "X-Hub-Signature-256",
  );
  const generatedSignature = `sha256=${crypto
    .createHmac("sha256", process.env.GITHUB_WEBHOOK_SECRET)
    .update(JSON.stringify(payload))
    .digest("hex")}`;
  if (signature !== generatedSignature) {
    return Response.json(
      { message: "Signature mismatch" },
      {
        status: 401,
      },
    );
  }

  /* 处理 webhook（例如，将后台作业加入队列） */

  return Response.json({ success: true });
};
```
