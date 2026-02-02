---
title: useLocation
---

# useLocation

<!--
⚠️ ⚠️ 重要 ⚠️ ⚠️

感谢您帮助改进我们的文档！

此文件是从源代码中的 JSDoc 注释自动生成的，因此请编辑以下文件中的 JSDoc 注释，
一旦这些更改合并，此文件将重新生成。

https://github.com/remix-run/react-router/blob/main/packages/react-router/lib/hooks.tsx
-->

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.useLocation.html)

返回当前的 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html)。如果您想在它更改时执行某些副作用，这会很有用。

```tsx
import * as React from 'react'
import { useLocation } from 'react-router'

function SomeComponent() {
  let location = useLocation()

  React.useEffect(() => {
    // Google Analytics
    ga('send', 'pageview')
  }, [location]);

  return (
    // ...
  );
}
```

## 签名

```tsx
function useLocation(): Location;
```

## 返回值

当前的 [`Location`](https://api.reactrouter.com/v7/interfaces/react_router.Location.html) 对象
