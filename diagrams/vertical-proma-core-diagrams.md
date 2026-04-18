# Vertical PROMA Core Diagrams

## Goal

这份文档先定义“应该画哪些核心图”，作为后续 drawio / svg 图形版的文字索引。

## Required Diagrams

1. `canonical object graph`
   - `VerticalKernelManifest`
   - `SessionManifest`
   - `TurnEnvelope`
   - `CapabilityRegistryEntry`
   - `ArtifactState`
   - `TraceEnvelope`
   - `PendingApprovalState`
   - `VerticalPackageManifest`

2. `shared shell component map`
   - provider/channel
   - chat runtime
   - agent runtime
   - session subsystem
   - capability execution subsystem
   - approval subsystem
   - artifact/trace subsystem
   - package/sync subsystem

3. `agent orchestration flow`
   - queue
   - scheduler
   - approval intercept
   - pause/resume
   - handoff

4. `session lifecycle flow`
   - create
   - hydrate
   - switch
   - persist
   - resume
   - branch
   - merge
   - handoff

5. `artifact lifecycle flow`
   - created
   - validated
   - committed
   - published
   - superseded
   - archived

6. `upstream sync flow`
   - watch
   - diff
   - classify
   - compatibility gate
   - apply
   - verify

## Rule

这些图不是可选插图，而是后续把整套方法包变成真正参考资料的必要部分。
