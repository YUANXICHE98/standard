# Vertical PROMA Canonical Data Model

## Goal

这份文档回答的不是“边界怎么判”，而是：

- 如果别人要直接拿这套 `Vertical PROMA` 去完善一个平台，最少必须实现哪些核心对象
- 这些对象之间的 source of truth 在哪里
- 哪些对象是持久化对象，哪些是运行时对象，哪些是编译产物

它是下面两份文档的实施补充：

- `docs/standards/vertical-proma-boundary-standard.md`
- `docs/architecture/proma-shared-shell-runtime.md`

## Source Of Truth Rule

任何平台接入 `Vertical PROMA` 时，必须先明确下面三类对象：

1. `persistent models`
   - 可落盘
   - 会跨刷新、跨重启存在
2. `runtime models`
   - 只在当前运行中存在
   - 可由持久化对象恢复
3. `compiled models`
   - 由 kernel、session、capability 等对象派生
   - 可以缓存，但不能当作唯一真相

统一原则：

- `manifest` 是真相
- `runtime state` 是执行态
- `compiled prompt/context` 是派生态

## Minimum Source Of Truth Catalog

为了避免“schema 片段很多，但没人知道哪份才算真相”，下面这张表必须先定死。

| Object | Model Class | Source Of Truth | Why It Exists |
|---|---|---|---|
| `VerticalKernelManifest` | persistent | vertical package / kernel manifest | 定义业务正确性，不允许只存在于 prompt |
| `SessionManifest` | runtime + persistent snapshot | session store | 定义当前会话的 runtime、policy、context、binding |
| `TurnEnvelope` | runtime + persisted history | turn store / run history | 定义当前 turn 的输入、override、carryback |
| `CapabilityDraft` | persistent | draft registry | 定义自然语言能力管理中的草案态 |
| `CapabilityRegistryEntry` | persistent | capability registry | 定义某个能力实例的可见性、版本、来源、支持状态 |
| `ArtifactState` | persistent | artifact store | 定义产物生命周期与 supersede/publish 规则 |
| `TraceEnvelope` | runtime + persistent | trace store | 定义 run / capability / artifact 的关联链 |
| `PendingApprovalState` | runtime + persistent | approval store | 定义阻塞动作、审批状态、恢复入口 |
| `VerticalPackageManifest` | persistent | package store | 定义一个 vertical 的可导入/导出边界 |
| `ScopeEnvelope` | shared reference object | shared shell scope contract | 统一 workspace/project/session/turn/run/artifact 范围 |
| `ApprovalDecision` | persistent | approval log | 记录 approve / reject / revise / expire 的正式结论 |
| `FailureEnvelope` | runtime + persistent | failure / recovery store | 定义错误类型、恢复策略、升级动作 |
| `InvalidationTask` | compiled / queued task | compilation invalidation queue | 定义何时需要重编译、重绑、刷新上下文 |
| `ConflictEnvelope` | runtime + persistent | conflict detector | 定义 capability / artifact / package 冲突 |

## Entity Graph

最小对象图如下：

```text
VerticalPackage
  -> VerticalKernelManifest
  -> SessionProfile[]
  -> CapabilityType[]
  -> ArtifactTemplate[]
  -> CompatibilityRule[]

Workspace
  -> Project[]

Project
  -> Session[]
  -> CapabilityRegistryEntry[]
  -> Artifact[]
  -> MemoryEntry[]
  -> Run[]

Session
  -> Turn[]
  -> SessionCapabilityBinding
  -> SessionPolicySnapshot

Turn
  -> TurnEnvelope
  -> Run[]
  -> TraceSpan[]

CapabilityRegistryEntry
  -> CapabilityVersion[]
  -> CapabilityDraft[]

Run
  -> TraceSpan[]
  -> Artifact[]
  -> PendingApprovalState[]
```

## Persistent Models

### VerticalPackageManifest

用于导出、迁移、复用一个 vertical。

```js
const VerticalPackageManifest = {
  packageId: '<package-id>',
  version: '<semver>',
  kernelRef: '<kernel-ref>',
  capabilityTypeRefs: ['<capability-type-ref>'],
  sessionProfileRefs: ['<session-profile-ref>'],
  artifactTemplateRefs: ['<artifact-template-ref>'],
  compatibilityChecks: ['<compatibility-check-ref>']
}
```

