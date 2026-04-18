# Vertical PROMA Session Management Standard

## Goal

这份文档把 `session` 提升成独立子系统标准。

它回答：

- session 如何创建、切换、持久化、恢复、分支、合并、移交
- session policy、context、capability visibility 如何管理

## Core Rule

`session` 不是聊天记录容器。

它是运行时管理对象，至少同时承载：

- runtime selection
- policy snapshot
- context visibility
- capability binding
- lifecycle state

## Session Lifecycle

最少包括：

- create
- hydrate
- switch
- persist
- resume
- branch
- merge
- handoff
- close

## Session Creation

创建 session 时必须确定：

- `profileId`
- `runtimeKind`
- `policy snapshot`
- `visible context sources`
- `visible capability sets`

## Session Hydration

hydrate 时必须恢复：

- manifest
- active policy
- active binding
- pending approvals
- resumable runs

## Session Switching

切换 session 时必须重新装配：

- context
- binding
- policy
- UI active scope

禁止把前一个 session 的临时 turn 状态泄漏进来。

## Session Persistence

至少持久化：

- `SessionManifest`
- latest policy snapshot
- latest capability binding snapshot
- current turn pointer
- active approvals

## Session Resume

resume 前必须校验：

- manifest 仍存在
- blocked run 可恢复
- required capabilities 仍可解析
- policy snapshot 未失效

## Session Branch / Merge / Handoff

### Branch

- 基于现有 session 创建新 session
- 复制可继承状态
- 不复制临时 turn override

### Merge

- 合并前跑 conflict detection
- 不允许静默覆盖 policy / approvals / published artifacts refs

### Handoff

- ownership transfer
- 原 session 默认只读
- 新 session 成为主执行面

## Session Context Layering

session 至少要分清：

- persistent context
- resumable runtime context
- temporary turn context

## Session Capability Visibility

session 级可见能力至少包含：

- inherited
- pinned
- temporary
- denied

## Invalidation Triggers

至少这些事件应触发 session 重新编译或重装配：

- capability binding changed
- policy changed
- session switched
- artifact published affecting visible scope
- memory promoted

## Acceptance

一个平台只有满足下面条件，session management 才算接通：

1. session 有独立 lifecycle
2. session 能持久化并恢复
3. branch / merge / handoff 语义稳定
4. context / policy / binding 能随 session 切换重装配
