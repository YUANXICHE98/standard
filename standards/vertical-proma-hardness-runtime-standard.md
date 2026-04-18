# Vertical PROMA Hardness And Runtime Standard

## Goal

这份标准解决两个经常被混在一起的问题：

- 一个新业务到底是 `chat`、`agent`，还是两者都要？
- 什么情况下应该升级到审批、恢复、长时运行、多阶段编排？

核心要求只有一句话：

- `业务语义决定 kernel`
- `任务 hardness 决定 runtime`

不要把“行业很复杂”直接当成“必须上 agent”，也不要把“看起来像聊天”误判成“只需要 chat runtime”。

## Scope

这份标准属于 `shared shell` 范围，跨业务稳定成立。

它定义的是：

- 任务 hardness 如何分类
- runtime 如何选型
- 何时需要审批、恢复、handoff、artifact 管理
- UI 可以怎样展示，但不能虚报哪些能力已经真实接通

它不定义：

- 某个垂直业务的具体任务对象
- 某个垂直业务的 artifact 字段
- 某个垂直业务的领域评估规则

这些属于 `vertical kernel`。

## Decision Rule

每个 task family 在进入实现前，必须先填两张表：

1. `hardness profile`
2. `runtime decision`

如果没有这两张表，就不允许直接写 prompt、写 capability picker、写按钮文案。

## Hardness Dimensions

所有 task family 都必须在下面 6 个维度打标。

### 1. Epistemic Openness

- `closed`
  主要依赖结构化上下文和已有知识，不需要显著外部探索。
- `bounded-open`
  需要检索、比对、补证，但目标明确，搜索空间可控。
- `open-ended`
  需要探索、综合、反复校正，可能多轮改变路径。

### 2. Execution Depth

- `single-turn`
- `tool-loop`
- `workflow`
- `agentic`

解释：

- `single-turn` 只需要一次请求响应。
- `tool-loop` 允许短链条工具调用，但仍在一个受控回合内结束。
- `workflow` 需要多阶段显式编排。
- `agentic` 需要长链条执行、暂停恢复、失败补偿或多角色协同。

### 3. Side-Effect Risk

- `none`
- `reversible`
- `approval-required`
- `high-stakes`

### 4. Artifact Specificity

- `freeform-text`
- `typed-summary`
- `domain-record`
- `production-change`

### 5. Coordination Complexity

- `solo`
- `multi-source`
- `multi-role`
- `handoff-critical`

### 6. Recovery Cost

- `low`
- `medium`
- `high`
- `critical`

## Runtime Kinds

Vertical PROMA 的 runtime 只分两类：

- `chat runtime`
- `agent runtime`

另外三个常见概念不能与 runtime 并列：

- `auto`
  是 `agent runtime` 的权限/继续执行策略，不是第三种 runtime。
- `plan`
  是 `agent runtime` 的规划阶段，不是独立产品类型。
- `think`
  是推理配置，不是 runtime。

## Runtime Selection Matrix

### Default To Chat

同时满足下面条件时，默认使用 `chat runtime`：

- epistemic openness 为 `closed` 或 `bounded-open`
- execution depth 不超过 `tool-loop`
- side-effect risk 为 `none` 或 `reversible`
- artifact specificity 不高于 `typed-summary`
- coordination complexity 不高于 `multi-source`
- recovery cost 不高于 `medium`

典型例子：

- FAQ、问答、解释
- 检索后总结
- 轻量工具调用
- 结构化摘要生成

### Upgrade To Agent

任一条成立，就应认真评估切到 `agent runtime`：

- execution depth 为 `workflow` 或 `agentic`
- side-effect risk 为 `approval-required` 或 `high-stakes`
- coordination complexity 为 `multi-role` 或 `handoff-critical`
- recovery cost 为 `high` 或 `critical`
- 需要 pause/resume/branch/handoff
- 需要长期 trace、阶段恢复、审批对象管理

典型例子：

