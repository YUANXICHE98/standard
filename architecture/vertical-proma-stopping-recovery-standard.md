# Vertical PROMA Stopping And Recovery Standard

## Goal

这份文档把 `vertical agent kernel` 里的 stopping / recovery 逻辑单独抽出来。

它回答：

- agent 在不同业务里何时应停止、重试、返工、转人工
- stopping / recovery 和通用 retry / resume 机制的边界是什么

## Core Rule

shared shell 提供：

- retry mechanism
- resume mechanism
- blocked run handling
- failure taxonomy

vertical kernel 定义：

- 哪些失败可以 retry
- 哪些失败必须 stop
- 哪些失败应回到前一阶段
- 哪些失败必须 human takeover

## Recovery Rule Object

```js
const RecoveryRule = {
  ruleId: '<rule-id>',
  taskFamilies: ['<task-family-id>'],
  trigger: '<failure-or-signal>',
  action: '<retry|rollback-stage|handoff|stop>',
  retryBudgetRef: '<budget-ref|null>',
  targetStage: '<stage-id|null>',
  rationale: '<business reason>'
}
```

## Required Decision Areas

至少要明确：

### 1. Stop Conditions

- 哪些情况必须终止
- 哪些情况继续尝试反而更危险

### 2. Retry Conditions

- 哪些失败是暂时性的
- 哪些失败允许自动重试
- 重试几次后必须升级

### 3. Rollback / Re-entry Conditions

- 哪些失败应回到前一阶段
- 哪些失败只能重做当前阶段

### 4. Human Takeover Conditions

- 哪些失败或低置信结果必须转人工
- 转人工时需要带哪些上下文

## Stop Versus Retry

必须明确区分：

- transient failure -> retry
- structural failure -> rollback stage
- unsafe failure -> stop
- unresolved ambiguity -> handoff

## Partial Completion Rule

vertical kernel 还必须定义：

- 什么叫 acceptable partial completion
- 哪些 artifact 可以带部分完成状态保存
- 哪些任务不允许半完成结果进入后续流程

## Recovery And Workflow

recovery rule 必须和 workflow graph 对应：

- retry 是重做当前 stage
- rollback stage 是回到明确上一阶段
- handoff 要知道转交给哪个角色或人工节点

## Anti-Patterns

### 1. 所有失败都统一 retry

这会让系统在高风险业务里持续做错事。

### 2. 所有失败都直接 stop

这会让 agent 丧失有价值的恢复能力。

### 3. 只写“人工介入”，不写触发条件

这样 handoff 无法验收。

## Acceptance

一个 vertical stopping / recovery 设计至少要满足：

1. stop / retry / rollback / handoff 四类动作明确
2. 每类动作都和具体触发信号对应
3. recovery rule 能映射到 workflow graph
4. recovery 判断变化不需要改 shared shell 机制
