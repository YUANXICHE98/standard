# Vertical Proma Boundary Standard

## Goal

这份标准回答一个核心问题：

- 当我们把 Proma 式通用 Agent 壳层迁移到一个垂直业务时，哪些东西应该稳定复用，哪些东西必须跟着业务变化，边界到底怎么判。

目标不是“每个行业重写一套 Prompt”，而是把垂直化做成一套可重复执行的工程过程：

1. 先抽出通用运行时壳层
2. 再把业务信息整理成结构化 `vertical kernel`
3. 最后由 `vertical kernel` 编译出 prompt、能力清单、工作流和评估规则

这样每换一个业务，变化的是内核，不是整台机器。

## Source Basis

这套边界标准不是凭感觉定的，而是从 Proma 当前源码分层里抽出来的。最关键的参考点是：

- `packages/core/src/providers/index.ts`
- `packages/core/src/providers/types.ts`
- `packages/shared/src/types/channel.ts`
- `packages/shared/src/types/chat.ts`
- `packages/shared/src/types/agent-provider.ts`
- `apps/electron/src/main/lib/chat-service.ts`
- `apps/electron/src/main/lib/agent-service.ts`
- `apps/electron/src/main/lib/agent-orchestrator.ts`

从这些源码可以确认 Proma 真正稳定的不是具体页面，而是下面这些契约层：

- 渠道与 provider 契约
- chat runtime 契约
- agent runtime 契约
- shared event / shared types 契约
- session / workspace / permission / tool loop 契约

因此，做垂直 Proma 时，首先要判断一个变化属于“契约层变化”还是“业务内核变化”。

## Core Boundary

任何垂直 Proma 都必须把系统拆成 5 层。

### 1. Shared Shell

这一层是跨业务稳定复用的壳层。

包含：

- `provider/channel` 定义
- `chat runtime`
- `agent runtime`
- `shared event schema`
- `session/workspace` 生命周期
- `permission / stop / retry / queue / tool loop`
- `capability provenance contract`

判定标准：

- 如果一个东西换了行业后仍然应该成立，它就属于 shared shell。
- 如果一个东西是为了让“系统可靠运行”，而不是为了表达某个行业语义，它也属于 shared shell。

### 2. Vertical Kernel

这一层是垂直业务真正需要变化的内核。

包含：

- 任务对象与任务类型
- 业务目标与完成标准
- artifact 类型与结构
- workflow graph
- 领域记忆结构
- 风险边界
- 业务评估指标
- 默认能力组合

判定标准：

- 如果离开当前业务，它就没有意义，它属于 vertical kernel。
- 如果它在描述“做什么才算业务上正确”，它属于 vertical kernel。

### 3. Prompt Layer

Prompt 不是边界源头，而是编译产物。

正确做法：

- 先写 `vertical kernel`
- 再由 kernel 生成：
  - system prompt
  - capability routing rules
  - artifact instructions
  - evaluation hints

错误做法：

- 先手写一大段 prompt，再把所有业务逻辑都塞进去。

结论：

- prompt 只能表达边界，不能充当边界本身。

### 4. Presentation Layer

展示层允许按业务语义做适配，但不应该反向定义运行时。

包含：

- 页面入口
- process 文案
- 卡片布局
- artifact 可视化
- capability picker 展示文案

判定标准：

- UI 可以跟业务语言走
- 但 UI 不能决定 runtime 是否真实存在

### 5. Operational Integrations

这一层是业务连接外部世界的部分。

包含：

- CRM / GitHub / ERP / 研究平台 / 浏览器 / 远程机器
- 审批流
- 消息渠道
- 数据源

判定方法：

- 如果它是所有垂直领域都常见的“能力类型”，放进 shared shell 的能力契约
- 如果它带有明显行业对象和字段，放进 vertical kernel 的 integration spec

## The Real Split

真正需要区分的，不是“是不是业务”，而是下面两个问题：

1. 它是在定义“系统怎么运行”？
2. 还是在定义“这个行业里什么叫正确”？

前者属于 shared shell，后者属于 vertical kernel。

