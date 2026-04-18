# Vertical PROMA Shared Shell Reference Skeleton

## Goal

这份文档给出一套完全通用的 `Shared Shell` 最小参考骨架。

它不是某个项目的目录，而是所有 Vertical PROMA 基座都可映射的一套标准模块布局。

## Skeleton Modules

最小骨架建议包含：

```text
shared-shell/
  provider/
    provider-registry
    channel-router
  runtime/
    chat-service
    agent-orchestrator
    run-queue
    scheduler
  session/
    session-store
    session-service
    session-context-assembler
    turn-engine
  capability/
    capability-registry
    capability-compiler
    resolver
    dispatcher
    executor
  approval/
    permission-policy-engine
    approval-service
  artifact/
    artifact-service
    trace-service
    failure-recovery-service
  package/
    package-service
    compatibility-checker
    upstream-sync-service
  api/
    rest-adapter
    ipc-adapter
    stream-adapter
```

## Minimal Ownership

### `provider/`

- provider definitions
- channel contracts
- routing metadata

### `runtime/`

- chat execution
- agent orchestration
- queue / scheduling

### `session/`

- `SessionManifest`
- `TurnEnvelope`
- context assembly
- lifecycle operations

### `capability/`

- registry
- provenance
- versioning
- execution pipeline

### `approval/`

- permission decision
- approval state
- approval decision handling

### `artifact/`

- artifact lifecycle
- trace chain
- failure / recovery

### `package/`

- package import/export
- compatibility checks
- upstream sync

### `api/`

- REST / IPC / SSE / WebSocket adapters

## Required Cross-Cutting Contracts

所有模块都应共享：

- `ScopeEnvelope`
- `EventEnvelope`
- `TraceEnvelope`
- `FailureEnvelope`
- `ConflictEnvelope`

## Acceptance

只要一个平台能把自己的实现稳定映射到这套骨架，就说明它已经进入可复用 shared shell 形态。
