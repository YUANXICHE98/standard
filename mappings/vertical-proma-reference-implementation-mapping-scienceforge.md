# Vertical PROMA Reference Implementation Mapping For ScienceForge

## Goal

这份文档回答的不是“理想上应该怎么分层”，而是：

- 现在这套通用标准在 `ScienceForge` 代码里已经落到了哪里
- 哪些地方已经有实现骨架
- 哪些地方仍然缺少正式对象、正式 API、正式状态机

参考代码仓库：

- `/Users/cheyuanxi/Documents/projects/scienceforge`

## Reading Rule

这份映射不是说 `ScienceForge` 已经完整实现了 Vertical PROMA。

它的作用是：

1. 标出当前已有的真实落点
2. 标出应该新增或拆分的目标模块
3. 给接手者一张“从这里开始改”的代码地图

## Vertical PROMA L2-L7 Layer Mapping

ScienceForge实现与Vertical PROMA L2-L7层级的映射关系：

| 原L层 | ScienceForge规划层 | 当前状态 | 核心文件 | 关键函数/对象 |
|---|---|---|---|---|
| **L2 业务内核** | `BE-6` 下游数据源 | 已完成 | `kernel-manifest.json`, `src/lib/kernel-manifest.js` | Kernel manifest加载器 |
| **L3 规划理解** | `BE-3 Plan/Orchestrator` + `UI-3 Plan展示` | 部分完成 | `src/lib/runtime-plan.js`, `server.js` | `createRuntimePlan()`, `advanceRuntimePlan()` |
| **L4 参数确认** | `BE-2 Runtime Decision` 下游 + `UI-2 Decision展示` | 部分完成 | `src/lib/runtime-decision.js`, `server.js` | `buildRuntimeDecision()` 六字段 |
| **L5 执行编排** | `BE-4 Capability Bundle/Executor` + `UI-4 Capability展示` | 部分完成 | `src/lib/capability-resolver.js` (新建), `server.js` | `resolveCapabilityBundle()`, `executeCapabilityStep()` |
| **L6 运行时真相** | `BE-5 Trace/Artifact/Recovery` + `BE-1 对象层` + `UI-6 Trace检查` | 大部分完成 | `scienceforge-store.js`, `server.js` | `linkTraceChain()`, 13种trace事件类型 |
| **L7 产物沉淀** | `BE-5 Artifact 部分` + `UI-6 Artifact检查` | 缺版本化 | `scienceforge-store.js` | `saveArtifact()`, 待补充`version/supersededBy/lifecycle` |

## Implementation Priority Order

按ScienceForge Runtime/UI分层规划的执行顺序：

```
P0: BE-2 Runtime Decision → BE-3 Plan/Orchestrator → Trace Chain Linkage
P1: createRuntimePlan() 持久化 → capability-resolver.js → runtime-executor.js
P2: UI-2 Decision 卡片 → UI-3 Plan 展示
P3: BE-4 Capability Bundle/Executor
P4: UI-4 Capability 展示
P5: BE-5 Trace/Artifact/Recovery 完善
P6: UI-5 Runtime 控制 + UI-6 Trace/Artifact 检查
P7: L7 Artifact 版本化
```

## Current Anchor Files

当前最关键的锚点文件有：

- `scienceforge-store.js` - store层，包含trace/artifact/run持久化
- `server.js` - orchestrator + API层
- `src/lib/runtime-decision.js` - BE-2 Runtime Decision层
- `src/lib/runtime-plan.js` - BE-3 Plan/Orchestrator层
- `src/lib/capability-resolver.js` - BE-4 Capability Bundle层（新建）
- `src/lib/project-run-phases.js` - run phase归一化
- `src/lib/execution-targets.js` - runtime truth UI
- `src/lib/runtime-targets.js` - runtime类型定义
- `src/renderer/capability-registry.js` - capability provenance UI
- `src/renderer/app.js` - 前端主界面

## Module Mapping

