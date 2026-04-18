# Vertical PROMA Policy Threshold Standard

## Goal

这份文档把 `vertical agent kernel` 里的 `policy threshold` 单独抽出来。

它解决的是：

- 哪些动作在不同业务里必须审批、必须人工复核或必须停止
- policy threshold 和通用 permission / approval 机制的边界是什么
- 怎样避免把业务风险判断硬写进 shared shell

## Core Rule

shared shell 提供：

- permission mode
- approval object
- blocked run handling
- audit trace

vertical kernel 定义：

- 哪类动作触发这些机制
- 触发阈值是什么
- 哪些结果可以自动继续
- 哪些结果必须升级到人工

## Threshold Object

每个 vertical kernel 至少应定义：

```js
const PolicyThreshold = {
  thresholdId: '<threshold-id>',
  taskFamilies: ['<task-family-id>'],
  triggerType: '<approval|human-review|stop|publish-gate>',
  appliesTo: ['<action-or-artifact-type>'],
  conditions: ['<condition-id>'],
  severity: '<low|medium|high|critical>',
  requiredDecision: '<auto-continue|approval|human-review|stop>',
  rationale: '<business reason>'
}
```

## Threshold Categories

至少要覆盖 4 类阈值：

### 1. Side-Effect Threshold

回答：

- 哪些外部写入、发布、修改、推送、发送动作必须审批

### 2. Quality Threshold

回答：

- 哪些结果虽然能生成，但质量不够时必须回退、返工或人工接管

### 3. Safety Threshold

回答：

- 哪些风险一旦命中就必须 stop，而不是 retry

### 4. Publication Threshold

回答：

- 哪些 artifact 可以自动提交
- 哪些 artifact 必须 review 后才能 publish

## Threshold Versus Approval Mechanism

必须区分：

### Approval Mechanism

由 shared shell 提供，回答：

- 如何创建审批对象
- 如何 blocked / resume
- 如何记录 decision

### Approval Threshold

由 vertical kernel 提供，回答：

- 什么时候应该创建审批对象
- 哪类对象需要哪种审批

## Threshold Sources

阈值的来源通常包括：

- side-effect class
- artifact specificity
- business criticality
- compliance requirement
- user role
- environment target

这些来源属于业务语义，不应硬写到 shared shell。

## Threshold Scope

policy threshold 至少应支持：

1. vertical default
2. task-family override
3. artifact-type-specific override
4. environment-specific override

## Standard Threshold Patterns

推荐至少支持：

1. `approval-before-side-effect`
2. `review-before-publish`
3. `stop-on-high-risk-signal`
4. `human-takeover-on-low-confidence`

## Anti-Patterns

### 1. 把审批阈值写死在 executor 里

这样不同业务无法换规则。

### 2. 把 publish gate 写成 UI 控件逻辑

publish gate 应来自 policy + artifact + workflow，不应只来自页面按钮。

### 3. 只有风险等级，没有决策动作

这样系统知道危险，但不知道要 approval、review 还是 stop。

## Acceptance

一个 vertical policy threshold 设计至少要满足：

1. side-effect / quality / safety / publication 四类阈值明确
2. 阈值与 approval 机制分层明确
3. 阈值可按 task family / artifact / environment 覆盖
4. 阈值变化不需要改 shared shell 机制