简单说：

- runtime correctness = shared shell
- business correctness = vertical kernel

## Hardness Model

用户提到的难点很关键。很多团队之所以每进一个新领域都要重写 prompt，是因为没有把“业务内容”与“任务 hardness”拆开。

这两个东西必须分开建模。

### Business Semantics

业务语义回答：

- 任务对象是什么
- 产物是什么
- 什么叫完成
- 什么叫风险
- 谁是用户

### Task Hardness

任务难度回答：

- 信息是否不完备
- 允许不允许错
- 是否需要多轮决策
- 是否需要外部工具
- 是否需要长时运行
- 是否涉及真实副作用

同一个业务里，也可能同时存在：

- 低难度 FAQ
- 中难度检索与归纳
- 高难度多工具执行
- 极高难度长链条 agent 任务

所以不能把“金融、科研、法务”直接等于一种 hardness。

## Hardness Dimensions

任何垂直任务都按下面 6 个维度打标。

### 1. Epistemic Openness

- `closed`: 主要依赖已有结构化信息
- `bounded-open`: 需要外部检索，但目标明确
- `open-ended`: 需要探索、综合、迭代判断

### 2. Execution Depth

- `single-turn`
- `tool-loop`
- `workflow`
- `agentic`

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
- `multi-tool`
- `human-in-the-loop`
- `multi-agent`

### 6. Recovery Cost

- `cheap`
- `moderate`
- `expensive`
- `critical`

这 6 个维度不决定业务归属，但决定一个垂直场景需要什么 runtime 能力。

## Boundary Decision Matrix

| Item | Shared Shell | Vertical Kernel | Notes |
|---|---|---|---|
| provider/channel config | yes | no | 业务不应决定 provider 契约 |
| chat streaming | yes | no | 可视化可以变，事件流不应重写 |
| agent queue / stop / retry | yes | no | 这是运行时能力 |
| permission mode | yes | no | 业务只决定策略，不重写机制 |
| task ontology | no | yes | 例如实验、工单、合同、持仓 |
| artifact schema | no | yes | 例如研究计划、风控记录、 PR comment |
| workflow graph | partial | yes | 框架复用，步骤语义本地化 |
| capability provenance | yes | partial | 契约复用，能力标签按业务解释 |
| evaluation rubric | no | yes | 业务上什么算好答案 |
| UI copy | partial | partial | 不可反向定义 runtime |
| domain glossary | no | yes | 行业词汇表属于内核 |
| prompt wording | no | derived | 必须从 kernel 编译 |

## Structured Vertical Kernel

为了避免反复手写 prompt，每个垂直 Proma 都应先产出一个 `vertical kernel manifest`。

建议最小结构如下：

```js
const verticalKernel = {
  id: 'science-research',
  mission: '帮助研究者组织问题、调用能力、生成研究产物并保持项目主线',
  users: ['researcher', 'team-lead'],
  entities: ['project', 'hypothesis', 'experiment', 'artifact', 'decision'],
  taskFamilies: [
    {
      id: 'literature-scan',
      goal: '快速建立文献视野',
      hardness: {
        epistemic: 'bounded-open',
        execution: 'tool-loop',
        sideEffect: 'none'
      },
      outputs: ['literature-brief']
    }
  ],
  artifacts: [
    {
      id: 'literature-brief',
      requiredFields: ['question', 'sources', 'findings', 'gaps', 'next-step']
    }
  ],
  capabilities: {
    required: ['web-search', 'memory', 'artifact-summary'],
    optional: ['browser-automation', 'remote-execution']
  },
  policies: {
    approval: ['destructive-ops', 'publish', 'external-side-effect'],
    grounding: ['quote-with-source', 'high-stakes-must-verify']
  },
  evaluation: {
    goodAnswerMeans: [
      'grounded',
      'task-complete',
      'project-consistent'
    ]
  }
}
```

这个 manifest 才是垂直化的源头。

后续这些东西都应该从它派生：

- system prompt
- project summary schema
- capability picker copy
- run phase labels
- artifact templates
- evaluation checklist

