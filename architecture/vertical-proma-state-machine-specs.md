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

## Plan State Machine (BE-3 Layer)

Plan状态机定义运行时计划的完整生命周期。

### States

- `pending` - 计划已创建，等待开始执行
- `running` - 计划正在执行中
- `blocked` - 当前步骤被阻塞（等待审批或人工介入）
- `completed` - 所有步骤执行完成
- `failed` - 执行过程中出现不可恢复错误

### PlanStep States

每个步骤独立维护状态：

- `pending` - 步骤等待执行
- `running` - 步骤正在执行
- `completed` - 步骤执行完成
- `blocked` - 步骤被阻塞（如需要审批）
- `failed` - 步骤执行失败

### Required Transitions

| From | Event | To | Handler | Notes |
|---|---|---|---|---|
| `pending` | `plan.created` | `running` | `createRuntimePlan()` | 计划创建后立即进入running |
| `running` | `plan_step.started` | `running` | `advanceRuntimePlan()` | 步骤开始执行，更新currentStepIndex |
| `running` | `plan_step.completed` | `running` | `advanceRuntimePlan()` | 步骤完成，推进到下一步 |
| `running` | `approval.requested` | `blocked` | `markPlanStepBlocked()` | 当前步骤需要审批 |
| `blocked` | `approval.decided` + approved | `running` | `resumePlanFromBlocked()` | 审批通过，恢复执行 |
| `blocked` | `approval.decided` + rejected | `failed` | `markPlanStepFailed()` | 审批拒绝，计划失败 |
| `blocked` | `approval.expired` | `failed` | `markPlanStepFailed()` | 审批超时 |
| `running` | `plan_step.failed` | `failed` | `markPlanStepFailed()` | 步骤执行失败 |
| `running` | `plan.all_steps_completed` | `completed` | `finalizeRuntimePlan()` | 所有步骤完成 |

### Plan Step Type Mapping

Chat模式三步：
```
capability_execution → llm_synthesis → writeback_complete
```

Agent模式五步：
```
context_build → capability_selection → capability_execution → llm_synthesis → writeback_complete
```

### State Transition Functions

```js
// 创建计划并进入running状态
function createRuntimePlan({ projectId, runId, workflowId, runtimeKind }) {
  return {
    id: generatePlanId(),
    projectId, runId, workflowId,
    status: 'running',
    currentStepIndex: 0,
    steps: buildStepsFromWorkflow(workflowId, runtimeKind),
    createdAt: now(),
    updatedAt: now()
  };
}

// 推进计划到下一步
function advanceRuntimePlan(plan) {
  const currentStep = plan.steps[plan.currentStepIndex];
  currentStep.status = 'completed';
  currentStep.completedAt = now();
  
  if (plan.currentStepIndex < plan.steps.length - 1) {
    plan.currentStepIndex++;
    const nextStep = plan.steps[plan.currentStepIndex];
    nextStep.status = 'running';
    nextStep.startedAt = now();
    plan.status = 'running';
  } else {
    plan.status = 'completed';
  }
  plan.updatedAt = now();
  return plan;
}

// 标记当前步骤为blocked
function markPlanStepBlocked(plan, stepIndex, reason) {
  const step = plan.steps[stepIndex];
  step.status = 'blocked';
  step.blockedAt = now();
  step.blockReason = reason;
  plan.status = 'blocked';
  plan.updatedAt = now();
  return plan;
}

// 从blocked状态恢复
function resumePlanFromBlocked(plan) {
  if (plan.status !== 'blocked') return plan;
  
  const blockedStep = plan.steps[plan.currentStepIndex];
  blockedStep.status = 'running';
  blockedStep.resumedAt = now();
  plan.status = 'running';
  plan.updatedAt = now();
  return plan;
}

// 标记步骤失败
function markPlanStepFailed(plan, stepIndex, error) {
  const step = plan.steps[stepIndex];
  step.status = 'failed';
  step.failedAt = now();
  step.error = error;
  plan.status = 'failed';
  plan.updatedAt = now();
  return plan;
}
```

### Required Rules

1. **Current Step Index**: `currentStepIndex`必须指向当前正在执行的步骤
2. **Step Status Sync**: 当步骤状态变更时，必须同步更新plan的状态
3. **Blocking Cascading**: 当步骤被block时，整个plan进入blocked状态
4. **Recovery Entry**: 从blocked恢复时，必须从阻塞点继续，不能跳过
5. **Failure Terminal**: failed状态是终态，需要显式retry才能重新执行

### Forbidden Transitions

- `completed -> running`（不允许重新执行已完成的计划）
- `failed -> running`（必须经过retry或resume操作）
- `blocked -> completed`（必须经过approve决策）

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
