# 架构笔记

这份文档记录 ForgeKit 的第一版架构假设。

## 架构目标

- 生成项目自己的源码。
- 保持运行时依赖小而显式。
- 从数据源到 UI 保留类型信息。
- 通过结构化元数据支持 recipes 升级。
- 让生成代码同时便于人和 AI 理解。
- 从一开始支持服务端感知的 UI 模式。

## 建议分层

### 1. Model Layer

Model layer 描述业务资源及其契约。

可能的输入：

- OpenAPI。
- GraphQL schema。
- 数据库 schema。
- TypeScript 类型。
- 手写 resource manifest。
- 由自然语言转换出的草案 manifest。

输出：

- 标准化 resource model。
- 字段定义。
- 关系。
- 操作。
- 权限。
- 校验提示。

### 2. Plan Layer

Plan layer 把 resource model 转换成应用计划。

plan 应该描述：

- 页面。
- 组件。
- 数据查询。
- 数据变更。
- 动作。
- 权限。
- 错误态。
- 加载态。
- 将要生成的文件。

这一层很重要，因为 AI 修改和审查 plan 通常比直接修改生成代码更可靠。

### 3. Recipe Layer

Recipe layer 把 plan 转换成源码文件。

一个 recipe 是可安装的源码单元。它可以包含：

- React 组件。
- Hooks。
- Server functions。
- 测试。
- 样式。
- 文档片段。
- 升级元数据。

Recipes 应该为源码所有权而设计。安装之后，用户可以自由修改生成文件。

### 4. Upgrade Layer

Upgrade layer 帮助团队长期维护源码可拥有的代码。

它应该支持：

- 识别已安装 recipes。
- 比较本地修改和 registry 新版本。
- 生成 merge-aware 升级。
- 解释 breaking changes。
- 在合适时运行 codemods。

## 第一技术栈假设

第一版实现可以优先面向：

- React。
- TypeScript。
- Next.js 或 TanStack Start。
- Tailwind-compatible 样式。
- shadcn-compatible 组件结构。

这不是永久框架承诺，而是一个和当前生态强对齐的现实起点。

## CLI 形态

可能的命令：

```bash
forge init
forge add resource orders --from openapi.yaml
forge add primitive data-table
forge plan resource orders
forge explain app/orders
forge upgrade
forge doctor
```

## Manifest 草案

```json
{
  "name": "orders",
  "kind": "resource",
  "source": {
    "type": "openapi",
    "path": "./openapi.yaml",
    "operationPrefix": "orders"
  },
  "fields": [],
  "views": ["list", "detail", "create", "edit"],
  "actions": ["export", "approve", "archive"],
  "permissions": {
    "read": "orders:read",
    "write": "orders:write"
  }
}
```

## 开放问题

- ForgeKit 应该拥有一个极小运行时，还是只生成框架原生代码？
- 生成后还需要在 manifest 中保留多少信息？
- AI planning 和确定性代码生成之间的边界在哪里？
- 第一个产品应该是 CLI、registry，还是本地 studio？
- 生成代码应该追求更少文件，还是更显式的结构？

