---
title: 网络并发管理
---

# 网络并发管理（Network Concurrency Management）

[MODES: framework, data]

<br/>
<br/>

在构建 Web 应用程序时，管理网络请求可能是一项艰巨的任务。确保数据最新和处理同时请求的挑战通常会导致应用程序中出现复杂的逻辑来处理中断和竞态条件。React Router 通过自动化网络管理来简化这个过程，同时镜像和扩展 Web 浏览器的直观行为。

为了帮助理解 React Router 如何处理并发，重要的是要记住，在 `form` 提交后，React Router 会从 `loader` 获取新数据。这称为重新验证（revalidation）。

## 与浏览器行为的自然对齐

React Router 对网络并发的处理深受 Web 浏览器处理文档时默认行为的启发。

### 链接导航

**浏览器行为**：当你在浏览器中点击一个链接，然后在页面转换完成之前点击另一个链接时，浏览器会优先处理最近的操作。它取消初始请求，只关注最后点击的链接。

**React Router 行为**：React Router 以相同的方式管理客户端导航。当在 React Router 应用程序中点击链接时，它会为与目标 URL 关联的每个 `loader` 发起 fetch 请求。如果另一个导航中断了初始导航，React Router 会取消之前的 fetch 请求，确保只有最新的请求继续进行。

### 表单提交

**浏览器行为**：如果你在浏览器中发起表单提交，然后快速再次提交另一个表单，浏览器会忽略第一次提交，只处理最新的一次。

**React Router 行为**：React Router 在处理表单时模仿这种行为。如果提交了一个表单，并且在第一次完成之前发生了另一次提交，React Router 会取消原始的 fetch 请求。然后它等待最新的提交完成，再次触发页面重新验证。

## 并发提交和重新验证

虽然标准浏览器对于导航和表单提交一次只能处理一个请求，但 React Router 提升了这种行为。与导航不同，使用 [`useFetcher`][use_fetcher] 可以同时有多个请求在进行中。

React Router 旨在高效处理多个表单提交到服务器 `action` 和并发重新验证请求。它确保一旦有新数据可用，状态就会及时更新。然而，React Router 也通过在其他 `action` 引入竞态条件时避免提交过时数据来防范潜在的陷阱。

例如，如果有三个表单提交正在进行中，其中一个完成了，React Router 会立即用该数据更新 UI，而不等待其他两个，以便 UI 保持响应和动态。当剩余的提交完成时，React Router 继续更新 UI，确保显示最新的数据。

使用此图例：

- `|`：提交开始
- ✓：Action 完成，数据重新验证开始
- ✅：重新验证的数据提交到 UI
- ❌：请求取消

我们可以在以下图表中可视化这个场景：

```text
submission 1: |----✓-----✅
submission 2:    |-----✓-----✅
submission 3:             |-----✓-----✅
```

然而，如果后续提交的重新验证比早期的更早完成，React Router 会丢弃早期的数据，确保只有最新的信息反映在 UI 中：

```text
submission 1: |----✓---------❌
submission 2:    |-----✓-----✅
submission 3:             |-----✓-----✅
```

因为提交 (2) 的重新验证开始得更晚但比提交 (1) 更早完成，来自提交 (1) 的请求被取消，只有来自提交 (2) 的数据被提交到 UI。它是后来请求的，所以更可能包含来自 (1) 和 (2) 的更新值。

## 过时数据的可能性

你的用户不太可能遇到这种情况，但在非常罕见的条件下，如果基础设施不一致，用户仍有可能看到过时的数据。即使 React Router 取消了过时数据的请求，它们仍然会到达服务器。在浏览器中取消请求只是释放该请求的浏览器资源；它无法"追上"并阻止它到达服务器。在极其罕见的条件下，取消的请求可能在中断 `action` 的重新验证完成后更改数据。考虑这个图表：

```text
     👇 用新提交中断
|----❌----------------------✓
       |-------✓-----✅
                             👆
                  初始请求在中断提交
                  完成重新验证后
                  到达服务器
```

用户现在看到的数据与服务器上的不同。请注意，这个问题既极其罕见，也存在于默认浏览器行为中。初始请求比第二次的提交和重新验证都晚到达服务器的可能性在任何网络和服务器基础设施上都是意外的。如果这对你的基础设施是一个问题，你可以在表单提交中发送时间戳，并编写服务器逻辑来忽略过时的提交。

## 示例

在像组合框这样的 UI 组件中，每次按键都可能触发网络请求。管理这种快速、连续的请求可能很棘手，特别是在确保显示的结果与最新查询匹配时。然而，使用 React Router，这个挑战会自动处理，确保用户看到正确的结果，而开发人员不必微观管理网络。

```tsx filename=app/pages/city-search.tsx
export async function loader({ request }) {
  const { searchParams } = new URL(request.url);
  const cities = await searchCities(searchParams.get("q"));
  return cities;
}

export function CitySearchCombobox() {
  const fetcher = useFetcher<typeof loader>();

  return (
    <fetcher.Form action="/city-search">
      <Combobox aria-label="Cities">
        <ComboboxInput
          name="q"
          onChange={(event) =>
            // 在 onChange 时提交表单以获取城市列表
            fetcher.submit(event.target.form)
          }
        />

        {/* 使用 loader 的数据渲染 */}
        {fetcher.data ? (
          <ComboboxPopover className="shadow-popup">
            {fetcher.data.length > 0 ? (
              <ComboboxList>
                {fetcher.data.map((city) => (
                  <ComboboxOption
                    key={city.id}
                    value={city.name}
                  />
                ))}
              </ComboboxList>
            ) : (
              <span>未找到结果</span>
            )}
          </ComboboxPopover>
        ) : null}
      </Combobox>
    </fetcher.Form>
  );
}
```

应用程序只需要知道如何查询数据和如何渲染它。React Router 处理网络。

## 总结

React Router 为开发人员提供了一种直观的、基于浏览器的网络请求管理方法。通过镜像浏览器行为并在需要时增强它们，它简化了并发、重新验证和潜在竞态条件的复杂性。无论你是构建简单的网页还是复杂的 Web 应用程序，React Router 都能确保你的用户交互流畅、可靠且始终保持最新。

[use_fetcher]: ../api/hooks/useFetcher