| Concern | Required Module | Current ScienceForge File | Current Status | Gap |
|---|---|---|---|---|
| project/session persistence | `session-store` | `scienceforge-store.js` | 已有 project/run/artifact/memory store 骨架 | 还没有独立 `SessionManifest` / `TurnEnvelope` store |
| run lifecycle | `run-store` | `scienceforge-store.js` | `startRun` / `appendRunEvent` / `finishRun` 已存在 | 缺少标准化 `PendingApprovalState` 与 `TraceEnvelope` |
| artifact lifecycle | `artifact-service` | `scienceforge-store.js`, `server.js` | `saveArtifact` / `updateArtifact` / `listArtifacts` 已存在 | 缺少正式 `ArtifactState`、publish/supersede 策略 |
| memory store | `memory-service` | `scienceforge-store.js`, `server.js` | `addMemoryEntry` / `upsertMemoryEntry` 已存在 | 缺少 session-scope / turn-scope 显式隔离规则 |
| context assembly | `context-assembler` | `server.js` | `buildProjectContextSnapshot`, `buildProjectExecutionContext` 已存在 | 还没有独立 `ContextSourceDescriptor` 和 invalidation 队列 |
| run phase normalization | `run-phase-normalizer` | `src/lib/project-run-phases.js`, `server.js` | phase 归一化已存在 | 还没有 session/turn/capability/artifact/approval 状态机对象 |
| capability provenance UI | `capability-registry` | `src/renderer/capability-registry.js` | origin/alignment/rationale 已展示 | 缺少正式后端 `CapabilityRegistryEntry` 与版本演化 |
| runtime truth UI | `runtime-targets` | `src/lib/execution-targets.js`, `src/lib/runtime-targets.js` | `real / partial / planned` 已有展示雏形 | 缺少和真实运行时闭环校验 |
| binding dispatch | `capability-binder` | `server.js` | `executeBinding`, `getBindingTimeoutMs`, workflow bindings 已存在 | 缺少 session binding / turn binding 正式对象 |
| chat run finalization | `run-finalizer` | `server.js` | `ensureProjectChatRunActive`, `finalizeProjectChatRun` 已存在 | 缺少 turn-level finalize contract |
| project intake | `project-intake-service` | `server.js` | `handleProjectIntake` 已存在 | 缺少标准化 `ArtifactState` / `ScopeEnvelope` 输出 |
| API surface | `project-api` | `server.js` | 已有 `/api/projects/*`, `/runs`, `/artifacts`, `/memory` | 缺少 `/sessions`, `/turns`, `/capabilities`, `/approvals`, `/packages` |

## File-Level Responsibility Map

### `scienceforge-store.js`

当前最像“shared shell store 层”的文件。

已经承担的职责：

- project 持久化
- run 持久化
- artifact 持久化
- memory 持久化
- history snapshot
- 工作区文件读写

最关键的方法：

- `ensureProject`
- `getProjectState`
- `updateProjectState`
- `startRun`
- `appendRunEvent`
- `finishRun`
- `saveArtifact`
- `updateArtifact`
- `getRunDetail`
- `addMemoryEntry`
- `upsertMemoryEntry`

建议新增或拆分出的正式对象：

- `SessionManifest`
- `TurnEnvelope`
- `PendingApprovalState`
- `ArtifactState`
- `TraceEnvelope`
- `ConflictEnvelope`

### `server.js`

当前最像”orchestrator + API layer”的文件。

已经承担的职责：

- route 暴露
- project intake
- context assembly
- run event append
- binding dispatch
- chat run finalization
- artifact descriptor 推断
- **BE-2 Runtime Decision集成**（已接入chat主链路）
- **BE-3 Plan状态推进**（`advanceRuntimePlan()`已调用）
- **SSE流签名**（已包含`runtimeDecision`和`runtimePlan`）

最关键函数：

