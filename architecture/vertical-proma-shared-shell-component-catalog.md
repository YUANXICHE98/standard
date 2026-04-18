# Vertical PROMA Shared Shell Component Catalog

## Goal

这份文档定义一套真正可升级、可替换、可持续对齐 `PROMA` 生态的 `Shared Shell` 组件目录。

它回答：

- 通用壳层到底由哪些组件组成
- 哪些组件应尽量直接与 `PROMA` 对齐
- 哪些组件可以本地实现但必须保持契约兼容
- 上游更新后，应该按哪个组件粒度判断是否同步

## Core Rule

不要把 Shared Shell 理解成“一堆功能”。

Shared Shell 必须被组织成一组可管理组件，每个组件都应明确：

- `component id`
- `responsibility`
- `contract surface`
- `upstream relation`
- `replaceability`
- `upgrade sensitivity`

## Component Classes

Shared Shell 至少分成下面 8 类组件：

1. `provider-channel`
2. `chat-runtime`
3. `agent-runtime`
4. `tool-capability-execution`
5. `session-lifecycle`
6. `approval-permission`
7. `artifact-trace`
8. `package-sync`

## Canonical Component Catalog

### 1. Provider / Channel Layer

#### `provider-registry`

- responsibility:
  - 注册 provider
  - 暴露 provider contract
  - 管理 provider metadata
- contract surface:
  - provider definitions
  - auth contract
  - model routing metadata
- upstream relation:
  - 应尽量与 `PROMA` provider/channel contract 保持一致
- replaceability:
  - 可替换实现
  - 不可破坏 provider contract

#### `channel-router`

- responsibility:
  - 选择 wire protocol
  - 归一化 request/response
  - 处理 provider fallback
- upgrade sensitivity:
  - 高

### 2. Chat Runtime Layer

#### `chat-service`

- responsibility:
  - 单轮请求响应
  - continuation loop
  - 基本 tool round 管理
- required contracts:
  - turn dispatch
  - message normalization
  - tool return path

#### `chat-streaming-adapter`

- responsibility:
  - 流式输出
  - chunk normalization
  - stream close / abort

### 3. Agent Runtime Layer

#### `agent-orchestrator`

- responsibility:
  - 长链路运行
  - 调度、暂停、恢复、停止
  - 多阶段 run 状态推进
- upgrade sensitivity:
  - 极高

#### `agent-run-queue`

- responsibility:
  - queued runs
  - concurrency guard
  - priority / fairness

#### `agent-handoff-manager`

- responsibility:
  - branch
  - merge
  - handoff
  - ownership transfer

### 4. Tool / Capability Execution Layer

#### `tool-registry`

- responsibility:
  - 注册工具定义
  - 暴露 schema / availability / prompt append

#### `tool-executor`

- responsibility:
  - 工具分发
  - timeout / retry
  - result normalization

#### `capability-registry`

- responsibility:
  - 记录 capability types / entries / versions
  - provenance / support status / compatibility

#### `capability-compiler`

- responsibility:
  - draft -> validated -> registered
  - payload compile
  - migration handling

### 5. Session Lifecycle Layer

#### `session-store`

- responsibility:
  - `SessionManifest`
  - persistence / hydrate / resume
  - current session pointer

#### `session-context-assembler`

- responsibility:
  - context sources
  - memory / artifact visibility
  - prompt input assembly

#### `turn-engine`

- responsibility:
  - `TurnEnvelope`
  - turn-level overrides
  - carryback rules

### 6. Approval / Permission Layer

#### `permission-policy-engine`

- responsibility:
  - execution mode
  - permission checks
  - auto / plan / approval policy evaluation

#### `approval-service`

- responsibility:
  - `PendingApprovalState`
  - `ApprovalDecision`
  - blocked run resume

### 7. Artifact / Trace Layer

#### `artifact-service`

- responsibility:
  - artifact lifecycle
  - publish / archive / supersede

#### `trace-service`

- responsibility:
  - `TraceEnvelope`
  - run / capability / artifact linkage
  - redaction / retention hooks

#### `failure-recovery-service`

- responsibility:
  - `FailureEnvelope`
  - recovery strategies
  - compensation / escalation

### 8. Package / Sync Layer

#### `package-service`

- responsibility:
  - `VerticalPackageManifest`
  - import / export
  - compatibility check

#### `upstream-sync-service`

- responsibility:
  - 跟踪上游 `PROMA`
  - 组件差异分析
  - adopt / adapt / reject 决策

## Component Metadata Template

每个组件都应至少记录：

```js
const SharedShellComponent = {
  componentId: '<component-id>',
  class: '<component-class>',
  responsibility: ['<responsibility>'],
  contracts: ['<contract-id>'],
  upstreamRelation: 'canonical',
  replaceability: 'swappable',
  upgradeSensitivity: 'high',
  syncMode: 'watch-and-diff'
}
```

## Upgrade Strategy By Component

| Component Class | Typical Sync Mode | Upgrade Sensitivity |
|---|---|---|
| provider-channel | direct-alignment | high |
| chat-runtime | contract-alignment | high |
| agent-runtime | direct-alignment | very-high |
| tool-capability-execution | contract-alignment | high |
| session-lifecycle | contract-alignment | very-high |
| approval-permission | contract-alignment | very-high |
| artifact-trace | contract-alignment | medium-high |
| package-sync | local-with-upstream-watch | high |

## Acceptance

一个 Shared Shell 只有满足下面条件，才算进入组件化可升级状态：

1. 所有通用能力都能归入组件目录
2. 每个组件都有责任与契约定义
3. 每个组件都有上游关系与升级敏感度
4. 上游更新时能按组件而不是按整仓库评估
