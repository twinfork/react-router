---
title: useBlocker
---

# useBlocker

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useBlocker.html)

允许应用程序阻止 SPA 内的导航，并向用户显示确认对话框以确认导航。主要用于避免丢失未完成的表单数据。此功能不处理硬刷新或跨域导航。

该 Hook 返回的 [`Blocker`](https://api.reactrouter.com/v7/types/react_router.Blocker.html) 对象具有以下属性：

- **`state`**
  - `unblocked` - 阻止器处于空闲状态，未阻止任何导航
  - `blocked` - 阻止器已阻止导航
  - `proceeding` - 阻止器正在从被阻止的导航中继续前进
- **`location`**
  - 当处于 `blocked` 状态时，这表示我们阻止导航到的 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html)。当处于 `proceeding` 状态时，这是调用 `blocker.proceed()` 后正在导航到的位置。
- **`proceed()`**
  - 当处于 `blocked` 状态时，你可以调用 `blocker.proceed()` 继续前往被阻止的位置。
- **`reset()`**
  - 当处于 `blocked` 状态时，你可以调用 `blocker.reset()` 将阻止器返回到 `unblocked` 状态，并让用户留在当前位置。

```tsx
// 布尔值版本
let blocker = useBlocker(value !== "");

// 函数版本
let blocker = useBlocker(
  ({ currentLocation, nextLocation, historyAction }) =>
    value !== "" &&
    currentLocation.pathname !== nextLocation.pathname,
);
```

## 签名

```tsx
function useBlocker(
  shouldBlock: boolean | BlockerFunction,
): Blocker;
```

## 参数

### shouldBlock

布尔值或返回布尔值的函数，指示是否应阻止导航。函数格式接收一个包含潜在导航的 `currentLocation`、`nextLocation` 和 `historyAction` 的对象参数。

## 返回值

一个具有状态和重置功能的 [`Blocker`](https://api.reactrouter.com/v7/types/react_router.Blocker.html) 对象

## 示例

```tsx
import { useCallback, useState } from "react";
import { BlockerFunction, useBlocker } from "react-router";

export function ImportantForm() {
  const [value, setValue] = useState("");

  const shouldBlock = useCallback<BlockerFunction>(
    () => value !== "",
    [value],
  );
  const blocker = useBlocker(shouldBlock);

  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        setValue("");
        if (blocker.state === "blocked") {
          blocker.proceed();
        }
      }}
    >
      <input
        name="data"
        value={value}
        onChange={(e) => setValue(e.target.value)}
      />

      <button type="submit">保存</button>

      {blocker.state === "blocked" ? (
        <>
          <p style={{ color: "red" }}>已阻止上次导航到</p>
          <button
            type="button"
            onClick={() => blocker.proceed()}
          >
            让我通过
          </button>
          <button
            type="button"
            onClick={() => blocker.reset()}
          >
            让我留在这里
          </button>
        </>
      ) : blocker.state === "proceeding" ? (
        <p style={{ color: "orange" }}>
          正在通过被阻止的导航
        </p>
      ) : (
        <p style={{ color: "green" }}>阻止器当前未阻止</p>
      )}
    </form>
  );
}
```
