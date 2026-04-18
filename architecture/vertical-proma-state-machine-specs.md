# Vertical PROMA State Machine Specs

## Goal

这份文档把 lifecycle 从“术语列表”提升成“实现时必须共享的状态机”。

如果没有状态机，接手平台的人就会各写各的：

- 前端写一套状态
- 后端写一套状态
- store 再偷偷写第三套状态

结果就是恢复、审批、回放、验收全部不稳定。

## Modeling Rule

所有状态机都必须同时定义：

1. `states`
2. `entry conditions`
3. `transition events`
4. `terminal states`
5. `forbidden transitions`
6. `recovery rules`

## Session State Machine

### States

- `created`
- `hydrating`
- `active`
- `blocked`
- `paused`
- `merged`
- `handed-off`
- `closed`

### Required Transitions

| From | Event | To | Notes |
|---|---|---|---|
| `created` | `session.hydrated` | `active` | 会话上下文、binding、policy 装配完成 |
| `active` | `approval.requested` | `blocked` | 当前会话因审批对象进入阻塞 |
| `active` | `session.persisted` | `active` | 状态快照更新，不改变主状态 |
| `blocked` | `approval.decided` + approved | `active` | 审批通过后恢复 |
| `blocked` | `approval.decided` + rejected | `active` or `paused` | 取决于恢复策略 |
| `active` | `session.handed_off` | `handed-off` | 原 session 默认转只读 |
| `active` | `session.merged` | `merged` | 合并进目标 session |
| `active` | `session.destroyed` | `closed` | 显式关闭 |

### Forbidden

- `closed -> active`
- `merged -> active`
- `handed-off -> active`，除非系统显式 reopen 并生成新 session

## Turn State Machine

### States

- `received`
- `normalized`
- `ready`
- `running`
- `blocked`
- `completed`
- `failed`
- `cancelled`

### Required Transitions

| From | Event | To | Notes |
|---|---|---|---|
| `received` | `turn.normalized` | `normalized` | 输入、引用、override 解析完成 |
| `normalized` | `turn.overrides_applied` | `ready` | turn 临时 policy/binding 已生效 |
| `ready` | `turn.started` | `running` | run 已创建并开始执行 |
| `running` | `approval.requested` | `blocked` | turn 因审批阻塞 |
| `blocked` | `approval.decided` + approved | `running` | 恢复原 run |
| `running` | `turn.completed` | `completed` | 输出、artifact、carryback 已写回 |
| `running` | `turn.failed` | `failed` | 失败且未恢复 |
| `running` | `turn.cancelled` | `cancelled` | 用户或系统中止 |

### Required Rule

- `temporaryPolicy` 和 `temporaryBinding` 只能在当前 turn 生效
- `turn.completed` 后，只有 `carryback.persistToSession` 指定字段允许回写 session

## Capability State Machine

这里指 capability draft 到 registry 的演化链。

### States

- `draft`
- `validating`
- `validated`
- `registered`
- `deprecated`
- `replaced`
- `rejected`

### Required Transitions

| From | Event | To | Notes |
|---|---|---|---|
| `draft` | `capability.draft.created` | `draft` | 草案创建完成 |
| `draft` | `capability.validation.started` | `validating` | 进入校验 |
| `validating` | `capability.validated` | `validated` | 结构与依赖校验通过 |
| `validating` | `capability.validation.failed` | `draft` or `rejected` | 可回草案修正或终止 |
| `validated` | `capability.registered` | `registered` | 正式写入 registry |
| `registered` | `capability.deprecated` | `deprecated` | 新会话默认不再暴露 |
| `registered` | `capability.replaced` | `replaced` | 指向新版本 |

### Required Rule

- `registered` 后才能进入 runtime binding
- `deprecated` 不等于立即删除，旧 session 必须按兼容规则解析

## Artifact State Machine

### States

- `created`
- `validated`
- `committed`
- `published`
- `archived`
- `superseded`

### Required Transitions

| From | Event | To | Notes |
|---|---|---|---|
| `created` | `artifact.validated` | `validated` | 结构与约束校验通过 |
| `validated` | `artifact.committed` | `committed` | 持久化完成，可被追溯 |
| `committed` | `artifact.published` | `published` | 成为面向用户/外部系统的稳定版本 |
| `published` | `artifact.superseded` | `superseded` | 被新正式版本取代 |
| `committed` or `published` | `artifact.archived` | `archived` | 下线保留 |

### Required Rule

- `published` 默认不可原地覆盖
- 覆盖时必须生成新 artifact，并通过 `supersedes` 关联旧 artifact

## Approval State Machine

### States

- `requested`
- `pending`
- `approved`
- `rejected`
- `revised`
- `expired`
- `cancelled`

### Required Transitions

| From | Event | To | Notes |
|---|---|---|---|
| `requested` | `approval.updated` | `pending` | 审批对象进入等待处理 |
| `pending` | `approval.decided` + approve | `approved` | 允许恢复执行 |
| `pending` | `approval.decided` + reject | `rejected` | 进入补偿、停止或回退 |
| `pending` | `approval.decided` + revise | `revised` | 产生修订要求并回到可编辑态 |
| `pending` | `approval.expired` | `expired` | 超时失效 |
| `pending` | `approval.cancelled` | `cancelled` | 上游 run/session 被取消 |

### Required Rule

- `revised` 必须明确生成新的输入要求或 patch，不允许只返回一句“请修改”
- `expired` 后原 run 不得自动继续执行

## Recovery Rules

### Session

- `blocked` 恢复时必须重建 session policy snapshot
- `handed-off` 后原 session 默认只读

### Turn

- `failed` 后只能重试当前 turn，不得污染下一 turn 默认 binding

### Capability

- `validated -> registered` 必须可回放
- `deprecated` 后旧 session 解析必须稳定

### Artifact

- `published -> superseded` 必须保持历史可追溯

### Approval

- `pending -> approved/rejected/revised/expired` 必须是互斥终局

## Minimal Diagram Rule

正式落地前，至少要把这 5 个状态机做成图形版：

1. session
2. turn
3. capability
4. artifact
5. approval

这份文档先提供精确定义，方便后续直接画图，不再靠会议口头对齐。
