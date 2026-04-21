# Vertical PROMA Event And API Contract

## Goal

这份文档回答的是：

- 一套 `Vertical PROMA` 平台在前后端、服务层、运行时之间应如何通信
- 哪些事件必须稳定存在
- 哪些 API 必须存在，别人才能直接照着接平台

它不依赖具体框架，可以映射到：

- REST
- IPC
- WebSocket / SSE
- message bus

## Event Design Principles

统一原则：

- 事件要描述“状态变化”，不是 UI 文案
- 同一对象的 lifecycle 事件必须可追踪
- 所有事件都必须携带足够 scope 信息
- 用户可见事件和内部事件可以分层，但关联 id 必须稳定

## Common Event Envelope

所有事件统一包一层：

```js
const EventEnvelope = {
  eventId: '<event-id>',
  eventType: '<event-type>',
  emittedAt: '<timestamp>',
  traceId: '<trace-id>',
  scope: {
    workspaceId: '<workspace-id>',
    projectId: '<project-id>',
    sessionId: '<session-id>',
    turnId: '<turn-id>',
    runId: '<run-id>'
  },
  actor: {
    actorType: '<user-agent-system>',
    actorId: '<actor-id>'
  },
  payload: {}
}
```

## Required Event Families

### Session Events

- `session.created`
- `session.hydrated`
- `session.switched`
- `session.persisted`
- `session.resumed`
- `session.destroyed`
- `session.branched`
- `session.merged`
- `session.handed_off`

最小 payload：

```js
{
  sessionId: '<session-id>',
  profileId: '<session-profile-id>',
  runtimeKind: '<runtime-kind>'
}
```

### Turn Events

- `turn.received`
- `turn.normalized`
- `turn.overrides_applied`
- `turn.dispatched`
- `turn.completed`
- `turn.failed`

最小 payload：

```js
{
  turnId: '<turn-id>',
  inputRef: '<input-ref>',
  temporaryPolicy: {},
  temporaryBinding: {}
}
```

### Context Events

- `context.assembled`
- `context.invalidated`
- `context.recompiled`

最小 payload：

```js
{
  sessionId: '<session-id>',
  sourceRefs: ['<context-source-id>'],
  affectedScopes: ['<scope-id>']
}
```

### Capability Events

- `capability.resolved`
- `capability.binding_changed`
- `capability.draft_created`
- `capability.validated`
- `capability.registered`
- `capability.version_resolved`
- `capability.deprecated`
- `capability.conflict_detected`

最小 payload：

```js
{
  capabilityId: '<capability-id>',
  capabilityType: '<capability-type-id>',
  versionId: '<version-id>',
  status: '<status>'
}
```

### Approval Events

- `approval.requested`
- `approval.updated`
- `approval.decided`
- `approval.expired`

最小 payload：

```js
{
  approvalId: '<approval-id>',
  decisionObjectRef: '<object-ref>',
  status: '<approval-status>'
}
```

### Run Events

- `run.created`
- `run.started`
- `run.progressed`
- `run.blocked`
- `run.completed`
- `run.failed`
- `run.compensated`

最小 payload：

```js
{
  runId: '<run-id>',
  runtimeKind: '<runtime-kind>',
  status: '<run-status>'
}
```

### Artifact Events

- `artifact.created`
- `artifact.validated`
- `artifact.committed`
- `artifact.published`
- `artifact.archived`
- `artifact.superseded`

最小 payload：

```js
{
  artifactId: '<artifact-id>',
  artifactType: '<artifact-type-id>',
  lifecycle: '<artifact-lifecycle-state>'
}
```

### Trace And Failure Events

- `trace.span_opened`
- `trace.span_closed`
- `failure.detected`
- `failure.recovery_started`
- `failure.recovered`
- `failure.escalated`

### Vertical PROMA Runtime Events (ScienceForge Implementation)

基于ScienceForge实现的13种标准Trace事件类型：

