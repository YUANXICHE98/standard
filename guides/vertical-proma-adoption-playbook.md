# Vertical PROMA Adoption Playbook

## Goal

这份文档不是讲理念，而是给“要直接完善平台的人”一份可执行手册。

它回答：

- 拿到 `Vertical PROMA` 规范后，按什么顺序落地
- 每一阶段要交付什么
- 哪些实现是必做项，哪些是可后补项
- 怎样验收不是假闭环

## Who This Is For

适用对象：

- 接手一个已有平台并准备做 vertical 化的人
- 想把现有聊天/agent 产品改造成 `Vertical PROMA` 的工程师
- 想把一套已跑通的 vertical 打包迁移到另一个产品的人

## Delivery Principle

不要从 prompt 开始。

正确顺序永远是：

1. 定义边界
2. 定义 canonical data model
3. 定义 event/api contract
4. 定义 session/capability/artifact lifecycle
5. 再接 runtime
6. 最后才做 UI 和文案

## Required Inputs

实施前最少准备：

- 当前产品的用户路径
- 当前平台的运行时类型
- 当前平台的持久化模型
- 需要支持的 capability archetype
- 需要支持的 session profile
- 高风险操作与审批规则

## Work Packages

### WP1 Boundary

目标：

- 区分 shared shell 和 vertical kernel

交付：

- `vertical kernel manifest`
- `boundary decision matrix`

验收：

- 任意一个需求都能归类到 shell / kernel / presentation / integration

### WP2 Canonical Data Model

目标：

- 建立 source of truth

交付：

- `VerticalKernelManifest`
- `SessionManifest`
- `TurnEnvelope`
- `CapabilityRegistryEntry`
- `CapabilityDraft`
- `Artifact`
- `TraceEnvelope`

验收：

- 能说明每个对象是 persistent / runtime / compiled 哪一类

### WP3 Session Layer

目标：

- 让所有 chat 都有稳定会话语义

交付：

- `session profile`
- `session manifest`
- `session lifecycle hooks`
- `session-capability binding`
- `session persistence/resume`

验收：

- 切会话、刷新、恢复后行为一致

### WP4 Capability Layer

目标：

- 让能力不是“名字”，而是“可绑定、可执行、可演化对象”

交付：

- `capability type schema`
- `capability registry`
- `version / compatibility rule`
- `dependency / conflict rule`

验收：

- capability create / update / deprecate / replace 有稳定状态机

### WP5 Capability Mutation

目标：

- 把自然语言能力管理接通

交付：

- `intent parser`
- `operation planner`
- `draft compiler`
- `validator`
- `registry writer`
- `runtime exposure`

验收：

- 对话中创建能力后，后续 turn/session 真能解析和调用

### WP6 Artifact Layer

目标：

- 让输出不只是消息，而是可管理产物

交付：

- `artifact lifecycle`
- `artifact templates`
- `publish/archive/supersede` 规则

验收：

- published artifact 不会被无规则覆盖

### WP7 Approval And Recovery

目标：

- 让高风险操作、失败、恢复、人工接管可控

交付：

- `pending approval state`
- `approval decision contract`
- `failure envelope`
- `recovery strategy`

验收：

- reject / revise / expire 都会触发明确后果

### WP8 Observability

目标：

- 建立可排查、可验真的过程链

交付：

- `trace envelope`
- `event stream`
- `run / session / capability / artifact` 关联规则

验收：

- 能从 artifact 追到 run，再追到 session 和 turn

### WP9 Packaging

目标：

- 让 vertical 可以被导出、导入、迁移

交付：

- `vertical package manifest`
- `compatibility checks`
- `import/export workflow`

验收：

- 新平台导入后能跑 compatibility check，而不是盲导入

## Module Mapping Template

接手任何现有平台时，先填下面这张映射表。