- `buildProjectContextSnapshot`
- `buildProjectExecutionContext`
- `appendProjectRunEvent`
- `ensureProjectChatRunActive`
- `finalizeProjectChatRun`
- `deriveArtifactDescriptor`
- `handleProjectIntake`
- `executeBinding`
- **NEW**: `buildRuntimeDecision()` 集成点（约4352-4360行）
- **NEW**: `createRuntimePlan()` 集成点（约4415-4421行）
- **NEW**: `markPlanStepBlocked()` / `resumePlanFromBlocked()` 调用

SSE流签名更新：
```js
function buildRunStreamSignature(detail) {
  const runtimeDecision = detail.runtimeDecision ? JSON.stringify(detail.runtimeDecision) : '';
  const runtimePlan = detail.runtimePlan ? JSON.stringify(detail.runtimePlan) : '';
  return [
    detail.status,
    eventsCount,
    artifactCount,
    lastEventAt,
    updatedAt,
    runtimeDecision,   // 新增：检测decision变化
    runtimePlan        // 新增：检测plan变化
  ].join('|');
}
```

下一步应拆出的标准模块：

- `session-service`
- `turn-service`
- `approval-service`
- `trace-service`
- `capability-registry-service`
- `capability-draft-service`

### `src/renderer/capability-registry.js`

当前是 capability provenance 的前端真相源。

已经做对的部分：

- 有 category
- 有 `origin`
- 有 `alignmentDecision`
- 有 `rationale`
- 能区分 `research` / `remote` / `automation`

缺口：

- 这些字段还没有后端 registry 对象支撑
- 没有 capability version / compatibility / deprecated 解析链

### `src/lib/project-run-phases.js`

当前是 run phase 归一化层。

已经做对的部分：

- 把事件类型映射成人可读 phase
- 能把 fallback 收尾显式表达出来

缺口：

- 这只是 run phase，不等于正式 `TurnStateMachine`
- 还缺 session / capability / artifact / approval 正式状态机

### `src/lib/execution-targets.js` 和 `src/lib/runtime-targets.js`

当前是 runtime truth UI 层。

已经做对的部分：

- 明确区分 `real / partial / planned`
- 不再把 UI 上的“能切换模型”误说成完整 agent runtime

缺口：

- 缺少自动验真测试，把 UI 声明和真实实现一一对照

## What ScienceForge Already Has (P0 Completed)

可以视为已经具备的基座骨架：

1. **L2 业务内核** (BE-6)
   - `kernel-manifest.json` - 平台业务定义
   - `src/lib/kernel-manifest.js` - 内核加载器，含校验和摘要生成
   - `proma-alignment.js` - 新增kernel-manifest对齐区域
   - server端点：`/api/projects/:projectId/kernel-manifest`, `/validate`, `/summary`
   
2. **BE-2 Runtime Decision层** (L3/L4后端基础)
   - `buildRuntimeDecision()` 函数存在，已接入chat主链路
   - 六个正式字段：`taskHardness`, `runtimeKind`, `approvalMode`, `clarifyNeeded`, `capabilityBundle`, `decisionReason`
   - `runtimeDecision` 写入 run / session / turn 三层对象
   - SSE流签名包含 `runtimeDecision` 用于变更检测

3. **BE-3 Plan/Orchestrator层** (L3规划理解核心)
   - `createRuntimePlan()` 已接入主链路
   - Plan对象结构完整：`id`, `runId`, `projectId`, `workflowId`, `status`, `currentStepIndex`, `steps`
   - Step结构：`stepId`, `index`, `name`, `label`, `planStepType`, `phase`, `status`, `capabilityId`, `artifactId`, `startedAt`, `completedAt`, `blockedAt`, `failedAt`, `error`
   - `advanceRuntimePlan()` 已在chat/agent/finalize三处调用
   - `markPlanStepBlocked()` / `resumePlanFromBlocked()` 已接入approval流程
   - SSE流签名包含 `runtimePlan` 用于变更检测

