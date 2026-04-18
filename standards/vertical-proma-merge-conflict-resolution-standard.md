# Vertical PROMA Merge Conflict Resolution Standard

## Goal

这份标准解决：

- branch / merge / handoff 已有语义，但冲突怎么判、怎么解还没统一

如果没有这一层，不同实现会各自发明 merge 规则，最后 session、capability、artifact 都会不兼容。

## Conflict Domains

最少要覆盖 4 类冲突：

1. `session conflict`
2. `capability conflict`
3. `artifact conflict`
4. `package import conflict`

## Session Conflict

典型冲突字段：

- `policy snapshot`
- `capability binding`
- `context sources`
- `active approval refs`

默认规则：

- `policy snapshot` 不能自动混合，必须选定单一来源
- `temporaryBinding` 不参与跨 session merge
- `pending approval` 不允许静默合并

## Capability Conflict

典型冲突：

- 同名 capability 不同 version
- 同 capability 不同 `supportStatus`
- 同 capability 不同 `origin/alignment`

默认规则：

- `version` 冲突优先走 compatibility rule
- `origin/alignment` 冲突必须人工裁决
- `real` 与 `partial/planned` 冲突时，不允许默认升级为 `real`

## Artifact Conflict

典型冲突：

- 两个 published artifact 争同一逻辑位置
- supersede 链断裂
- 同一 artifactId 被多边修改

默认规则：

- published artifact 不做原地自动合并
- 必须生成新 artifact，并写清 `supersedes`
- 历史 artifact 不可被覆盖消失

## Package Import Conflict

典型冲突：

- kernel version 不兼容
- capability type 缺失
- runtime support 不匹配
- origin 被目标平台策略拒绝

默认规则：

- import 前先报冲突，不允许边导边猜
- 可自动解决的冲突必须有显式 resolver
- 不可自动解决的冲突必须进入人工裁决列表

## Conflict Envelope

推荐统一结构：

```js
const ConflictEnvelope = {
  conflictId: '<conflict-id>',
  conflictType: '<session-capability-artifact-package>',
  scope: '<scope-id>',
  subjects: ['<object-ref>'],
  severity: '<low-medium-high>',
  autoResolvable: false,
  recommendedResolution: '<strategy-id>',
  detectedAt: '<timestamp>'
}
```

## Resolution Strategies

允许的通用策略：

- `pick-source`
- `pick-target`
- `fork-new-version`
- `supersede-with-new-artifact`
- `manual-review-required`
- `reject-import`

## Forbidden

- 直接按最后写入覆盖 published artifact
- 自动把 `planned` capability 合并成 `real`
- 自动吞掉 approval 冲突
- 不记录冲突对象就直接 merge

## Acceptance

一个平台只有满足下面条件，merge/conflict 才算接通：

1. 能检测 4 类冲突
2. 能生成 `ConflictEnvelope`
3. 能区分自动解决与人工裁决
4. merge 后历史链不丢