| Event Type | Payload | Description |
|---|---|---|
| `run.started` | `{ runId, runtimeKind, timestamp }` | Run开始执行 |
| `decision.reached` | `{ decisionId, taskHardness, runtimeKind, approvalMode, capabilityBundle }` | Runtime Decision生成完成 |
| `plan.created` | `{ planId, workflowId, stepCount, steps }` | Runtime Plan创建完成 |
| `plan.step.advanced` | `{ planId, stepId, fromStatus, toStatus }` | Plan步骤状态推进 |
| `plan.step.blocked` | `{ planId, stepId, reason, approvalId }` | Plan步骤因审批阻塞 |
| `plan.step.failed` | `{ planId, stepId, error, recoveryStrategy }` | Plan步骤执行失败 |
| `capability.resolved` | `{ capabilityId, bundleId, source }` | Capability包解析完成 |
| `capability.execution.started` | `{ capabilityId, stepId, params }` | Capability执行开始 |
| `capability.execution.completed` | `{ capabilityId, stepId, result }` | Capability执行完成 |
| `capability.execution.failed` | `{ capabilityId, stepId, error }` | Capability执行失败 |
| `artifact.created` | `{ artifactId, artifactType, lifecycle }` | Artifact创建完成 |
| `approval.requested` | `{ approvalId, decisionObjectRef, requestedAction }` | 审批请求创建 |
| `approval.decided` | `{ approvalId, decision, actorId }` | 审批决策完成 |
| `approval.expired` | `{ approvalId, expiredAt }` | 审批请求过期 |

**Trace Chain Linkage Events**:

- `trace.chain.linked` - 关联decision/plan/capability/artifact到trace
  ```js
  {
    traceId: '<trace-id>',
    linkages: {
      decisionId: '<decision-id>',
      planId: '<plan-id>',
      planStepIds: ['<step-id>'],
      capabilityIds: ['<capability-id>'],
      artifactIds: ['<artifact-id>']
    },
    linkedAt: '<timestamp>'
  }
  ```

## Core Implementation-Critical Contracts

下面这些是别人接手平台时最需要的“不能猜”的正式事件。

### `session.created`

```js
{
  eventType: 'session.created',
  scope: { workspaceId, projectId, sessionId },
  payload: {
    sessionId: '<session-id>',
    profileId: '<session-profile-id>',
    runtimeKind: '<chat-or-agent>',
    policySnapshotRef: '<snapshot-id>'
  }
}
```

### `session.hydrated`

```js
{
  eventType: 'session.hydrated',
  scope: { workspaceId, projectId, sessionId },
  payload: {
    sessionId: '<session-id>',
    restoredFrom: '<persisted-snapshot-id>',
    contextSources: ['<source-id>'],
    capabilityBindingRef: '<binding-id>'
  }
}
```

### `turn.started`

```js
{
  eventType: 'turn.started',
  scope: { workspaceId, projectId, sessionId, turnId, runId },
  payload: {
    turnId: '<turn-id>',
    runId: '<run-id>',
    temporaryPolicy: {},
    temporaryBinding: {},
    requestedArtifacts: ['<artifact-type-id>']
  }
}
```

### `turn.completed`

```js
{
  eventType: 'turn.completed',
  scope: { workspaceId, projectId, sessionId, turnId, runId },
  payload: {
    turnId: '<turn-id>',
    runId: '<run-id>',
    resultRef: '<artifact-or-message-ref>',
    carryback: {},
    status: 'completed'
  }
}
```

### `capability.draft.created`

```js
{
  eventType: 'capability.draft_created',
  scope: { workspaceId, projectId, sessionId },
  payload: {
    draftId: '<draft-id>',
    capabilityType: '<capability-type-id>',
    op: '<create-update-deprecate-replace>',
    sourceIntent: '<user-intent>'
  }
}
```

### `capability.registered`

```js
{
  eventType: 'capability.registered',
  scope: { workspaceId, projectId, sessionId },
  payload: {
    capabilityId: '<capability-id>',
    versionId: '<version-id>',
    supportStatus: '<real-partial-planned>',
    visibleScopes: ['<scope-id>']
  }
}
```

### `approval.requested`

```js
{
  eventType: 'approval.requested',
  scope: { workspaceId, projectId, sessionId, turnId, runId },
  payload: {
    approvalId: '<approval-id>',
    decisionObjectRef: '<object-ref>',
    requestedAction: '<action-id>',
    status: 'requested',
    expiresAt: '<timestamp>'
  }
}
```

### `artifact.published`

```js
{
  eventType: 'artifact.published',
  scope: { workspaceId, projectId, sessionId, turnId, runId, artifactId },
  payload: {
    artifactId: '<artifact-id>',
    artifactType: '<artifact-type-id>',
    lifecycle: 'published',
    supersedes: ['<artifact-id>']
  }
}
```

## Transport Mapping

推荐最小映射如下：

| Concern | Preferred Transport | Minimum Route / Channel |
|---|---|---|
| session create / hydrate / switch | REST or IPC | `POST /api/projects/:projectId/sessions`, `POST /api/sessions/:sessionId/resume` |
| turn submit / read | REST | `POST /api/sessions/:sessionId/turns`, `GET /api/turns/:turnId` |
| long-running progress | SSE / WebSocket / event bus | `/api/runs/:runId/events` 或等价通道 |
| capability draft / register | REST | `/api/projects/:projectId/capabilities/drafts`, `/api/capabilities/:capabilityId/register` |
| approval query / decide | REST | `/api/approvals/:approvalId`, `/api/approvals/:approvalId/decision` |
| artifact inspect / publish | REST | `/api/projects/:projectId/artifacts/:artifactId`, `/api/artifacts/:artifactId/publish` |

