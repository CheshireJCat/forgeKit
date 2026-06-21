# 路线图

这份路线图仍然很早期，后续应该随着产品定义逐步调整。

## Phase 0：定义阶段

目标：把产品定义清楚，足够支撑第一个技术 spike。

- 写清楚项目愿景。
- 定义初始用户和使用场景。
- 选择第一个目标技术栈。
- 定义 resource manifest 格式。
- 选择三个标准示例。
- 明确 v0 不做什么。

## Phase 1：CLI Spike

目标：证明 ForgeKit 可以生成有用的源码可拥有应用代码。

- 实现 `forge init`。
- 实现 `forge add resource`。
- 支持一个小型手写 resource manifest。
- 生成列表页、详情页和表单页。
- 把代码生成进现有 React 项目。
- 增加基础 recipe registry 格式。

## Phase 2：真实数据契约

目标：从真实服务契约生成 resources。

- 解析 OpenAPI。
- 推断字段、筛选器和操作。
- 生成 typed API clients 或 adapters。
- 增加错误态、加载态和空状态。
- 增加权限注解。

## Phase 3：业务 Primitives

目标：从原始组件上升到业务能力层。

- Data table primitive。
- Entity form primitive。
- Workflow action primitive。
- Audit timeline primitive。
- Bulk operation primitive。
- Permission gate primitive。

## Phase 4：AI Planning

目标：把 AI 用于规划和维护，而不只是代码生成。

- 从自然语言生成 resource plan。
- 解释生成代码。
- 建议 resource 字段和动作。
- 在 API 变化后修复生成代码。
- 输出可审查 diff。

## Phase 5：升级与治理

目标：让源码可拥有的代码可以长期维护。

- 跟踪已安装 recipes。
- 比较本地 recipes 和 registry 版本。
- 支持 merge-aware 升级。
- 增加 recipe 兼容性元数据。
- 为大型团队增加策略检查。

## Phase 6：Studio 探索

目标：探索本地可视化界面是否有价值。

- 查看 resource models。
- 预览生成计划。
- 展示动作流和数据流。
- 写入文件前审查 diff。
- 将 AI 辅助连接到具体项目上下文。