- 多工具执行链
- 带审批的发布、修改、导出、外部写入
- 长时研究、调研、批处理
- 需要显式产物生命周期的任务

## Runtime Support Levels

任何 task family 和 capability 都必须声明真实支持级别：

- `real`
  真正跑通，前后端、执行器、事件回流和状态写回都存在。
- `partial`
  只有部分环节真实存在，例如能调度但不能恢复，能展示但不能执行闭环。
- `planned`
  只是设计或文档目标，运行时尚未接通。

禁止：

- UI 显示 agent，但实际上只有 prompt routing
- UI 显示 auto/plan，但没有对应 permission 或 exit-plan 链路
- UI 显示 artifact publish，但只有聊天文本输出

## Required Runtime Features By Hardness

| Hardness Signal | Required Shared-Shell Feature |
|---|---|
| `tool-loop` | tool registry, executor binding, continuation loop, result return path |
| `workflow` | run state machine, stage events, retry boundary, artifact checkpoints |
| `agentic` | orchestrator, queue, stop, resume, approval state, failure recovery |
| `approval-required` | approval object, decision API, blocked run resume |
| `high-stakes` | policy snapshot, human review, audit trace, compensating action |
| `domain-record` | typed artifact lifecycle, validation, publish rules |
| `production-change` | immutable artifact revision, supersede rule, rollback path |
| `handoff-critical` | handoff contract, ownership state, resume token, merge rule |

## Hardness Profile Template

每个 task family 至少写成下面结构：

```md
## Task Family: <name>

- purpose:
- trigger:
- input:
- output:
- success condition:
- failure condition:

### Hardness
- epistemic openness:
- execution depth:
- side-effect risk:
- artifact specificity:
- coordination complexity:
- recovery cost:

### Runtime Decision
- runtime kind: chat | agent
- support status: real | partial | planned
- required shell features:
- approval checkpoints:
- artifact checkpoints:
- fallback strategy:
- human handoff rule:
```

## Standard Task Families

为了让不同业务能在同一套基座上复用，推荐至少把任务分到下面 5 类，再按业务继续细分：

1. `answer`
   解释、回答、摘要、比较。
2. `retrieve-and-structure`
   检索、抽取、归档、结构化整理。
3. `analyze-and-recommend`
   多源分析、判断、方案建议。
4. `execute-and-change`
   调工具、写外部系统、产生真实副作用。
5. `orchestrate-and-govern`
   审批、恢复、handoff、批处理、多代理协作。

这 5 类不是业务语义，而是跨垂直可复用的 hardness 入口。

## Approval Escalation Rules

满足下面任一条件时，默认进入审批链而不是直接自动执行：

- side-effect risk 为 `approval-required` 或 `high-stakes`
- artifact specificity 为 `production-change`
- 目标系统为外部生产环境
- 涉及导出、发布、删除、覆盖、推送、发信、写库
- 需要以用户身份代表其执行不可逆操作

审批对象至少要包含：

- decision object ref
- requested action
- affected scope
- rationale
- expiry
- fallback if rejected

## Recovery Rules

hardness 越高，恢复策略越不能靠“重新问一次”。

最小规则：

- `single-turn`
  可直接重试。
- `tool-loop`
  需记录最后一次工具调用和错误摘要。
- `workflow`
  需记录 stage、checkpoint 和可重放边界。
- `agentic`
  需记录 run status、blocked reason、approval state、handoff state、artifact checkpoint。

## Acceptance

一个 task family 只有同时满足下面条件，才算被正确定义：

1. 有 hardness profile
2. 有 runtime decision
3. 有 support status
4. 有 approval 规则
5. 有 fallback / recovery 规则
6. 能映射到真实 event/api contract

## Common Failure Modes

- 把所有复杂业务都统一标成 `agent`
- 只因产品想卖“自动化”就强上 `agent runtime`
- 把 `think`、`plan`、`auto` 混成同一层配置
- 任务已经有真实副作用，却仍沿用纯 chat contract
- runtime 只有文案，没有真实 pause/resume/approval/recovery