## API Surface

下面不是唯一实现方式，但要让别人“直接完善平台”，至少要存在等价能力。

## Vertical And Package APIs

- `GET /api/vertical-packages`
- `POST /api/vertical-packages/import`
- `GET /api/vertical-packages/:packageId`
- `POST /api/vertical-packages/:packageId/export`
- `GET /api/vertical-kernels/:verticalId`

## Session APIs

- `POST /api/projects/:projectId/sessions`
- `GET /api/projects/:projectId/sessions`
- `GET /api/sessions/:sessionId`
- `POST /api/sessions/:sessionId/switch`
- `POST /api/sessions/:sessionId/persist`
- `POST /api/sessions/:sessionId/resume`
- `POST /api/sessions/:sessionId/branch`
- `POST /api/sessions/:sessionId/merge`
- `POST /api/sessions/:sessionId/handoff`
- `DELETE /api/sessions/:sessionId`

## Turn APIs

- `POST /api/sessions/:sessionId/turns`
- `GET /api/sessions/:sessionId/turns`
- `GET /api/turns/:turnId`

`POST /api/sessions/:sessionId/turns` 最小 request：

```js
{
  input: '<user-input>',
  temporaryPolicy: {},
  temporaryBinding: {},
  requestedArtifacts: ['<artifact-type-id>']
}
```

## Capability APIs

- `GET /api/projects/:projectId/capabilities`
- `GET /api/capabilities/:capabilityId`
- `POST /api/projects/:projectId/capability-drafts`
- `POST /api/capability-drafts/:draftId/validate`
- `POST /api/capability-drafts/:draftId/register`
- `POST /api/capabilities/:capabilityId/deprecate`
- `POST /api/capabilities/:capabilityId/replace`
- `GET /api/capabilities/:capabilityId/versions`

## Approval APIs

- `GET /api/approvals`
- `GET /api/approvals/:approvalId`
- `POST /api/approvals/:approvalId/approve`
- `POST /api/approvals/:approvalId/reject`
- `POST /api/approvals/:approvalId/revise`

## Artifact APIs

- `GET /api/projects/:projectId/artifacts`
- `GET /api/artifacts/:artifactId`
- `POST /api/artifacts/:artifactId/commit`
- `POST /api/artifacts/:artifactId/publish`
- `POST /api/artifacts/:artifactId/archive`
- `POST /api/artifacts/:artifactId/supersede`

## Trace And Failure APIs

- `GET /api/runs/:runId/traces`
- `GET /api/traces/:traceId`
- `GET /api/failures/:failureId`
- `POST /api/failures/:failureId/recover`
- `POST /api/failures/:failureId/escalate`

## Streaming Contract

如果前端要做真实过程显示，必须提供事件流接口，至少二选一：

- `GET /api/sessions/:sessionId/events/stream`
- `GET /api/runs/:runId/events/stream`

流里的每一项都必须是 `EventEnvelope`。

## State Machine Expectations

### Session

```text
created -> hydrated -> active -> persisted -> resumed -> destroyed
active -> branched
active -> handed_off
active + active -> merged
```

### Turn

```text
received -> normalized -> dispatched -> completed
received -> normalized -> dispatched -> failed
received -> normalized -> blocked(approval) -> dispatched
```

### Capability Draft

```text
draft -> validated -> registered
draft -> rejected
registered -> deprecated
registered -> superseded
```

### Artifact

```text
created -> validated -> committed -> published
published -> archived
published -> superseded
```

## Idempotency Rules

别人要直接实现平台，必须明确哪些接口要求幂等：

- `persist`
- `resume`
- `validate`
- `register`
- `publish`
- `recover`

建议所有 mutation request 支持：

- `requestId`
- `idempotencyKey`

## Error Contract

所有失败响应统一带：

```js
{
  error: {
    code: '<error-code>',
    message: '<message>',
    failureId: '<failure-id>',
    retryable: true
  }
}
```

## Minimal Acceptance Requirements

一个平台只有同时满足下面条件，才能说“事件与 API 契约已接通”：

1. session create / switch / resume 有真实事件
2. turn dispatch / complete / fail 有真实事件
3. capability draft -> validate -> register 有真实 API
4. approval / artifact / trace 都可通过稳定 id 查询
5. streaming 返回的不是 UI 文案，而是结构化事件