## Prompt Compilation Rule

以后不允许直接“针对某个行业先写一大段 prompt”。

正确顺序是：

1. 先写 `vertical kernel manifest`
2. 再编译出 `shell prompt`
3. 再编译出 `domain prompt appendix`
4. 再把用户当前任务附加进去

Prompt 应该至少拆成三层：

- `shared shell prompt`
  - 运行时规则
  - 工具调用原则
  - 输出与安全原则
- `vertical kernel appendix`
  - 业务对象
  - artifact 规则
  - 风险与验收标准
- `task prompt`
  - 当前任务本身

这样换业务时，只替换 `vertical kernel appendix`，不用重造全部。

## Capability Standard

任何垂直 Proma 的能力项都不能只写“功能名”，必须至少带这些字段：

```js
{
  id: 'literature-search',
  kind: 'skill',
  runtimeKinds: ['chat'],
  supportedEngines: ['codex', 'claude-code'],
  supportStatus: 'real',
  origin: 'vertical-native',
  alignmentDecision: 'local-only',
  rationale: '文献调研属于科研内核能力，不应伪装成通用壳层能力'
}
```

含义如下：

- `origin`
  - `proma-shared`
  - `vertical-native`
  - `third-party`
- `alignmentDecision`
  - `adopt`
  - `adapt`
  - `local-only`
  - `reject`
- `supportStatus`
  - `real`
  - `partial`
  - `planned`

如果一个能力没有这些元信息，就不能声称自己已经完成垂直化。

## Runtime Reuse Rule

一个新垂直领域进来时，先不要问“要写哪些 prompt”，先问下面这些问题。

### 可以直接复用 Shared Shell 的条件

- 任务的通用执行模型没变
- 只是业务对象变了
- artifact 类型可以重新声明
- 权限机制不需要重写
- 流式事件语义仍成立

### 必须引入 Vertical Kernel 的条件

- 任务对象是领域专属
- artifact 结构明显不同
- 业务正确性无法靠通用提示表达
- 风险边界需要行业规则
- 默认能力组合明显不同

### 必须升级 Runtime 的条件

- 任务从单轮问答升级为长链条执行
- 需要中断恢复、排队消息、审批、任务分派
- 需要真实副作用控制
- 需要多 agent 协作

也就是说：

- 业务变化不必然要求 runtime 变化
- hardness 变化才可能要求 runtime 升级

## Output Standard For Any New Vertical

每个新垂直领域，最终都必须交付下面 6 个产物，才算定义完成。

1. `vertical kernel manifest`
2. `task family matrix`
3. `artifact schema set`
4. `capability provenance map`
5. `runtime support matrix`
6. `evaluation checklist`

缺一个都意味着还在靠 prompt 临时拼。

## Anti-Patterns

以下做法都视为错误：

- 用一份超长 prompt 承载全部业务逻辑
- 在 UI 上先加按钮，再补 runtime
- 让 capability 名称代替 capability 契约
- 把“行业不同”误判成“必须重写整个 Agent”
- 把“任务 hardness 提升”误判成“要换一套业务模型”
- 直接在业务层硬编码 provider / model 差异

## Acceptance Criteria

一个垂直 Proma 设计完成，至少满足：

1. 能清楚说出哪些是 shared shell，哪些是 vertical kernel
2. 能用结构化 manifest 描述业务，而不是只给自然语言 prompt
3. 能说明每类任务的 hardness，而不是只说行业名称
4. 能把 capability 和 runtime 真实支持范围对上
5. 能从 manifest 自动推导 prompt、artifact 和评估规则

## Practical Rule Of Thumb

给任何一个变化做分类时，只问这两句：

1. 这是在定义系统怎样运行，还是在定义这个行业怎样才算做对？
2. 如果我换一个行业，这个东西还应该存在吗？

如果答案偏向运行机制和跨行业稳定性，就放到 shared shell。

如果答案偏向行业正确性和业务语义，就放到 vertical kernel。

这就是以后所有垂直 Proma 的第一层判定标准。