| Concern | Required Module | Current File/Service | Gap | Owner |
|---|---|---|---|---|
| kernel manifest | kernel-loader | `<path>` | `<gap>` | `<owner>` |
| session manifest | session-store | `<path>` | `<gap>` | `<owner>` |
| session hooks | session-orchestrator | `<path>` | `<gap>` | `<owner>` |
| capability binding | capability-binder | `<path>` | `<gap>` | `<owner>` |
| draft compiler | capability-compiler | `<path>` | `<gap>` | `<owner>` |
| registry writer | capability-registry | `<path>` | `<gap>` | `<owner>` |
| artifact lifecycle | artifact-service | `<path>` | `<gap>` | `<owner>` |
| approval runtime | approval-service | `<path>` | `<gap>` | `<owner>` |
| trace runtime | trace-service | `<path>` | `<gap>` | `<owner>` |
| invalidation | compilation-cache | `<path>` | `<gap>` | `<owner>` |

## L2-L7 Layered Build Order (ScienceForge Implementation Path)

参考ScienceForge实现经验，建议按以下分层顺序开发：

### L2 业务内核层 (BE-6)
**目标**: 建立业务语义基座

**交付物**:
- `kernel-manifest.json` - 平台业务定义（用户/任务/产物/成功标准/生命周期）
- `kernel-loader.js` - 内核加载器，含校验和摘要生成
- kernel-manifest系列API端点

**验收**:
- E2E测试通过（模块层 + API层 + 前端渲染）
- 任意需求都能归类到shell/kernel/presentation/integration

### L3 规划理解层 (BE-3 + UI-3)
**目标**: 把"先做什么、再做什么"变成正式step

**后端交付 (BE-3)**:
- `runtime-plan.js` - Plan/Orchestrator层
  - `createRuntimePlan()` - 创建正式Plan对象
  - `advanceRuntimePlan()` - 推进step状态
  - `markPlanStepBlocked()` - 标记阻塞
  - `resumePlanFromBlocked()` - 从阻塞恢复
- Plan对象持久化到独立存储

**前端交付 (UI-3)**:
- `renderRuntimePlan()` - Plan步骤列表渲染
- `renderRuntimePlanStep()` - 单个step状态渲染

**Plan对象结构**:
```js
{
  id, runId, projectId, workflowId,
  status: 'pending' | 'running' | 'blocked' | 'completed' | 'failed',
  currentStepIndex,
  steps: [{
    stepId, index, name, label, planStepType, phase,
    status, capabilityId, artifactId,
    startedAt, completedAt, blockedAt, failedAt, error
  }]
}
```

### L4 参数确认层 (BE-2 + UI-2)
**目标**: 每轮run创建后产出正式runtime decision

**后端交付 (BE-2)**:
- `runtime-decision.js` - Runtime Decision层
  - `buildRuntimeDecision()` - 六字段决策生成
  - 接入chat/agent主链路
  - 写入run.metadata.runtimeDecision
- **六个正式字段**:
  - `taskHardness` - 六维硬度评估
  - `runtimeKind` - chat | agent
  - `approvalMode` - auto | suggest | require
  - `clarifyNeeded` - boolean
  - `capabilityBundle` - 能力包
  - `decisionReason` - 决策理由

**前端交付 (UI-2)**:
- `renderRuntimeDecisionCard()` - Decision卡片渲染
- 显示taskHardness/runtimeKind/approvalMode/clarifyNeeded

**SSE集成**:
- SSE流签名包含`runtimeDecision`和`runtimePlan`
- 变更时推送`run_update`事件

### L5 执行编排层 (BE-4 + UI-4)
**目标**: 统一skill/mcp的选择逻辑和执行结果归一

**后端交付 (BE-4)**:
- `capability-resolver.js` - Capability Bundle层
  - `parseExplicitCapabilityRefs()` - 解析@skillName和/mcpName
  - `filterAllowedCapabilities()` - 过滤允许列表
  - `mergeCapabilityBundle()` - 合并显式和推断
  - `resolveCapabilityBundle()` - 统一解析
- `runtime-executor.js` - 执行器层
  - `executeCapabilityStep()` - 统一执行入口
- `runtime-orchestrator.js` - 调度器层

**前端交付 (UI-4)**:
- `renderCapabilityExecutionList()` - 能力执行账单
- `renderCapabilityExecutionItem()` - 单个能力结果

### L6 运行时真相层 (BE-5 + UI-5/UI-6)
**目标**: trace/artifact/failure串成证据链

