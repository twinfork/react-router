---
title: usePrompt
unstable: true
---

# unstable_usePrompt

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/dom/lib.tsx
-->

[MODES: framework, data]

<br />
<br />

<docs-warning>此 API 是实验性的，可能会在次要/补丁版本中发生破坏性更改。请谨慎使用，并**非常**密切关注发布说明中的相关更改。</docs-warning>

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.unstable_usePrompt.html)

[`useBlocker`](../hooks/useBlocker) 的包装器，用于向用户显示 [`window.confirm`](https://developer.mozilla.org/en-US/docs/Web/API/Window/confirm) 提示，而不是使用 [`useBlocker`](../hooks/useBlocker) 构建自定义 UI。

`unstable_` 标志不会被移除，因为这种技术有很多粗糙的边缘，并且如果用户在确认打开时点击额外的后退/前进导航，在不同浏览器中的行为会非常不同（有时是不正确的）。使用风险自负。

```tsx
function ImportantForm() {
  let [value, setValue] = React.useState("");

  // 当数据已输入到输入框时阻止导航到其他地方
  unstable_usePrompt({
    message: "你确定吗？",
    when: ({ currentLocation, nextLocation }) =>
      value !== "" &&
      currentLocation.pathname !== nextLocation.pathname,
  });

  return (
    <Form method="post">
      <label>
        输入一些重要数据：
        <input
          name="data"
          value={value}
          onChange={(e) => setValue(e.target.value)}
        />
      </label>
      <button type="submit">保存</button>
    </Form>
  );
}
```

## 签名

```tsx
function usePrompt({
  when,
  message,
}: {
  when: boolean | BlockerFunction;
  message: string;
}): void;
```

## 参数

### options.message

在确认对话框中显示的消息。

### options.when

布尔值或返回布尔值的函数，指示是否阻止导航。如果提供函数，它将接收一个包含 `currentLocation` 和 `nextLocation` 属性的对象。

## 返回值

无返回值。
