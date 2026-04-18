# Vertical PROMA Component Contract Schemas

## Goal

这份文档把 shared shell 组件从“职责描述”推进到“contract schema 层”。

重点不是具体语言实现，而是每类组件最少应暴露哪些输入输出。

## Provider Registry Contract

输入：

- provider definition
- auth metadata
- model metadata

输出：

- normalized provider descriptor
- channel compatibility metadata

## Channel Router Contract

输入：

- provider id
- request payload
- protocol metadata

输出：

- normalized response
- transport metadata
- error envelope

## Session Store Contract

输入：

- session create request
- session update patch
- resume request

输出：

- `SessionManifest`
- persistence snapshot ref

## Turn Engine Contract

输入：

- `TurnEnvelope`
- active `SessionManifest`
- active capability binding

输出：

- normalized turn execution request
- carryback patch

## Capability Registry Contract

输入：

- capability type
- capability entry
- capability version

输出：

- normalized `CapabilityRegistryEntry`
- version resolution result

## Resolver / Dispatcher / Executor Contract

### Resolver

输入：

- references
- active binding

输出：

- resolved capability targets

### Dispatcher

输入：

- resolved target
- execution context

输出：

- executor call spec

### Executor

输入：

- executor call spec

输出：

- raw result
- execution metadata
- error envelope

## Approval Service Contract

输入：

- approval request
- decision submission

输出：

- `PendingApprovalState`
- `ApprovalDecision`
- resume directive

## Artifact Service Contract

输入：

- artifact candidate
- lifecycle transition request

输出：

- artifact record
- `ArtifactState`

## Trace Service Contract

输入：

- trace open/close request
- linked refs

输出：

- `TraceEnvelope`
- retention class

## Package Service Contract

输入：

- package import/export request
- compatibility report request

输出：

- `VerticalPackageManifest`
- `CompatibilityReport`

## Acceptance

每个 shared shell 组件都至少应能映射到这里的一种 contract schema，否则它只是代码块，不是可升级组件。