### VerticalKernelManifest

这是 vertical 的业务真相。

```js
const VerticalKernelManifest = {
  id: '<vertical-id>',
  mission: '<mission>',
  users: ['<user-role>'],
  entities: ['<entity-type>'],
  taskFamilies: ['<task-family-ref>'],
  artifactTypes: ['<artifact-type-ref>'],
  capabilityTypes: ['<capability-type-ref>'],
  sessionProfiles: ['<session-profile-ref>'],
  policies: ['<policy-ref>'],
  evaluationRules: ['<evaluation-rule-ref>']
}
```

### SessionProfile

它不是运行中的会话，而是“会话模板”。

```js
const SessionProfile = {
  id: '<session-profile-id>',
  appliesTo: ['<task-family-id>'],
  defaultRuntime: '<runtime-kind>',
  defaultPolicy: {
    permission: '<permission-mode>',
    thinking: '<thinking-config>',
    effort: '<effort-level>',
    budget: '<budget-policy>'
  },
  visibleContextSources: ['<context-source-id>'],
  visibleCapabilitySets: ['<capability-set-id>'],
  resumeStrategy: '<resume-strategy>'
}
```

### CapabilityType

定义一类能力对象，不定义某个具体实例。

```js
const CapabilityType = {
  id: '<capability-type-id>',
  archetype: '<archetype>',
  fields: ['<field-id>'],
  composeFrom: ['<dependency-type-id>'],
  validators: ['<validator-id>'],
  lifecycle: ['draft', 'validated', 'registered', 'deprecated'],
  compatibilityPolicy: '<compatibility-policy>'
}
```

### CapabilityRegistryEntry

定义一个具体能力实例。

```js
const CapabilityRegistryEntry = {
  capabilityId: '<capability-id>',
  canonicalId: '<canonical-id>',
  aliases: ['<alias>'],
  capabilityType: '<capability-type-id>',
  supportStatus: '<support-status>',
  origin: '<origin>',
  currentVersion: '<version-id>',
  visibleScopes: ['<scope-id>'],
  deprecated: false
}
```

### CapabilityVersion

解决演化和兼容性。

```js
const CapabilityVersion = {
  versionId: '<version-id>',
  capabilityId: '<capability-id>',
  semver: '<semver>',
  backwardCompatible: true,
  supersedes: ['<version-id>'],
  migrationStrategy: '<migration-strategy>',
  payloadRef: '<compiled-or-source-payload-ref>'
}
```

### CapabilityDraft

用于自然语言能力管理链路中的草案态。

```js
const CapabilityDraft = {
  draftId: '<draft-id>',
  capabilityType: '<capability-type-id>',
  op: '<capability-op>',
  sourceIntent: '<user-intent>',
  dependencies: ['<capability-id>'],
  spec: {
    objective: '',
    inputs: [],
    logic: [],
    outputs: []
  },
  validationPlan: ['<validation-step-id>'],
  publication: {
    targetRegistry: '<registry-key>',
    approvalRequired: true
  },
  status: 'draft'
}
```

### Project

这是平台中的业务容器。

```js
const Project = {
  projectId: '<project-id>',
  workspaceId: '<workspace-id>',
  verticalId: '<vertical-id>',
  name: '<name>',
  metadata: {},
  currentSessionId: '<session-id>'
}
```

### Artifact

产物是结构化业务对象，不是日志别名。

```js
const Artifact = {
  artifactId: '<artifact-id>',
  artifactType: '<artifact-type-id>',
  lifecycle: '<artifact-lifecycle-state>',
  projectId: '<project-id>',
  producedByRunId: '<run-id>',
  visibleScopes: ['<scope-id>'],
  supersedes: ['<artifact-id>'],
  payloadRef: '<payload-ref>'
}
```

### MemoryEntry

记忆必须显式绑定 scope。

```js
const MemoryEntry = {
  memoryId: '<memory-id>',
  memoryType: '<memory-type>',
  scope: '<scope-id>',
  sourceRef: '<artifact-or-run-ref>',
  payloadRef: '<payload-ref>'
}
```

