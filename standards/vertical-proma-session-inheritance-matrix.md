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
