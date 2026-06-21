# ForgeKit

ForgeKit 是一个早期探索项目，目标是构建面向企业前端应用的 AI 原生、源码可拥有的应用工具包。

[English](README.md)

它不想成为另一个普通组件库、后台框架，或者 JSON 驱动的低代码运行时。ForgeKit 想解决的问题是：如何从业务模型、接口、设计系统和产品意图出发，生成、拥有、演进和治理真实的应用源码。

## 为什么做

今天的前端生态已经有很多优秀的基础能力：

- Radix UI、Ark UI 这样的无头 UI primitives。
- shadcn/ui 这样的源码分发式组件方案。
- 支持 server functions、streaming 的全栈 React 框架。
- 面向 CRUD 和资源模型的后台框架。
- 可以生成第一版代码的 AI 工具。

但真正的空白在第一版之后。

企业应用需要权限、数据契约、审计、工作流、批量操作、校验、迁移、设计一致性和长期可维护性。ForgeKit 从这些问题出发。

## 核心想法

ForgeKit 应该生成并维护项目自己的应用能力源码。

它不把产品藏在一个黑盒运行时里，而是输出团队可以阅读、审查、修改、测试和升级的代码。

```bash
forge add resource orders --from openapi.yaml
forge add audit-log
forge add approval-flow
forge explain app/orders
forge upgrade data-table --merge
```

## 设计原则

- 默认源码可拥有。
- AI 辅助，而不是 AI 魔法。
- 关注业务 primitives，而不是只关注视觉组件。
- 从一开始就具备服务端感知能力。
- 行为逻辑优先于样式封装。
- 兼容设计系统，而不是绑定某个设计系统。
- 上手简单，规模化时保持显式。
- 面向大型团队可治理。

## 初始产品形态

ForgeKit 可能包含四层：

- **Primitives**：无头行为、交互契约和可组合能力。
- **Recipes**：源码分发式 UI 实现。
- **Resources**：列表、表单、详情、动作、权限、审计、工作流等企业应用模式。
- **Compiler**：从 OpenAPI、数据库模型、自然语言和已有代码生成应用源码的 AI 与 schema 辅助编译层。

## 当前状态

这个仓库目前处于产品定义阶段。第一个里程碑是在进入运行时实现之前，先明确架构、核心 primitives 和开发者体验。

## 文档

- [愿景](docs/vision.zh-CN.md)
- [产品计划](docs/product-plan.zh-CN.md)
- [架构笔记](docs/architecture.zh-CN.md)
- [路线图](docs/roadmap.zh-CN.md)