### ApprovalRequest

```js
const ApprovalRequest = {
  approvalId: '<approval-id>',
  scope: '<scope-id>',
  decisionObjectRef: '<object-ref>',
  requestedBy: '<runtime-component>',
  decisionOptions: ['approve', 'reject', 'revise', 'expire'],
  status: '<approval-status>'
}
```

### ScopeEnvelope

所有跨对象引用都应统一用同一层 scope，而不是每个 API 自己拼一套字段。

```js
const ScopeEnvelope = {
  workspaceId: '<workspace-id>',
  projectId: '<project-id>',
  sessionId: '<session-id>',
  turnId: '<turn-id>',
  runId: '<run-id>',
  artifactId: '<artifact-id>'
}
```

## Runtime Models

### SessionManifest

这是运行态会话对象的真相。

```js
const SessionManifest = {
  sessionId: '<session-id>',
  projectId: '<project-id>',
  profileId: '<session-profile-id>',
  runtimeKind: '<runtime-kind>',
  policy: {
    permission: '<permission-mode>',
    thinking: '<thinking-config>',
    effort: '<effort-level>',
    budget: '<budget-policy>'
  },
  context: {
    sources: ['<context-source-id>'],
    memoryScopes: ['<memory-scope-id>'],
    artifactScopes: ['<artifact-scope-id>'],
    workspaceScopes: ['<workspace-scope-id>']
  },
  capabilityBindingRef: '<binding-id>',
  lifecycle: {
    resumable: true,
    branchable: true,
    mergeable: false
  }
}
```

### SessionCapabilityBinding

```js
const SessionCapabilityBinding = {
  bindingId: '<binding-id>',
  sessionId: '<session-id>',
  visible: ['<capability-id>'],
  pinned: ['<capability-id>'],
  temporary: ['<capability-id>'],
  denied: ['<capability-id>'],
  resolutionOrder: ['pinned', 'temporary', 'profile-default', 'global-default']
}
```

### SessionPolicySnapshot

```js
const SessionPolicySnapshot = {
  snapshotId: '<snapshot-id>',
  sessionId: '<session-id>',
  engine: '<engine-id>',
  modelRouting: '<routing-id>',
  permission: '<permission-mode>',
  thinking: '<thinking-config>',
  effort: '<effort-level>',
  timeoutPolicy: '<timeout-policy>',
  retryPolicy: '<retry-policy>'
}
```

### TurnEnvelope

```js
const TurnEnvelope = {
  turnId: '<turn-id>',
  sessionId: '<session-id>',
  input: '<user-input>',
  temporaryPolicy: {
    permission: '<optional-override>',
    thinking: '<optional-override>',
    effort: '<optional-override>'
  },
  temporaryBinding: {
    pinned: ['<capability-id>'],
    temporary: ['<capability-id>']
  },
  carryback: {
    persistToSession: ['<field-key>'],
    volatileOnly: ['<field-key>']
  }
}
```

### Run

```js
const Run = {
  runId: '<run-id>',
  sessionId: '<session-id>',
  turnId: '<turn-id>',
  runtimeKind: '<runtime-kind>',
  status: '<run-status>',
  pendingApprovals: ['<approval-id>'],
  traceIds: ['<trace-id>']
}
```

### PendingApprovalState

```js
const PendingApprovalState = {
  approvalId: '<approval-id>',
  runId: '<run-id>',
  sessionId: '<session-id>',
  decisionObjectRef: '<object-ref>',
  requestedAction: '<action-id>',
  status: 'requested',
  expiresAt: '<timestamp>',
  blockedAtPhase: '<phase-id>',
  resumeToken: '<resume-token>'
}
```

### TraceEnvelope

```js
const TraceEnvelope = {
  traceId: '<trace-id>',
  parentTraceId: '<parent-trace-id>',
  workspaceId: '<workspace-id>',
  projectId: '<project-id>',
  sessionId: '<session-id>',
  turnId: '<turn-id>',
  runId: '<run-id>',
  capabilityId: '<capability-id>',
  artifactId: '<artifact-id>'
}
```

### FailureEnvelope

