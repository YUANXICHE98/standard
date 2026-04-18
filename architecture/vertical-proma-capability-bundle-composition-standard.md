# Vertical PROMA Capability Bundle Composition Standard

## Goal

这份文档把 `vertical agent kernel` 里的 `capability bundle` 逻辑单独抽出来。

它解决的是：

- 不同业务默认该启用哪些能力组合
- capability bundle 和通用 dispatch path 的边界是什么
- 怎样避免“只是改了能力名字，但 agent 行为没真正变”

## Core Rule

shared shell 决定 capability 怎么执行。

vertical kernel 决定：

- 默认启用哪些 capability
- 哪些 capability 在什么 task family 下必须启用
- 哪些 capability 被禁止、降级或需审批
- capability 不可用时如何降级或转人工

## Bundle Object

每个 vertical kernel 至少应定义：

```js
const CapabilityBundle = {
  bundleId: '<bundle-id>',
  taskFamilies: ['<task-family-id>'],
  runtimeKind: '<chat|agent>',
  required: ['<capability-id-or-type>'],
  optional: ['<capability-id-or-type>'],
  forbidden: ['<capability-id-or-type>'],
  approvalGated: ['<capability-id-or-type>'],
  fallbackOrder: ['<capability-id-or-type>'],
  unavailableStrategy: '<explain|degrade|handoff|stop>'
}
```

## Bundle Responsibilities

### 1. Default Composition

每个 task family 必须定义默认 capability bundle，而不是临时靠 prompt 碰运气。

### 2. Required Capabilities

必须明确：

- 没这些能力时任务是否还能做
- 如果不能做，是 stop 还是 handoff

### 3. Optional Capabilities

必须明确：

- 它们只是提升质量
- 还是决定能否进入下一阶段

### 4. Forbidden Capabilities

必须明确：

- 哪些能力在当前业务默认禁用
- 是因为风险、合规，还是无业务意义

### 5. Approval-Gated Capabilities

必须明确：

- 哪些能力只能在审批后进入执行路径
- 哪些能力只允许在特定阶段使用

## Bundle Scope

capability bundle 至少应有 3 层作用域：

1. vertical default
2. task-family default
3. session / turn temporary override

规则：

- vertical default 给出最基本组合
- task-family default 做业务分化
- temporary override 只能临时改变，不得偷偷改写长期默认

## Bundle Versus Capability Registry

必须区分：

### Capability Registry

回答：

- 平台里有哪些能力
- 它们是真是假
- 它们来自哪里

### Capability Bundle

回答：

- 当前业务默认该用哪些能力
- 哪些能力应被组合使用
- 哪些能力在当前任务里不该出现

registry 是库存，bundle 是配方。

## Bundle Versus Dispatcher

dispatcher 负责把已选能力送去执行。

bundle 负责决定：

- 该不该选它
- 先选谁
- 缺谁可不可以降级

不要把 bundle policy 混进 dispatcher。

## Standard Bundle Patterns

推荐至少支持这些 bundle pattern：

1. `retrieve-structure-analyze`
2. `draft-review-revise`
3. `diagnose-approve-execute`
4. `observe-plan-handoff`

这样不同业务即便名称不同，也能落到相近的组合 archetype 上。

## Unavailable Strategy

每个 bundle 必须定义 capability unavailable 时的策略：

- `explain`
  说明缺失，输出受限结果
- `degrade`
  降级使用次优 bundle
- `handoff`
  转人工或转其他角色
- `stop`
  直接终止流程

## Capability Bundle And Workflow

bundle 不应脱离 workflow graph 存在。

至少要支持：

- 某阶段使用的 bundle
- 某阶段禁止的 capability
- 某阶段 approval-gated capability

也就是说：

- workflow graph 决定阶段结构
- capability bundle 决定阶段里默认可用的能力组合

## Anti-Patterns

### 1. 只写 capability 名字，不写 required / optional / forbidden

这样 bundle 没有真正约束力。

### 2. 把所有能力都暴露给所有任务族

这样 vertical kernel 的业务语义就失效了。

### 3. 只在 UI picker 上做筛选，不写 bundle 规则

这样 renderer 和 runtime 会脱节。

### 4. 用 bundle 代替 approval policy

bundle 可以标 `approvalGated`，但审批阈值本身仍应由 policy threshold 明确。

## Acceptance

一个 vertical capability bundle 设计至少要满足：

1. 每个主要 task family 都有默认 bundle
2. required / optional / forbidden / approval-gated 明确
3. unavailable strategy 明确
4. bundle policy 不混进 dispatcher 或 UI picker
5. bundle 能和 workflow graph 对应起来
