---
title: 懒路由发现
---

# 懒路由发现（Lazy Route Discovery）

[MODES: framework]

<br/>
<br/>

懒路由发现是一种性能优化，它在用户浏览应用程序时逐步加载路由信息，而不是预先加载完整的路由清单。

启用懒路由发现后（默认启用），React Router 在清单中只发送初始服务端渲染所需的路由。当用户导航到应用程序的新部分时，会动态获取额外的路由信息并添加到客户端清单中。

路由清单包含关于路由的元数据（JavaScript/CSS 导入、路由是否有 `loaders`/`actions` 等），但不包含实际的路由模块实现。这允许 React Router 理解应用程序的结构，而无需下载不必要的路由信息。

## 路由发现过程

当用户导航到当前清单中不存在的新路由时：

1. **路由发现请求** - React Router 向内部 `/__manifest` 端点发出请求
2. **清单补丁** - 服务器响应所需的路由信息
3. **路由加载** - React Router 加载必要的路由模块和数据
4. **导航** - 用户导航到新路由

## 预先发现优化

为了防止导航瀑布流，React Router 实现了预先路由发现。当前页面上渲染的所有 [`<Link>`](../api/components/Link) 和 [`<NavLink>`](../api/components/NavLink) 组件都会通过批量请求自动发现到服务器。

这个发现请求通常在用户点击任何链接之前完成，使得即使启用了懒路由发现，后续导航也感觉是同步的。

```tsx
// 链接默认自动发现
<Link to="/dashboard">仪表板</Link>

// 为特定链接选择退出发现
<Link to="/admin" discover="none">管理</Link>
```

## 性能优势

懒路由发现提供了几个性能改进：

- **更快的初始加载** - 通过排除未使用的路由元数据来减小初始包大小
- **减少内存使用** - 路由信息仅在需要时加载
- **可扩展性** - 拥有数百个路由的应用程序会看到更显著的好处

## 配置

你可以在 `react-router.config.ts` 中配置路由发现行为：

```tsx filename=react-router.config.ts
export default {
  // 默认：使用 /__manifest 端点的懒发现
  routeDiscovery: {
    mode: "lazy",
    manifestPath: "/__manifest",
  },

  // 自定义清单路径（对于同一域上的多个应用很有用）
  routeDiscovery: {
    mode: "lazy",
    manifestPath: "/my-app-manifest",
  },

  // 禁用懒发现（初始包含所有路由）
  routeDiscovery: { mode: "initial" },
} satisfies Config;
```

## 部署注意事项

使用懒路由发现时，确保你的部署设置正确处理清单请求：

- **路由处理** - 确保 `/__manifest` 请求到达你的 React Router 处理程序
- **CDN 缓存** - 如果使用 CDN/边缘缓存，在清单端点的缓存键中包含 `version` 和 `paths` 查询参数
- **多个应用程序** - 如果在同一域上运行多个 React Router 应用程序，使用自定义 `manifestPath`
