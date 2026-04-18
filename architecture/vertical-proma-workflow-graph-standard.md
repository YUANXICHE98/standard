# Vertical PROMA Workflow Graph Standard

## Goal

这份文档把 `vertical agent kernel` 里的 `workflow graph` 单独抽出来。

它回答：

- 不同业务的 agent 阶段图应怎样定义
- workflow graph 和 orchestrator 的边界是什么
- 怎样让业务流程可替换，而不改坏通用 runtime

## Core Rule

workflow graph 是业务流程图，不是调度器。

它负责：

- stage semantics
- stage dependencies
- stage outputs
- branching / re-entry rules
- completion gates

它不负责：

- queue
- scheduler
- pause / resume 机制
- approval object 机制
- trace persistence 机制

这些属于 shared shell。

## Workflow Graph Object

每个 vertical kernel 至少应为主要 task family 定义：

```js
const WorkflowGraph = {
  workflowId: '<workflow-id>',
  taskFamily: '<task-family-id>',
  stages: ['<stage-id>'],
  edges: [
    {
      from: '<stage-id>',
      to: '<stage-id>',
      condition: '<condition-id>'
    }
  ],
  entryStage: '<stage-id>',
  completionGate: '<gate-id>',
  fallbackGate: '<gate-id|null>',
  humanReviewStages: ['<stage-id>'],
  artifactCheckpoints: ['<stage-id>']
}
```

## Stage Contract

每个 stage 至少应定义：

```js
const WorkflowStage = {
  stageId: '<stage-id>',
  title: '<stage-title>',
  objective: '<what this stage must achieve>',
  requiredInputs: ['<input-type>'],
  expectedOutputs: ['<artifact-or-state-output>'],
  requiredCapabilities: ['<capability-id-or-type>'],
  approvalCheckpoint: false,
  retryPolicyRef: '<policy-ref>',
  exitCriteria: ['<criterion>'],
  failureModeRef: '<failure-mode-ref>'
}
```

## Workflow Graph Responsibilities

### 1. Stage Semantics

业务必须明确：

- 每个阶段在业务上代表什么
- 为什么需要这个阶段
- 完成这一阶段后应产出什么

### 2. Stage Dependencies

业务必须明确：

- 哪些阶段必须先完成
- 哪些阶段可跳过
- 哪些阶段允许返工或重入

### 3. Artifact Checkpoints

workflow graph 必须明确：

- 哪个阶段会产生正式 artifact candidate
- 哪个阶段只是中间结果
- 哪个阶段允许 publish / supersede

### 4. Human Review Checkpoints

workflow graph 必须明确：

- 哪些阶段必经人工检查
- 哪些阶段只是自动通过
- review 不通过时回到哪个阶段

## Allowed Workflow Shapes

允许的业务流程形态至少包括：

- linear
- branching
- review-loop
- fallback-loop
- handoff-branch

不要求所有业务都复杂，但必须显式说明自己属于哪种形态。

## Completion Gate

workflow 不应以“模型说自己做完了”作为完成判据。

completion gate 至少应检查：

- required stages completed
- required artifacts present
- required validations passed
- required approvals resolved

## Fallback Gate

每个复杂 workflow 都应定义 fallback gate。

至少回答：

- 哪些失败可以 retry
- 哪些失败要回到前一阶段
- 哪些失败必须进入 human takeover
- 哪些失败直接终止

## Workflow Graph Versus Prompt

workflow graph 不能藏在 prompt 里。

正确关系是：

- kernel 先定义 workflow graph
- prompt compilation 再把阶段提示、变量、约束编译进去

错误关系是：

- 直接在 prompt 里写“先做 A，再做 B，再做 C”
- 结果阶段无法回放、无法验收、无法对齐 UI

## Workflow Graph Versus Orchestrator

严格区分：

### Orchestrator Asks

- 这个 run 现在是 blocked 还是 running
- 要不要进入 queue
- approval 后怎么 resume

### Workflow Graph Asks

- 当前处于哪个业务阶段
- 下一阶段应该是什么
- 当前阶段产物是否满足退出条件

如果把后者写进 orchestrator，本地 runtime 就会被某个业务锁死。

## Standard Workflow Archetypes

推荐把业务流程至少归入下列 archetype 之一：

1. `synthesize`
   - retrieve -> structure -> analyze -> summarize
2. `draft-review-publish`
   - intake -> draft -> review -> revise -> publish
3. `diagnose-act-verify`
   - detect -> diagnose -> act -> verify -> rollback
4. `plan-execute-govern`
   - plan -> execute -> checkpoint -> approve -> finalize

这不是替代具体 workflow，而是帮助不同业务站到同一套抽象入口上。

## Anti-Patterns

### 1. 只有阶段名，没有退出条件

这样会导致阶段无法真正收敛。

### 2. 只有 happy path，没有 review-loop / fallback-loop

这样一旦失败，系统就只能粗暴终止。

### 3. 把 publish gate 写成 UI 按钮行为

publish 应由 workflow + artifact + approval 共同决定，不应只靠页面交互。

### 4. 把 workflow graph 和 capability list 混成一张表

能力是手段，workflow 是业务阶段结构，两者不能混用。

## Acceptance

一个 vertical workflow graph 至少要满足：

1. 每个主要 task family 都有显式 workflow graph
2. 每个 stage 都有 objective / outputs / exit criteria
3. 有 completion gate 和 fallback gate
4. artifact checkpoint 与 review checkpoint 可追溯
5. workflow graph 可以替换，而不需要修改 orchestrator
