---
title: createSearchParams
---

# createSearchParams

[MODES: framework, data, declarative]

## 概述

[参考文档 ↗](https://api.reactrouter.com/v7/functions/react_router.createSearchParams.html)

使用给定的初始化器创建 URLSearchParams 对象。

这与 `new URLSearchParams(init)` 相同，只是它还支持在初始化器的对象形式中使用数组作为值，而不仅仅是字符串。当您需要给定键的多个值，但不想使用数组初始化器时，这很方便。

例如，不是：

```tsx
let searchParams = new URLSearchParams([
  ["sort", "name"],
  ["sort", "price"],
]);
```

您可以这样做：

```
let searchParams = createSearchParams({
  sort: ['name', 'price']
});
```

## 签名

```tsx
createSearchParams(init): URLSearchParams
```

## 参数

### init

[modes: framework, data, declarative]

_无文档_
