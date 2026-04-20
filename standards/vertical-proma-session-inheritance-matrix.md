# Vertical PROMA Session Inheritance Matrix

## Goal

这份文档把 session 继承规则做成矩阵，避免 branch / merge / handoff / resume 时各写各的。

## Inheritance Matrix

| Session Field / Object | Create | Resume | Branch | Merge | Handoff |
|---|---|---|---|---|---|
| `profileId` | explicit set | restore | inherit | conflict check | inherit |
| `runtimeKind` | explicit set | restore | inherit | conflict check | inherit |
| `policy snapshot` | explicit set | restore | inherit | conflict check | inherit or replace |
| `persistent context sources` | explicit set | restore | inherit | merge with conflict check | inherit |
| `temporary turn override` | none | none | none | none | none |
| `capability pinned` | explicit set | restore | inherit | conflict check | inherit |
| `capability temporary` | none | none | none | none | none |
| `pending approvals` | none | restore | none by default | no implicit merge | explicit transfer only |
| `published artifact refs` | optional | restore | inherit | merge | inherit |

## Default Rule

- 持久态可继承
- 临时态默认不继承
- 审批态不能隐式继承

## Acceptance

所有 session lifecycle 操作都应能引用这张矩阵解释自己的行为。

## Common Failure Modes

- branch 时临时态被错误继承，导致新 session 携带不应有的 override
- merge 时审批态被隐式合并，导致审批责任链混乱
- resume 后 pending approvals 丢失，任务无法继续
- handoff 后 capability binding 未正确转移，新用户无法执行
- policy snapshot 在 merge 时无冲突检查，导致策略冲突
- persistent context sources 在 merge 时无冲突检查，导致上下文污染
