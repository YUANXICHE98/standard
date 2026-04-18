# Vertical PROMA Agent Orchestration Standard

## Goal

这份文档定义真正通用的 `agent orchestration` 子系统标准。

它回答：

- agent runtime 到底要负责什么
- scheduler、queue、stop、retry、resume、approval、handoff 怎样统一
- 多 agent / 多阶段 run 如何编排

## Core Rule

`agent runtime` 不是“会自动多跑几步”。

真正的 agent orchestration 至少包含：

- run state machine
- queue
- scheduler
- permission / approval interception
- pause / resume / stop
- failure / recovery
- handoff / ownership transfer
- event bus

## Orchestrator Responsibilities

`agent-orchestrator` 最少负责：

1. 创建 run
2. 推进 run phase
3. 维护 blocked / running / completed / failed
4. 管理 queue 和 concurrency
5. 处理审批阻塞
6. 管理 stop / retry / resume
7. 协调多 agent / handoff

## Core Subcomponents

### `run-scheduler`

- 选择下一个可执行 run
- 控制优先级、公平性、并发限制

### `run-queue`

- 挂起 queued runs
- 提供 dequeue / requeue 机制

### `approval-interceptor`

- 在 side-effect 前拦截
- 生成 `PendingApprovalState`

### `resume-controller`

- 在 approve 或恢复后继续执行
- 校验 resume token / blocked phase

### `handoff-manager`

- 控制 ownership transfer
- 保证 handoff 后原 run/session 状态一致

## Run Modes

`agent runtime` 内部可有不同执行策略：

- `manual`
- `auto`
- `plan`
- `approval-gated`

但这些是 orchestration policy，不是独立 runtime kind。

## Stop / Retry / Resume

### Stop

- 用户或系统可中止 run
- stop 后进入 terminal state 或 paused state

### Retry

- retry 必须基于明确 checkpoint
- 不得默认从头覆盖所有历史副作用

### Resume

- resume 必须绑定原 run
- 恢复前必须重新校验：
  - approval state
  - policy snapshot
  - active bindings

## Multi-Agent Orchestration

如果支持多 agent，至少要定义：

- agent roles
- ownership boundary
- shared trace chain
- handoff semantics
- merge semantics

## Event Requirements

orchestrator 必须至少发出：

- `run.created`
- `run.started`
- `run.progressed`
- `run.blocked`
- `run.completed`
- `run.failed`
- `run.compensated`

## Persistence Requirements

至少要持久化：

- run state
- current phase
- queue position
- blocked reason
- approval refs
- trace refs
- artifact refs

## Truth Rule

如果一个平台没有：

- queue
- stop/resume
- approval intercept
- recovery checkpoints

那它不能声称自己实现了完整 `agent orchestration`，最多只能算 `chat + workflow-like execution`。

## Acceptance

一个平台只有满足下面条件，才算具备通用 agent orchestration：

1. 有 orchestrator 角色分层
2. 有 run queue 与 scheduler
3. 有 stop / retry / resume
4. 有 approval intercept
5. 有 event bus 与持久化状态