**后端交付 (BE-5)**:
- `linkTraceChain()` - 关联decision/plan/capability/artifact到trace
- **13种标准Trace事件类型**:
  - Run: `run_started`, `run_completed`, `run_failed`
  - Decision: `decision_reached`
  - Plan: `plan_created`, `plan_step_advanced`, `plan_step_blocked`, `plan_step_failed`
  - Capability: `capability_resolved`, `capability_execution_started`, `capability_execution_completed`, `capability_execution_failed`
  - Artifact: `artifact_created`
  - Approval: `approval_requested`, `approval_decided`, `approval_expired`

**前端交付 (UI-5/UI-6)**:
- `renderRuntimeControls()` - 继续/重试/停止按钮
- `renderTraceSummaryPanel()` - Trace证据链面板

### L7 产物沉淀层 (BE-7)
**目标**: artifact支持版本化和生命周期

**后端交付**:
- `saveArtifact()` 增加字段: `version`, `supersededBy`, `lifecycle`
- `PATCH /api/artifacts/:id/publish` - 发布artifact
- `POST /api/artifacts/:id/supersede` - 标记被替代

**前端交付**:
- `renderArtifactLifecycleBadge()` - lifecycle徽章
- `renderArtifactVersionBadge()` - 版本号徽章
- `showArtifactDetailModal()` - 版本历史入口

## Default Build Order

建议默认按下面顺序开发，不要打乱：

1. `kernel + data model` (L2)
2. `runtime decision` (L4 BE-2)
3. `runtime plan` (L3 BE-3)
4. `capability resolver` (L5 BE-4)
5. `session store`
6. `capability registry`
7. `binding + context assembly`
8. `turn dispatch`
9. `artifact lifecycle` (L7)
10. `approval + recovery`
11. `trace + streaming` (L6)
12. `conversation-native capability ops`
13. `package import/export`

## Anti-Patterns

看到下面情况，默认判定为没有真正接入：

- 前端有 capability picker，但没有 binding store
- prompt 能写到能力说明，但没有 registry writer
- 页面刷新能恢复 UI，但恢复不了 session policy
- artifact 只有文本结果，没有 lifecycle
- 有 trace 页面，但 trace 不能关联到 run/session/turn
- 有 package export 按钮，但没有 compatibility check

## Acceptance Test Matrix

### Session

- 新建 session 后，生成稳定 `sessionId`
- 切换 session 后，binding/context/policy 重新装配
- 刷新后，session manifest 恢复一致
- resume 后，pending approvals 和 binding 不丢

### Turn

- turn override 只影响当前 turn
- pinned capability 不泄漏到后续 turn
- turn 完成后，carryback 正确写回 session

### Capability

- draft 创建成功
- validate 失败时返回结构化错误
- register 后进入 registry
- deprecated 后旧 session 按兼容规则解析
- replace 后 version resolution 稳定

### Artifact

- artifact 从 created -> validated -> committed -> published 正常流转
- published artifact 不被无审批覆盖
- superseded artifact 仍可被旧 trace 回溯

### Approval

- approval request 可查询
- approve / reject / revise / expire 都有确定后果
- blocked run 恢复后不会重复创建审批对象

### Trace

- 每个 run 至少生成一个 trace
- trace 能关联 session / turn / capability / artifact
- streaming 输出的是结构化事件，而不是拼接文案

### Packaging

- export 生成 package manifest
- import 前会跑 compatibility checks
- import 后 capability types / session profiles 可被加载

## Exit Criteria

一个平台只有满足下面 10 条，才算“按 Vertical PROMA 实施手册落地完成”：

1. 有 canonical data model
2. 有 event/api contract
3. 有 session manifest 和 hooks
4. 有 capability registry 和 version rule
5. 有 artifact lifecycle
6. 有 approval decision contract
7. 有 trace chain
8. 有 invalidation / recompilation rule
9. 有 packaging/import/export
10. 有 acceptance test matrix 跑通

## Recommended Next Files

如果继续推进实现，建议下一步把平台代码直接对齐到下面模块名：

- `kernel-loader`
- `session-store`
- `session-orchestrator`
- `capability-binder`
- `capability-registry`
- `capability-compiler`
- `artifact-service`
- `approval-service`
- `trace-service`
- `package-service`
