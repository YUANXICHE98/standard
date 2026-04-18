# Vertical PROMA Agent Kernel Composition Standard

## Goal

这份文档专门解决一个常见误区：

- 不同业务都要跑 `agent`
- 但不同业务的 agent 内部逻辑显然不一样
- 那么到底哪些 agent 逻辑属于 `shared shell`
- 哪些 agent 逻辑必须由 `vertical kernel` 定义

这份文档不是重写 orchestrator，也不是重写 hardness 标准。

它的作用是把已有文档串起来，给出一条明确规则：

- 通用 agent 壳层只负责 runtime correctness
- 垂直 agent kernel 负责 business correctness

## Core Rule

不要把“行业不同”误解成“必须重写整个 agent runtime”。

正确拆法只有两层：

### 1. Shared Agent Shell

跨业务稳定成立，负责：

- run lifecycle
- queue / scheduler
- pause / resume / stop
- approval interception
- retry / recovery
- trace chain
- event emission
- capability dispatch path

### 2. Vertical Agent Kernel

随业务变化，负责：

- task families
- workflow graph
- artifact targets
- policy thresholds
- stopping criteria
- evaluation rubric
- default capability bundles
- human takeover rules

结论：

- shared shell 决定“系统怎么稳定跑”
- vertical kernel 决定“这个业务里怎样才算跑对”

## What This Document Does Not Redefine

下面这些已经在别处定义，这里不重复：

- orchestrator 机制
  见 `architecture/vertical-proma-agent-orchestration-standard.md`
- hardness 维度与 runtime 选型
  见 `standards/vertical-proma-hardness-runtime-standard.md`
- vertical kernel 字段模板
  见 `templates/vertical-proma-kernel-manifest-template.md`

这份文档只定义：

- agent logic 的垂直可变部分
- 这些可变部分和 shared shell 的边界
- 不同业务在不改基座的前提下怎样替换内部 agent 行为

## Shared Shell Responsibilities

无论什么业务，下列内容都不应被放进 vertical kernel：

### Run Lifecycle

- run create
- run start
- run progress
- run blocked
- run completed
- run failed
- run compensated

### Execution Control

- queue
- scheduler
- concurrency guard
- stop / retry / resume
- pause / handoff

### Safety And Governance Hooks

- approval interception
- policy snapshot attachment
- trace persistence
- failure taxonomy

### Dispatch Infrastructure

- capability resolver
- dispatcher
- executor call path
- result normalization

这些东西如果跟业务一起改，平台就失去可复用性。

## Vertical Agent Kernel Responsibilities

不同业务真正变化的 agent 内部逻辑，至少有下面 6 类。

### 1. Task Family Logic

业务要先定义：

- 这个业务里有哪些主要任务族
- 每类任务的 goal / trigger / success / failure 是什么

例如：

- research planning
- evidence synthesis
- compliance review
- incident diagnosis
- release governance

这里的变化属于 vertical kernel，不属于 runtime。

### 2. Workflow Graph Logic

不同业务的阶段图天然不同。

agent kernel 必须定义：

- stages
- stage order
- branching rules
- re-entry rules
- completion gate

同样是 agent：

- 有的业务是 `retrieve -> analyze -> recommend`
- 有的业务是 `intake -> draft -> approve -> publish`
- 有的业务是 `detect -> diagnose -> act -> verify -> rollback`

这部分是业务工作流，不是通用 orchestrator。

### 3. Artifact Target Logic

agent 不只是“生成回复”，它通常要面向正式 artifact。

vertical kernel 必须定义：

- 每类 task family 的 target artifact 是什么
- artifact 需要哪些字段
- artifact 进入哪个 lifecycle
- artifact 怎样 publish / supersede / retain

不同业务对 agent 行为的约束，很多时候是由 artifact target 反向决定的。

### 4. Policy Threshold Logic

shared shell 负责 approval 机制，但 vertical kernel 负责决定：

- 何时必须进入审批
- 何时允许 auto continue
- 何时必须 human review
- 哪些 side effect 不可自动执行

也就是说：

- approval mechanism 是 shared shell
- approval threshold 是 vertical kernel

### 5. Stopping And Recovery Logic

agent 何时停止，不是单纯 runtime 问题。

vertical kernel 必须定义：

- stop conditions
- retry conditions
- fallback strategy
- human takeover conditions
- acceptable partial completion

这部分决定 agent 是继续探索、请求补料、转人工，还是终止。

### 6. Evaluation Logic

agent 是否“完成得对”，必须按业务判断。

vertical kernel 必须定义：

- answer quality rubric
- artifact quality rubric
- fail signals
- unsafe output definition
- publish readiness signals

这部分不能放进 shared shell，否则平台会被某个业务绑死。

## Vertical Agent Kernel Composition Slots

