# Vertical PROMA Approval UI Protocol

## Goal

这份标准解决的是：

- approval state 已经定义了，但前端到底该怎样展示和收集决策
- `approve / reject / revise / expire` 在 UI 上到底需要哪些字段
- blocked run 怎样恢复，怎样避免重复审批

这份文档属于通用层，不绑定具体前端框架。

## Core Rule

审批 UI 不是一张“确认弹窗”。

它必须同时承担：

1. 呈现 decision object
2. 呈现风险与影响范围
3. 收集结构化决策
4. 回写到 approval / run / trace 链

## Approval Card Minimum Fields

每个审批卡片最少展示：

- `approvalId`
- `requestedAction`
- `decisionObjectRef`
- `scopeEnvelope`
- `requestedBy`
- `requestedAt`
- `expiresAt`
- `riskLevel`
- `summary`
- `expectedEffects`
- `fallbackIfRejected`

## Decision Actions

### `approve`

必填：

- `decision = approve`
- `actorId`
- `rationale`

效果：

- 当前 `PendingApprovalState` -> `approved`
- 关联 run 从 `blocked` 恢复

### `reject`

必填：

- `decision = reject`
- `actorId`
- `rationale`

效果：

- 当前 `PendingApprovalState` -> `rejected`
- run 进入 `failed` 或回到安全状态
- 不得自动继续执行

### `revise`

必填：

- `decision = revise`
- `actorId`
- `rationale`
- `revisionPatch`

效果：

- 当前 `PendingApprovalState` -> `revised`
- 生成新输入或 patch
- 原 run 不得带旧输入直接继续

### `expire`

这是系统动作，不由用户主动点。

效果：

- `PendingApprovalState` -> `expired`
- 原 run 维持阻塞或进入终止

## Revision Patch Contract

`revise` 不能只返回一句“请修改一下”。

最少结构：

```js
const RevisionPatch = {
  patchId: '<patch-id>',
  approvalId: '<approval-id>',
  targetRef: '<decision-object-ref>',
  fields: [
    {
      path: '<json-path-or-field>',
      op: 'replace',
      value: '<new-value>'
    }
  ],
  note: '<human-readable-note>'
}
```

## UI States

审批 UI 至少要支持：

- `list`
  可查看当前 project / session / run 下待处理审批
- `detail`
  查看单个审批对象详情
- `decision-submitting`
  防止重复点击
- `decided`
  展示最终结果
- `expired`
  展示超时失效

## Run Resume Rules

### Approve

- 只能恢复创建该审批对象的 run 或其显式派生 run
- 恢复前必须校验 approval 仍处于 `pending`

### Reject

- 恢复入口关闭
- UI 应展示 rejection rationale 和后续建议动作

### Revise

- UI 必须引导用户进入“修订后重提”
- 不得复用旧 approval 直接恢复

## Idempotency

前端和后端都必须保证：

- 同一个 `approvalId` 只接受一次最终决定
- 重复提交同一决定时返回相同结果，不重复创建 side effects

## Minimum API Expectations

- `GET /api/approvals/:approvalId`
- `GET /api/projects/:projectId/approvals`
- `POST /api/approvals/:approvalId/decision`

`POST /api/approvals/:approvalId/decision` 最小请求：

```js
{
  decision: 'approve',
  actorId: '<actor-id>',
  rationale: '<why>',
  revisionPatch: null
}
```

## Acceptance

一个平台只有满足下面条件，approval UI 才算接通：

1. 能列出待审批对象
2. 能查看决策对象和影响范围
3. `approve / reject / revise` 都能提交结构化结果
4. blocked run 能正确恢复或终止
5. 不会重复提交或重复恢复
