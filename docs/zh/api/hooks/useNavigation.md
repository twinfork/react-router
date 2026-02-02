---
title: useNavigation
---

# useNavigation

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑下面文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useNavigation.html)

返回当前的 [`Navigation`](https://api.reactrouter.com/v7/types/react_router.Navigation.html)，当没有导航正在进行时默认为"空闲"导航。你可以使用它来渲染待处理的 UI（如全局加载器）或从表单导航中读取 [`FormData`](https://developer.mozilla.org/en-US/docs/Web/API/FormData)。

```tsx
import { useNavigation } from "react-router";

function SomeComponent() {
  let navigation = useNavigation();
  navigation.state;
  navigation.formData;
  // 等等
}
```

## 签名

```tsx
function useNavigation(): Navigation;
```

## 返回值

当前的 [`Navigation`](https://api.reactrouter.com/v7/types/react_router.Navigation.html) 对象
