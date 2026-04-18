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

## Current Anchor Files

当前最关键的锚点文件有：

- `scienceforge-store.js`
- `server.js`
- `src/lib/project-run-phases.js`
- `src/lib/execution-targets.js`
- `src/lib/runtime-targets.js`
- `src/renderer/capability-registry.js`
- `src/renderer/app.js`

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

当前最像“orchestrator + API layer”的文件。

已经承担的职责：

- route 暴露
- project intake
- context assembly
- run event append
- binding dispatch
- chat run finalization
- artifact descriptor 推断

最关键函数：

- `buildProjectContextSnapshot`
- `buildProjectExecutionContext`
- `appendProjectRunEvent`
- `ensureProjectChatRunActive`
- `finalizeProjectChatRun`
- `deriveArtifactDescriptor`
- `handleProjectIntake`
- `executeBinding`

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

## What ScienceForge Already Has

可以视为已经具备的基座骨架：

1. project-level store
2. run-level event append
3. artifact writeback
4. project memory
5. capability provenance UI
6. runtime truth UI
7. binding execution skeleton
8. project file workspace API

## What ScienceForge Still Lacks

如果按 Vertical PROMA 全套基座标准衡量，当前明确缺少：

1. 独立 `SessionManifest`
2. 独立 `TurnEnvelope`
3. 独立 `CapabilityDraft` / `CapabilityRegistryEntry` 后端存储
4. 独立 `PendingApprovalState`
5. 独立 `ApprovalDecision`
6. 独立 `TraceEnvelope`
7. 独立 `ConflictEnvelope`
8. capability / approval / package API
9. session / turn 状态机
10. acceptance tests 对 runtime truth 的正式校验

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
