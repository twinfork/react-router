---
title: 数据策略
---

# 数据策略

[MODES: data]

<br />
<br />

<docs-warning>这是一个为高级用例设计的低级 API。它覆盖了 React Router 对 `action`/`loader` 执行的内部处理，如果操作不当会破坏你的应用程序代码。请谨慎使用并执行适当的测试。</docs-warning>

## 概述

默认情况下，React Router 对数据的加载/提交方式有自己的见解 - 最值得注意的是，它并行执行所有 [`loader`][loader] 函数以实现最佳数据获取。虽然我们认为这对大多数用例来说是正确的行为，但我们意识到，对于广泛的应用程序需求，数据获取没有"一刀切"的解决方案。

[`dataStrategy`][data-strategy] 选项让你完全控制 [`action`][action]/[`loader`][loader] 函数的执行方式，并为构建更高级的 API（如中间件、上下文和缓存层）奠定基础。随着时间的推移，我们期望在内部利用此 API 为 React Router 带来更多一流的 API，但在此之前（及之后），这是你为应用程序的数据需求添加更高级功能的方式。

## 用法

自定义 `dataStrategy` 接收 `loader`/`action` 参数（`request`、`params`、`context`）以及一些其他参数，允许你决定如何控制应用程序的执行：

- `matches`：当前 `request` 匹配的路由的 `DataStrategyMatch` 实例数组
- `runClientMiddleware`：运行匹配路由的中间件的辅助函数
- `fetcherKey`：如果这是 fetcher 请求而不是导航，则为 fetcher 键

`DataStrategyMatch` 是普通路由匹配加上一些额外字段：

- `shouldCallHandler`：告诉你是否应该为此请求调用此路由的处理程序的函数
- `shouldRevalidateArgs`：要传递给此请求的路由 `shouldRevalidate` 的参数
- ~~`shouldLoad`~~：此路由的处理程序是否应该为此请求运行的布尔字段
  - 已弃用，推荐使用更强大的 `shouldCallHandler` API
- `resolve`：处理调用路由处理程序的函数，还允许你自定义执行处理程序

以下是在处理程序执行周围添加日志记录的基本示例：

```tsx
let router = createBrowserRouter(routes, {
  async dataStrategy({
    matches,
    request,
    runClientMiddleware,
  }) {
    // 确定预期为此请求执行哪些匹配。
    // - 对于加载导航，这将为新路由 + 需要重新验证的现有路由返回 true
    // - 对于提交导航，这将仅为 action 路由返回 true
    // - 对于 fetcher 调用，这将仅为 fetcher 路由返回 true
    const matchesToLoad = matches.filter((m) =>
      m.shouldCallHandler(),
    );

    // 对于我们想要执行的每个匹配，调用 match.resolve() 执行
    // 处理程序并存储结果
    const results: Record<string, DataStrategyResult> = {};
    await runClientMiddleware(() =>
      Promise.all(
        matchesToLoad.map(async (match) => {
          console.log(`Processing ${match.route.id}`);
          // resolve 函数调用路由处理程序
          results[match.route.id] = await match.resolve();
        }),
      ),
    );
    return results;
  },
});
```

`dataStrategy` 函数应该返回一个 `Record<string, DataStrategyResult>`，其中包含每个执行的处理程序的结果。`DataStrategyResult` 只是一个包装对象，指示处理程序是返回还是抛出：

```ts
interface DataStrategyResult {
  type: "data" | "error";
  result: unknown; // data, Error, Response, data()
}
```

### 调用路由中间件

如果你在路由上使用 `middleware`，你需要利用 `callClientMiddleware` 辅助函数在处理程序周围执行 `middleware`：

```tsx
let router = createBrowserRouter(routes, {
  async dataStrategy({
    matches,
    request,
    runClientMiddleware,
  }) {
    const matchesToLoad = matches.filter((m) =>
      m.shouldCallHandler(),
    );
    const results: Record<string, DataStrategyResult> = {};

    // 运行中间件并在中间件链末尾执行处理程序
    await runClientMiddleware(() =>
      Promise.all(
        matchesToLoad.map(async (match) => {
          results[match.route.id] = await match.resolve();
        }),
      ),
    );
    return results;
  },
});
```

[loader]: ../start/data/route-object#loader
[action]: ../start/data/route-object#action
[data-strategy]: ../api/data-routers/createBrowserRouter#optsdatastrategy
