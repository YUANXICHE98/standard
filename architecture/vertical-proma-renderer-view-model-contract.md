# Vertical PROMA Renderer View Model Contract

## Goal

这份文档定义桌面端 `renderer` 应消费和产出的前端视图对象。

它解决的是：

- renderer 到底应该接哪些 view model
- view model 和 runtime object 的边界是什么
- 哪些字段属于显示层，哪些字段必须保留真相引用

## Core Rule

view model 不是后端对象的随意拍平，也不是前端自己发明的新真相。

每个 view model 都必须同时保留：

1. `id`
2. `sourceRef`
3. `display fields`
4. `status fields`
5. `actions`

## Shared Shape

```js
const BaseViewModel = {
  id: '<ui-object-id>',
  kind: '<session|turn|artifact|approval|capability|timeline-item>',
  sourceRef: {
    objectType: '<canonical-object-type>',
    objectId: '<canonical-object-id>'
  },
  title: '<primary-label>',
  subtitle: '<secondary-label>',
  badges: [],
  status: {
    code: '<stable-status-code>',
    label: '<ui-label>'
  },
  actions: [],
  meta: {}
}
```

## Session View Model

```js
const SessionViewModel = {
  id,
  kind: 'session',
  sourceRef: { objectType: 'SessionManifest', objectId: sessionId },
  title: '<session title>',
  subtitle: '<runtime kind + profile>',
  state: '<created|active|blocked|paused|merged|handed-off|closed>',
  runtimeKind: '<chat|agent>',
  profileId: '<profile-id>',
  lineage: {
    parentSessionId: '<session-id|null>',
    handoffFrom: '<session-id|null>'
  },
  counters: {
    pendingApprovals: 0,
    openArtifacts: 0,
    activeRuns: 0
  },
  lastActivityAt: '<timestamp>',
  actions: ['open', 'resume', 'branch', 'inspect']
}
```

## Turn View Model

```js
const TurnViewModel = {
  id,
  kind: 'turn',
  sourceRef: { objectType: 'TurnEnvelope', objectId: turnId },
  inputPreview: '<short preview>',
  state: '<received|normalized|ready|running|blocked|completed|failed|cancelled>',
  runId: '<run-id|null>',
  temporaryPolicySummary: '<summary|null>',
  temporaryBindingSummary: '<summary|null>',
  outputRef: '<artifact-or-message-ref|null>',
  carrybackSummary: '<summary|null>',
  actions: ['open', 'retry', 'inspect']
}
```

## Artifact View Model

```js
const ArtifactViewModel = {
  id,
  kind: 'artifact',
  sourceRef: { objectType: 'ArtifactState', objectId: artifactId },
  artifactType: '<artifact-type-id>',
  title: '<artifact title>',
  lifecycle: '<created|validated|committed|published|archived|superseded>',
  versionLabel: '<version label>',
  producedBy: {
    sessionId: '<session-id>',
    turnId: '<turn-id|null>',
    runId: '<run-id|null>'
  },
  relations: {
    supersedes: '<artifact-id|null>',
    supersededBy: '<artifact-id|null>'
  },
  actions: ['open', 'compare', 'publish', 'inspect']
}
```

## Approval View Model

```js
const ApprovalViewModel = {
  id,
  kind: 'approval',
  sourceRef: { objectType: 'PendingApprovalState', objectId: approvalId },
  requestedAction: '<requested action>',
  status: '<requested|pending|approved|rejected|revised|expired|cancelled>',
  riskLevel: '<risk-level>',
  decisionObjectRef: '<object-ref>',
  scopeSummary: '<workspace/project/session/run summary>',
  expectedEffectsSummary: '<short text>',
  requestedAt: '<timestamp>',
  expiresAt: '<timestamp|null>',
  actions: ['approve', 'reject', 'revise', 'inspect']
}
```

## Capability View Model

```js
const CapabilityViewModel = {
  id,
  kind: 'capability',
  sourceRef: { objectType: 'CapabilityRegistryEntry', objectId: capabilityId },
  title: '<capability title>',
  capabilityType: '<capability-type>',
  origin: '<proma-shared|vertical-native|third-party|platform-local>',
  alignmentDecision: '<adopt|adapt|local-only|reject>',
  supportStatus: '<real|partial|planned>',
  runtimeKinds: ['chat', 'agent'],
  engineSummary: '<engines>',
  rationale: '<short rationale>',
  actions: ['inspect', 'filter-by-similar', 'show-dependencies']
}
```

## Timeline Item View Model

```js
const TimelineItemViewModel = {
  id,
  kind: 'timeline-item',
  sourceRef: { objectType: 'EventEnvelope', objectId: eventId },
  eventType: '<event-type>',
  timestamp: '<timestamp>',
  actorLabel: '<actor>',
  title: '<event title>',
  description: '<user-visible summary>',
  linkedRefs: ['<session-id>', '<turn-id>', '<artifact-id>'],
  severity: '<info|warning|error>',
  actions: ['open-source-object', 'inspect-event']
}
```

## Renderer Action Contract

renderer 不直接执行业务动作，而是声明用户意图。

```js
const ViewAction = {
  actionId: '<action-id>',
  actionType: '<resume-session|submit-approval|open-artifact>',
  targetRef: {
    objectType: '<canonical-object-type>',
    objectId: '<canonical-object-id>'
  },
  params: {}
}
```

## Display-Only Derived Fields

允许前端派生但不得写回真相源的字段：

- badge color
- grouped timeline label
- shortened title
- relative time
- sort weight
- filter token

## Forbidden Renderer Inventions

renderer 不得自行发明这些字段并拿它们当平台真相：

- fake lifecycle state
- fake support status
- fake approval terminal state
- fake publish success
- fake resumable flag

## Acceptance

只有当下面条件同时成立时，renderer view model 才算合格：

1. 每个核心 view model 都能回指 canonical object
2. 状态字段都能映射正式状态机或正式 registry 字段
3. action 只是意图，不是前端本地执行
4. 允许视觉派生字段，但不允许真相派生字段