4. **BE-5 Trace/Artifact/Recovery层** (L6运行时真相)
   - `linkTraceChain()` 方法 - 关联decision/plan/capability/artifact到trace
   - 13种标准Trace事件类型定义
   - `appendTraceEvent()` 扩展支持新事件类型字段自动更新
   - Trace事件写入：decision_reached, plan_created, capability_execution_started/completed/failed

5. **BE-4 Capability Bundle层** (L5执行编排 - 部分)
   - `src/lib/capability-resolver.js` 新建
   - `parseExplicitCapabilityRefs()` - 解析@skillName和/mcpName格式
   - `resolveCapabilityBundle()` - 统一解析能力包
   - `mergeCapabilityBundle()` - 合并显式引用和自动推断

6. 原有基座骨架：
   - project-level store
   - run-level event append
   - artifact writeback
   - project memory
   - capability provenance UI
   - runtime truth UI
   - binding execution skeleton
   - project file workspace API

## What ScienceForge Still Lacks (P1-P7 TODO)

如果按 Vertical PROMA 全套基座标准衡量，当前明确缺少：

### P1 执行层重构（进行中）
1. `createRuntimePlan()` 完整持久化 - runtimePlan独立存储
2. `runtime-executor.js` - 统一封装skill/mcp执行逻辑
3. `runtime-orchestrator.js` - 运行时调度器
4. server.js使用新模块重构执行入口
5. Approval生命周期补充（expired/escalated状态）

### P2 UI层（待开始）
6. UI-2: Decision卡片前端展示
7. UI-3: Plan步骤列表前端展示
8. `renderRuntimeDecisionCard()` - taskHardness/runtimeKind/approvalMode展示
9. `renderRuntimePlan()` - plan step渲染

### P3-P4 Capability执行（部分开始）
10. `executeCapabilityStep()` - 统一执行入口
11. `capabilityBundleResult` 写入run对象
12. UI-4: Capability执行账单列表

### P5-P6 Trace/Artifact完善（大部分有基础）
13. `markPlanStepFailed()` 接入错误处理
14. `bindCapabilityToPlanStep()` / `bindArtifactToPlanStep()` 接入执行流程
15. UI-5: Runtime控制（继续/重试/停止按钮）
16. UI-6: Trace证据链面板

### P7 L7产物沉淀（未开始）
17. Artifact版本化字段：`version`, `supersededBy`, `lifecycle`
18. `PATCH /api/projects/:projectId/artifacts/:artifactId/publish`
19. `POST /api/projects/:projectId/artifacts/:artifactId/supersede`
20. UI-6: lifecycle徽章、版本历史、状态转换按钮

### 标准对象层
21. 独立 `SessionManifest` 存储
22. 独立 `TurnEnvelope` 存储
23. 独立 `CapabilityDraft` / `CapabilityRegistryEntry` 后端存储
24. 独立 `PendingApprovalState` 完整实现
25. 独立 `TraceEnvelope` 正式对象
26. capability / approval / package 独立API
27. session / turn 状态机完整实现
28. acceptance tests 对 runtime truth 的正式校验

## Recommended Refactor Order

建议按下面顺序落代码，不要反过来：

1. 在 `scienceforge-store.js` 中补 `SessionManifest`、`TurnEnvelope`、`PendingApprovalState`、`ArtifactState`
2. 在 `server.js` 中补 `/api/projects/:projectId/sessions`、`/api/sessions/:sessionId/turns`、`/api/approvals/*`
3. 把 `appendProjectRunEvent` 升级为正式 `EventEnvelope` 写入
4. 把 `src/renderer/capability-registry.js` 对接后端 capability registry
5. 把 `execution-targets.js` 的 truth 声明接到 acceptance tests

## Implementation Acceptance

只有当下面几件事同时成立，才算 ScienceForge 真正对齐了这套基座：

1. store 中存在 session / turn / approval 正式对象
2. API 中存在 session / turn / capability / approval 正式接口
3. renderer 不再单靠前端常量充当 registry 真相
4. run phase、artifact、approval 都能回放
5. `real / partial / planned` 有测试而不是口头说明
