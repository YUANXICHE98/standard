# Vertical PROMA Evaluation Rubric Standard

## Goal

这份文档把 `vertical agent kernel` 里的 `evaluation rubric` 单独抽出来。

它回答：

- agent 结果在不同业务里怎样才算“完成得对”
- evaluation rubric 和通用 runtime 完成状态的边界是什么

## Core Rule

shared shell 只能回答：

- run 是否 completed / failed / blocked
- artifact 是否 committed / published

vertical kernel 必须额外回答：

- 这个结果在业务上算不算合格
- 哪些结果必须返工
- 哪些结果必须人工复核
- 哪些结果虽然完成但不得 publish

## Rubric Object

```js
const EvaluationRubric = {
  rubricId: '<rubric-id>',
  taskFamilies: ['<task-family-id>'],
  answerQualitySignals: ['<signal>'],
  artifactQualitySignals: ['<signal>'],
  failSignals: ['<signal>'],
  unsafeSignals: ['<signal>'],
  reviewTriggers: ['<signal>'],
  publishReadinessSignals: ['<signal>']
}
```

## Required Rubric Areas

至少要定义：

### 1. Answer Quality

- 回答是否完整
- 推理是否有根据
- 结论是否满足业务目标

### 2. Artifact Quality

- artifact 是否字段完整
- 是否符合结构约束
- 是否达到可交付或可发布标准

### 3. Fail Signals

- 哪些问题意味着结果应判失败
- 哪些问题意味着只能部分通过

### 4. Unsafe Signals

- 哪些信号意味着结果不可继续流入后续流程

### 5. Review Triggers

- 哪些结果必须进入人工复核

## Rubric Versus Runtime State

必须区分：

### Runtime State

- completed
- failed
- blocked

### Business Evaluation

- pass
- partial-pass
- revise-required
- unsafe

一个 run 可以 runtime completed，但 business evaluation 仍然是 `revise-required`。

## Rubric And Publish Readiness

publish readiness 不应等于“artifact 已生成”。

vertical kernel 应定义：

- 哪些信号满足时可以 publish
- 哪些信号满足时只能保留为 committed
- 哪些信号满足时必须退回 revise

## Rubric And Human Review

review trigger 至少应区分：

- quality review
- safety review
- governance review

## Anti-Patterns

### 1. 只用 runtime completed 当成功判据

这会把业务质量判定完全丢掉。

### 2. 只写一句“人工判断是否合格”

这样 rubric 无法执行，也无法验收。

### 3. 把 publish readiness 和 answer quality 混成一项

回答可以不错，但仍然不适合 publish。

## Acceptance

一个 vertical evaluation rubric 至少要满足：

1. answer quality / artifact quality / fail / unsafe / review / publish 六类信号明确
2. business evaluation 与 runtime state 分层明确
3. rubric 变化不需要改 run state machine
4. rubric 能驱动 revise、review、publish gate 等后续决策
