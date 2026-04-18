# Vertical PROMA Security And Isolation Rules

## Goal

这份文档专门回答“permission 有了，但隔离规则还没写透”的问题。

重点不是鉴权框架选型，而是跨对象边界：

- workspace
- project
- session
- turn
- artifact
- capability

这些边界不写清楚，任何运行时、审批、handoff、publish 都会变得不可验证。

## Core Isolation Rule

默认策略是：

- `跨 workspace 默认禁止`
- `跨 project 默认禁止`
- `跨 session 默认只读继承`
- `跨 turn 默认不继承临时 override`

只有结构化策略显式放开时，才允许突破默认隔离。

## Workspace Rules

### Cross-Workspace Reference

- 不允许默认跨 workspace 直接引用 `draft`、`session`、`approval`、`pending run`
- 允许跨 workspace 引用的对象，只能是显式发布过的 `VerticalPackageManifest`、`published artifact` 或受控共享模板

### Required Check

任何跨 workspace 导入，必须先跑：

- compatibility check
- origin/alignment check
- visibility check
- secret/redaction check

## Project Rules

- `Project` 是默认的业务隔离边界
- `working memory`、`active session`、`pending approval`、`draft capability` 默认都只属于单个 project
- 同一 workspace 下不同 project，不允许隐式共享 working memory

## Session Rules

### Draft Inheritance

- `CapabilityDraft` 默认不允许跨 session 自动继承
- 如果需要继承，必须通过显式 `handoff`、`branch` 或 `merge`，并记录来源 session

### Handoff Write Rule

- `session.handed_off` 后，原 session 默认转为只读
- 新 session 成为唯一可写执行面
- 除非管理员或系统显式 reopen，否则原 session 不得继续写 artifact、approval、memory

### Branch / Merge

- `branch` 产生新的 session manifest 与新的 binding snapshot
- `merge` 必须显式跑 conflict resolution，不允许直接覆盖目标 session

## Turn Rules

- `temporaryPolicy` 只作用于当前 turn
- `temporaryBinding` 只作用于当前 turn
- `turn.completed` 后，只允许 `carryback.persistToSession` 白名单字段进入 session
- `turn.failed` 不得把未确认的 partial output 自动当成下个 turn 的正式上下文

## Artifact Rules

### Published Artifact

- `artifact.published` 后默认不可直接修改
- 修改必须生成新 artifact，并通过 `supersedes` / `supersededBy` 建链

### Visibility

- `working artifact` 可限制为 project 或 session 可见
- `published artifact` 才允许进入更高层 scope

### Delete Rule

- 产物默认不做物理删除语义设计
- 用户可见动作优先设计为 `archive` / `supersede`

## Capability Rules

### Deprecated Capability

- `capability.deprecated` 后：
  - 新 session 默认不再自动绑定
  - 旧 session 仍需按 compatibility rule 解析
  - 如需强制迁移，必须显式记录 migration strategy

### Runtime Exposure

- `planned` 与 `partial` capability 必须与 `real` 分开展示
- 不允许通过 prompt 绕过 capability registry 做隐式提权

## Approval Rules

- 审批对象只能恢复创建它的 run 或其显式派生 run
- `expired` 审批不能自动转 `approved`
- `revised` 必须生成新输入或 patch，不得复用旧审批结论

## Trace And Privacy Rules

- trace 中允许保留关联 id，但默认不应暴露敏感 payload
- 需要长期保留的 trace，应支持 redaction / retention policy
- 跨 workspace 导出 trace 前，必须清理本地路径、密钥、内部引用

## Minimal Enforcement Checklist

平台至少应能回答下面问题：

1. 能否跨 workspace 引用 draft
2. 能否跨 session 自动继承临时 binding
3. handoff 后原 session 是否还可写
4. published artifact 是否可原地修改
5. deprecated capability 在旧 session 如何解析

如果任何一题回答不明确，就不能说这套基座已经可安全移植。