```js
const FailureEnvelope = {
  failureId: '<failure-id>',
  kind: '<failure-kind>',
  scope: '<scope-id>',
  retryable: true,
  compensationRequired: false,
  recoveryStrategy: '<recovery-strategy>'
}
```

### ApprovalDecision

```js
const ApprovalDecision = {
  decisionId: '<decision-id>',
  approvalId: '<approval-id>',
  actorId: '<actor-id>',
  decision: 'approve',
  rationale: '<reason>',
  decidedAt: '<timestamp>',
  patch: {}
}
```

### ConflictEnvelope

```js
const ConflictEnvelope = {
  conflictId: '<conflict-id>',
  scope: '<scope-id>',
  conflictType: '<capability-artifact-package>',
  subjects: ['<object-ref>'],
  severity: '<low-medium-high>',
  resolutionStrategy: '<strategy-id>',
  status: '<detected-resolved-escalated>'
}
```

### ArtifactState

`Artifact` 是对象定义，`ArtifactState` 是生命周期状态快照。

```js
const ArtifactState = {
  artifactId: '<artifact-id>',
  lifecycle: '<created-validated-committed-published-archived-superseded>',
  mutable: false,
  visibleScopes: ['<scope-id>'],
  publishedAt: '<timestamp>',
  supersedes: ['<artifact-id>'],
  supersededBy: '<artifact-id>',
  lastValidatedAt: '<timestamp>'
}
```

## Compiled Models

### ContextSourceDescriptor

```js
const ContextSourceDescriptor = {
  sourceId: '<source-id>',
  sourceKind: '<source-kind>',
  scope: '<scope-id>',
  freshnessPolicy: '<freshness-policy>',
  priority: '<priority>',
  truncationPolicy: '<truncation-policy>'
}
```

### PromptBundle

```js
const PromptBundle = {
  bundleId: '<bundle-id>',
  sessionId: '<session-id>',
  turnId: '<turn-id>',
  sharedShellPrompt: '<prompt-ref>',
  verticalKernelAppendix: '<prompt-ref>',
  taskPrompt: '<prompt-ref>'
}
```

### InvalidationTask

```js
const InvalidationTask = {
  taskId: '<task-id>',
  trigger: '<trigger-kind>',
  affectedScopes: ['<scope-id>'],
  affectedArtifacts: ['<artifact-id>'],
  actions: ['recompile-prompt', 'rebind-capabilities', 'refresh-context']
}
```

## Canonical Relationships

必须稳定成立的关系：

- `VerticalKernelManifest -> SessionProfile`
- `VerticalKernelManifest -> CapabilityType`
- `CapabilityType -> CapabilityRegistryEntry`
- `CapabilityRegistryEntry -> CapabilityVersion`
- `CapabilityRegistryEntry -> CapabilityDraft`
- `Project -> SessionManifest`
- `SessionManifest -> SessionCapabilityBinding`
- `SessionManifest -> SessionPolicySnapshot`
- `SessionManifest -> TurnEnvelope`
- `TurnEnvelope -> Run`
- `Run -> Artifact`
- `Run -> TraceEnvelope`
- `Run -> ApprovalRequest`

## Persistence Recommendations

建议最少分 4 层存储：

1. `registry store`
   - kernel
   - capability types
   - package manifests
2. `project store`
   - projects
   - artifacts
   - memory
3. `session store`
   - session manifests
   - policy snapshots
   - bindings
   - turns
4. `execution store`
   - runs
   - traces
   - failures
   - approvals

## Invariants

实现时至少保证这些不变量：

- 一个 `TurnEnvelope` 只能属于一个 `SessionManifest`
- 一个 `Run` 只能绑定一个 `turnId`
- `CapabilityRegistryEntry.currentVersion` 必须指向现存 `CapabilityVersion`
- `Artifact.lifecycle = published` 时不能被无审批覆盖
- `SessionCapabilityBinding.visible` 只能引用存在且可见的 capability
- `TraceEnvelope` 至少要能回溯到 `sessionId` 和 `turnId`

## What This Document Unlocks

有了这份 canonical data model，别人拿到 `Vertical PROMA` 后就不再只是理解原则，而是可以直接：

- 建表或建文件结构
- 设计 session store / capability registry / trace store
- 判断哪些对象该持久化
- 判断哪些对象只是运行时派生态