为了避免不同业务每次都从零拼装，建议把 vertical agent kernel 固定拆成 7 个 composition slots：

1. `task-family-set`
2. `workflow-graph`
3. `artifact-target-set`
4. `capability-bundle-set`
5. `policy-threshold-set`
6. `stopping-recovery-rules`
7. `evaluation-rubric-set`

任何新业务的 agent 逻辑，只允许主要在这 7 个槽位内变化。

## Capability Bundle Composition

不同业务的 agent 不只是 capability 名字不同，而是默认组合逻辑不同。

vertical kernel 应至少定义：

- default capability bundles by task family
- required capabilities
- optional capabilities
- forbidden capabilities
- escalation when capability unavailable

例如：

- 某业务默认 `retrieve + structure + review`
- 某业务默认 `diagnose + approval + execution`
- 某业务禁止在未审批前使用外部写入能力

shared shell 只负责“怎么调能力”，vertical kernel 负责“该默认调哪些能力、什么时候不能调”。

## Workflow Graph Versus Orchestrator

这里必须严格区分两个概念：

### Orchestrator

负责：

- 调度
- 阻塞
- 恢复
- 队列
- 多 agent 协作

### Workflow Graph

负责：

- 业务阶段语义
- 阶段之间依赖
- 每阶段产物要求
- 阶段退出条件

不要把 workflow graph 写进 orchestrator 本体。

否则每接一个新业务，就会改坏通用 runtime。

## Policy Layer Split

policy 也必须拆两层：

### Shared Policy Mechanism

由 shared shell 提供：

- permission mode
- approval object
- blocked run handling
- audit trace

### Vertical Policy Content

由 vertical kernel 提供：

- 哪类动作要审批
- 哪类 artifact 不能自动 publish
- 哪类结果必须人工复核
- 哪类风险必须停止而不是重试

## Multi-Agent Variation Rule

不同业务可以对多 agent 协作模式做垂直化，但不能改写通用多 agent runtime 机制。

允许垂直变化的部分：

- agent roles
- role responsibilities
- handoff checkpoints
- merge criteria
- reviewer / executor / planner 的业务语义

不应垂直改写的部分：

- team run lifecycle
- ownership state
- shared trace chain
- stop / resume semantics

## Internal Logic Decision Matrix

| Concern | Shared Shell | Vertical Kernel | Rule |
|---|---|---|---|
| queue / scheduler | yes | no | 通用调度能力 |
| stop / retry / resume | yes | partial | 机制通用，触发阈值可垂直化 |
| approval object | yes | no | 审批机制通用 |
| approval threshold | no | yes | 哪些动作触发审批由业务决定 |
| workflow graph | no | yes | 业务阶段图必须可替换 |
| artifact target | no | yes | 业务产物决定 agent 目标 |
| capability dispatch path | yes | no | 调度路径通用 |
| capability bundle policy | no | yes | 默认能力组合可垂直化 |
| evaluation rubric | no | yes | 完成标准必须业务化 |
| trace chain | yes | no | 追踪结构通用 |
| human takeover rule | partial | yes | 机制通用，判定条件垂直化 |

## Required Deliverables For Vertical Agent Logic

如果一个业务声称已经定义了自己的 agent kernel，至少要交付下面这些对象：

1. task family set
2. workflow graph definition
3. artifact target set
4. capability bundle rules
5. policy threshold rules
6. stopping / recovery rules
7. evaluation rubric

如果缺其中任一项，就说明还停留在“想靠 prompt 顶过去”的阶段。

## Anti-Patterns

### 1. 把业务差异塞进 system prompt

这会导致：

- runtime 机制不透明
- artifact 目标不稳定
- approval 触发点不可验收

### 2. 把 workflow graph 硬写进 orchestrator

这会导致：

- 每换一个 vertical 就要改 runtime
- shared shell 失去升级稳定性

### 3. 只改 capability 名称，不改 bundle policy

这会导致：

- agent 内部行为看似换了业务，其实默认策略没变

### 4. 只定义阶段名，不定义 stopping criteria

这会导致：

- agent 不知道何时结束
- fallback / handoff / retry 全部混乱

### 5. 只定义 artifact schema，不定义 artifact target logic

这会导致：

- agent 生成内容和正式产物脱节

## Acceptance

一个平台只有满足下面条件，才算真正把内部 agent logic 做成可垂直化结构：

1. 通用 agent shell 和 vertical agent kernel 的边界明确
2. workflow graph 不写死在 orchestrator 里
3. approval / retry / handoff 机制与阈值分层明确
4. capability bundle、artifact target、evaluation rubric 由 vertical kernel 明确定义
5. 不同业务的 agent 差异可以主要通过 kernel composition slots 实现，而不是重写 runtime
