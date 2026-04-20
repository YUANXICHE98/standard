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
- `session manifest schema`
- `session lifecycle hooks`
- `session context assembly contract`
- `session persistence / resume contract`
- `session-capability binding contract`
- `identity / scope contract`
- `artifact lifecycle contract`
- `approval decision contract`
- `failure / recovery contract`
- `observability / trace contract`
- `compilation / invalidation contract`
- `dependency / conflict contract`
- `portability / packaging contract`
- `permission / stop / retry / queue / tool loop`
- `capability provenance contract`
- `conversation intent parsing`
- `capability mutation lifecycle`
- `registry mutation / validation / publish contract`

判定标准：

- 如果一个东西换了行业后仍然应该成立，它就属于 shared shell。
- 如果一个东西是为了让“系统可靠运行”，而不是为了表达某个行业语义，它也属于 shared shell。

### 2. Vertical Kernel

这一层是垂直业务真正需要变化的内核。

包含：

- 任务对象与任务类型
- 业务目标与完成标准
- artifact 类型与结构
- artifact 生命周期语义
- workflow graph
- 领域记忆结构
- 身份与作用域语义
- 会话默认配置
- 会话内可见能力范围
- 会话内上下文裁剪规则
- 风险边界
- 业务评估指标
- 默认能力组合
- 能力类型 schema
- 领域编译器与校验器
- 能力注册后的业务语义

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
- `multi-source`
- `multi-role`
- `handoff-critical`

> 详细定义见 `standards/vertical-proma-hardness-runtime-standard.md`。

### 6. Recovery Cost

- `low`
- `medium`
- `high`
- `critical`

> 详细定义见 `standards/vertical-proma-hardness-runtime-standard.md`。

这 6 个维度不决定业务归属，但决定一个垂直场景需要什么 runtime 能力。

## Boundary Decision Matrix

| Item | Shared Shell | Vertical Kernel | Notes |
|---|---|---|---|
| provider/channel config | yes | no | 业务不应决定 provider 契约 |
| chat streaming | yes | no | 可视化可以变，事件流不应重写 |
| agent queue / stop / retry | yes | no | 这是运行时能力 |
| permission mode | yes | no | 业务只决定策略，不重写机制 |
| session manifest schema | yes | partial | schema 稳定复用；默认值与字段语义按业务声明 |
| session lifecycle hooks | yes | partial | hook 机制复用；触发时注入什么上下文由业务决定 |
| session-capability binding | yes | partial | 绑定关系契约复用；可见能力集合按业务选择 |
| session context assembly | yes | partial | 装配流程复用；上下文来源与优先级由业务决定 |
| session policy snapshot | yes | partial | session 内推理/权限/预算/通路快照机制复用 |
| session persistence / resume | yes | partial | 持久化与恢复机制复用；恢复粒度按业务定义 |
| turn contract | yes | partial | turn 级覆盖与临时绑定机制复用；具体覆盖项按业务决定 |
| capability version / compatibility | yes | partial | 版本生命周期复用；兼容规则与迁移策略按业务定义 |
| session branch / merge / handoff | yes | partial | 分叉/合并/交接机制复用；合并策略与交接边界按业务定义 |
| identity / scope | yes | partial | 作用域继承与隔离机制复用；scope 语义按业务声明 |
| artifact lifecycle | yes | partial | 生命周期框架复用；阶段名与发布语义按业务定义 |
| approval decision | yes | partial | 审批状态机复用；审批主体和决策规则按业务定义 |
| failure / recovery | yes | partial | 故障分类与恢复机制复用；补偿语义按业务定义 |
| observability / trace | yes | partial | trace 关联框架复用；业务节点标签按内核定义 |
| compilation / invalidation | yes | partial | 编译和失效机制复用；触发源与缓存粒度按业务定义 |
| dependency / conflict | yes | partial | 依赖图与冲突检测框架复用；冲突规则按业务定义 |
| portability / packaging | yes | partial | 导出/迁移壳层复用；打包内容与适配层按业务定义 |
| task ontology | no | yes | 任务对象名称和关系由业务定义 |
| artifact schema | no | yes | 产物字段与结构由业务定义 |
| workflow graph | partial | yes | 框架复用，步骤语义本地化 |
| capability provenance | yes | partial | 契约复用，能力标签按业务解释 |
| natural-language capability ops | yes | partial | 对话意图解析与审批链是 shared shell；能力 schema 与语义校验属于 kernel |
| capability type schema | no | yes | 能力类型名称、字段与依赖关系由业务定义 |
| capability compiler | partial | yes | 编译框架复用，领域 AST、模板、校验规则本地化 |
| capability registry mutation | yes | partial | 注册/回滚/发布生命周期复用，写入内容按业务定义 |
| evaluation rubric | no | yes | 业务上什么算好答案 |
| UI copy | partial | partial | 不可反向定义 runtime |
| domain glossary | no | yes | 行业词汇表属于内核 |
| prompt wording | no | derived | 必须从 kernel 编译 |

## Structured Vertical Kernel

为了避免反复手写 prompt，每个垂直 Proma 都应先产出一个 `vertical kernel manifest`。

建议最小结构如下：

```js
const verticalKernel = {
  id: '<vertical-id>',
  mission: '<mission>',
  users: ['<user-role>'],
  entities: ['<entity-a>', '<entity-b>', '<entity-c>'],
  taskFamilies: [
    {
      id: '<task-family-id>',
      goal: '<task-goal>',
      hardness: {
        epistemic: 'bounded-open',
        execution: 'tool-loop',
        sideEffect: 'none'
      },
      outputs: ['<artifact-type>']
    }
  ],
  artifacts: [
    {
      id: '<artifact-type>',
      requiredFields: ['<field-a>', '<field-b>', '<field-c>']
    }
  ],
  capabilities: {
    required: ['<capability-a>', '<capability-b>'],
    optional: ['<capability-c>']
  },
  policies: {
    approval: ['destructive-ops', 'publish', 'external-side-effect'],
    grounding: ['source-required', 'high-stakes-must-verify']
  },
  evaluation: {
    goodAnswerMeans: [
      '<quality-criterion-a>',
      '<quality-criterion-b>'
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

如果希望垂直系统在“所有 chat / 所有会话”里都保持一致，还必须把 session 也结构化，而不是只写 capability。

建议最小补充如下：

```js
const verticalKernel = {
  // ...
  sessionProfiles: [
    {
      id: '<session-profile-id>',
      appliesTo: ['<task-family-id>'],
      defaultRuntime: '<runtime-kind>',
      defaultPolicy: {
        permission: '<permission-mode>',
        thinking: '<thinking-config>',
        effort: '<effort-level>'
      },
      visibleContextSources: ['<context-source-a>', '<context-source-b>'],
      visibleCapabilitySets: ['<capability-set-a>'],
      resumeStrategy: '<resume-strategy>'
    }
  ]
}
```

也就是说，vertical kernel 不只要定义“有哪些能力”，还要定义：

- 哪些任务默认落在哪种 session profile
- 会话默认看见哪些上下文
- 会话默认能用哪些能力集合
- 会话中断后怎样恢复

如果一个垂直领域想做到“从自然语言对话框里完成一切”，manifest 还必须继续补两层：

```js
const verticalKernel = {
  // ...
  capabilityTypes: [
    {
      id: '<capability-type-a>',
      composeFrom: ['<dependency-type-a>', '<dependency-type-b>'],
      requiredFields: ['<field-a>', '<field-b>', '<field-c>'],
      validators: ['<validator-a>', '<validator-b>']
    },
    {
      id: '<capability-type-b>',
      composeFrom: ['<dependency-type-c>'],
      requiredFields: ['<field-d>', '<field-e>']
    }
  ],
  capabilityOps: {
    allowed: ['create', 'compose', 'update', 'test', 'register', 'deprecate'],
    approvalRequired: ['publish', 'replace-production', 'external-side-effect']
  }
}
```

也就是说，垂直化不只要声明“有哪些能力”，还要声明：

- 这个领域允许把哪些能力当成“可生成对象”
- 它们由哪些字段组成
- 允许哪些自然语言操作
- 什么情况下只能草拟，什么情况下可以正式注册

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

## Conversation-Native Capability Management

如果用户希望：

- “把能力 A 和能力 B 组合成新能力”
- “创建一个新的可训练能力”
- “把一段逻辑整理成以后可复用的能力”

那系统面对的就不再只是“业务任务执行”，而是 `capability mutation request`。

这是一种通用抽象，不属于量化专属，也不属于科研专属。以后所有垂直 Proma 都应把它视为 Shared Shell 和 Vertical Kernel 的交界层。

### 通用定义

`capability mutation request` 指的是：用户通过自然语言，请系统创建、修改、组合、测试、注册、下线某个能力对象。

它和普通任务的区别在于：

- 普通任务目标是得到一次性结果
- capability mutation 目标是生成一个以后还能复用的能力实体

所以“把能力 A 和能力 B 组合成新能力”本质上不是一次问答，而是：

1. 识别用户要创建的能力类型是 `<target-type>`
2. 把上游能力解析成能力依赖
3. 生成结构化能力草案
4. 通过领域校验器检查字段、约束和可执行性
5. 通过注册流程把它挂进能力注册表
6. 让它之后能被再次引用、执行、评估

### Shared Shell 负责什么

下面这些是跨领域稳定的，应归入 Shared Shell：

- 把自然语言识别成 `capability ops`
- 区分 `create / compose / update / test / register / deprecate`
- 维护草案态、已验证态、已发布态
- 提供审批、预览、回滚、冲突提示
- 把能力变更写入统一 registry mutation pipeline
- 把变更结果回写到对话、事件流和 artifact

换句话说：

- “通过对话管理能力”是 shared shell 能力
- “这个能力长什么样、怎样才算合法”是 vertical kernel 能力

### Vertical Kernel 负责什么

下面这些必须跟业务一起变化，属于 Vertical Kernel：

- 有哪些 `capability types`
- 每种类型的字段 schema
- 允许的依赖关系
- 领域专属编译规则
- 领域专属验证规则
- 注册后在业务上如何被调用与评估

所以通用层不应该写死任何行业名词，而应该只定义：

- capability ops 生命周期
- registry mutation 契约
- compiler / validator / publish pipeline

### 通用流水线

任何“通过对话创建能力”的系统都应经过下面这条链：

1. `intent parse`
   - 识别用户是在执行任务，还是在修改能力系统本身
2. `type infer`
   - 推断目标 capability type，例如 `<type-a>` 或 `<type-b>`
3. `dependency resolve`
   - 找出现有能力、数据源、模板、工具依赖
4. `draft compile`
   - 生成结构化 capability draft
5. `domain validate`
   - 走字段校验、约束校验、沙盒测试或领域验证
6. `register or reject`
   - 注册进 registry，或返回缺失项/失败原因
7. `runtime expose`
   - 让新能力能被后续对话、工作流、agent、工具真正调用

少任何一层，都不能说“自然语言能力管理已接通”。

### UI 原则

如果系统采用“对话框完成一切”，那前端能力管理页就不应再是主控制面，而应退化成：

- 状态可视化
- 草案确认
- 差异对比
- 发布审批
- 历史回滚

主入口永远是对话，不是表单。

这条规则以后适用于所有垂直 Proma。

## Session Is A First-Class Contract

到这里还不够。

如果文档只定义 capability，而不定义 session，那么系统会继续出现下面这些通用问题：

- 同一个用户在不同 chat 中行为不一致
- 当前会话能看见哪些能力没有稳定边界
- 会话切换后上下文丢失或错误继承
- 同样的任务在不同会话里跑到不同 runtime / policy
- 能力明明已经注册，但某个会话里并没有暴露出来

所以以后任何 Vertical PROMA 都必须把 `session` 当成一等契约，而不是隐含状态。

### Session Manifest Schema

每个会话都应有一份结构化 manifest，至少回答下面问题：

- 当前会话属于哪个 profile
- 任务落在哪个 runtime kind
- 当前 session 使用什么 permission / thinking / effort / budget
- 当前会话能读取哪些 context source
- 当前会话能调用哪些 capability set
- 当前会话的 artifact / memory / workspace scope 是什么
- 当前会话是否允许 resume / branch / merge / handoff

建议最小结构如下：

```js
const sessionManifest = {
  sessionId: '<session-id>',
  profileId: '<session-profile-id>',
  runtimeKind: '<runtime-kind>',
  policy: {
    permission: '<permission-mode>',
    thinking: '<thinking-config>',
    effort: '<effort-level>',
    budget: '<budget-policy>'
  },
  context: {
    sources: ['<context-source>'],
    memoryScopes: ['<memory-scope>'],
    artifactScopes: ['<artifact-scope>'],
    workspaceScopes: ['<workspace-scope>']
  },
  capabilities: {
    visibleSets: ['<capability-set>'],
    pinned: ['<capability-id>'],
    denied: ['<capability-id>']
  },
  lifecycle: {
    resumable: true,
    branchable: true,
    mergeable: false
  }
}
```

### Session Lifecycle Hook

任何通用壳层至少要有这些 hook：

- `onSessionCreate`
- `onSessionHydrate`
- `onSessionSwitch`
- `onSessionBeforeDispatch`
- `onSessionAfterDispatch`
- `onSessionPersist`
- `onSessionResume`
- `onSessionDestroy`

它们是通用机制，不能写进某个行业 prompt 里。

Vertical Kernel 只负责声明：

- 每个 hook 要装配哪些业务上下文
- 哪些 hook 需要刷新 capability binding
- 哪些 hook 需要写入业务记忆或 artifact

### Session-Capability Binding

Capability 不是全局无条件暴露的。

任何会话都必须明确下面 4 层关系：

1. 哪些 capability 在系统里存在
2. 哪些 capability 对当前 vertical 可见
3. 哪些 capability 对当前 session profile 可见
4. 哪些 capability 在当前 turn 被显式 pin / mention / temporary enable

如果这 4 层不分开，就会出现：

- capability registry 里有能力，但当前会话调不到
- 当前会话引用了能力，但切到另一个会话又消失
- 不同 chat 的能力暴露范围不一致

### Session Context Assembly

Capability 正确暴露以后，还必须定义“会话上下文怎么装配”。

这也是通用壳层问题，而不是业务 prompt 问题。

装配至少要回答：

- 先装当前输入，还是先装项目摘要
- 历史记忆、最近 artifact、workspace 文件谁优先
- capability draft / capability registry 变更是否进上下文
- 会话切换时哪些上下文要丢弃，哪些要继承

### Session Policy Snapshot

很多系统的问题不是 capability 没有定义，而是 session 内策略是漂移的。

所以每个 session 还要有一份可持久化的 policy snapshot，记录：

- 当前 engine / model routing
- permission mode
- thinking / effort
- tool / agent delegation 开关
- budget / timeout / retry policy

这样用户切换 chat、刷新页面、恢复会话时，系统行为才不会漂移。

### Turn Contract

session 是长期状态，但每一轮 `turn` 还会临时覆盖 session 默认值。

如果这层不单独定义，就会出现：

- 用户本轮显式 pin 的 capability 泄漏到后续 turn
- 本轮临时提高的 thinking / effort 被错误持久化
- 本轮临时禁用的 capability 影响整个 session

所以通用标准还必须补一层 `turn contract`。

建议最小问题集如下：

- 本轮输入带来了哪些显式 mention / pin / temporary enable
- 本轮是否临时覆盖 permission / thinking / effort / budget
- 本轮是否附带草案对象、审批对象或待确认 diff
- 本轮结束后哪些状态回写 session，哪些只保留在 turn

### Capability Version And Compatibility

只定义 capability create / update / deprecate 还不够，因为现实里能力会演化。

所以还必须补：

- capability version schema
- alias / canonical id 规则
- backward compatibility 声明
- migration / replacement 策略
- deprecated capability 的 session 可见性策略

否则系统会出现：

- 老会话引用的是旧能力 ID
- 新 session 默认看见的是新版本
- 恢复旧 chat 时 binding 解析到错误目标

### Session Branch / Merge / Handoff

session 既然允许 `branch / merge / handoff`，就必须定义它们的语义，而不是只在 manifest 里留布尔值。

通用层至少要回答：

- branch 时复制哪些内容，丢弃哪些内容
- merge 时谁是 source of truth
- handoff 给另一个 agent / 通路 / 人类时，交接包里包含哪些状态
- merge / handoff 后 capability binding 和 policy snapshot 如何重算

### Identity And Scope Contract

如果不先定义 identity / scope，后面的 session、artifact、capability 都会变成漂移状态。

通用层至少要固定这些 scope：

- `user`
- `organization`
- `workspace`
- `project`
- `session`
- `turn`
- `artifact`
- `capability`

必须回答：

- 哪些 scope 是父子继承
- 哪些 scope 是硬隔离
- capability / artifact / memory 分别挂在哪个 scope
- 跨 scope 引用时如何授权、复制或拒绝

### Artifact Lifecycle Contract

artifact 不能只定义 schema，还必须定义生命周期。

通用层至少要支持：

- `draft`
- `validated`
- `committed`
- `published`
- `archived`
- `superseded`

Vertical Kernel 再决定：

- 哪些 artifact 允许跳过某些阶段
- 哪些 artifact 发布后不可回写
- 哪些 artifact 被 supersede 后仍可被旧 session 引用

### Approval Decision Contract

审批不只是“有个 pending approval”就结束了。

通用层还必须定义：

- 谁是 approver subject
- 决策对象是什么
- `approve / reject / revise / expire` 的状态机
- 拒绝或过期后触发什么 recovery / rollback
- 审批结果如何回写 session、artifact、capability registry

### Failure And Recovery Contract

如果只写 retry / resume，不写 failure taxonomy，运行时一定会混乱。

通用层至少要区分：

- `transient failure`
- `deterministic failure`
- `partial success`
- `blocking approval`
- `conflict failure`
- `compensation required`

还要明确：

- 哪类失败允许重试
- 哪类失败必须回滚
- 哪类失败只能进入人工接管

### Observability And Trace Contract

Vertical PROMA 还必须有一条统一 trace 链，不然 capability、session、artifact 各自存在，排查还是碎的。

最小链路应是：

- `workspace -> project -> session -> turn -> run -> capability -> artifact`

通用层负责：

- trace id 规则
- parent / child span 规则
- 事件归档点
- 用户可见 trace 与内部 trace 的分层

### Compilation And Invalidation Contract

既然 prompt、binding、context 都是编译产物，就必须定义什么时候重编译、什么时候失效。

至少要回答：

- capability registry 变化时，哪些 session 需要 rebind
- session profile 变化时，哪些 prompt / context 要重编译
- artifact / memory 更新时，哪些缓存失效
- turn override 是否只影响当前 turn，还是要回写 session

### Dependency And Conflict Contract

有 capability mutation，就一定会出现 dependency 和 conflict。

所以通用层还必须定义：

- dependency graph 的最小结构
- 循环依赖检测
- 版本冲突检测
- 名称冲突 / alias 冲突
- scope 冲突
- merge / replace 时的冲突解决顺序

### Portability And Packaging Contract

如果目标是“之后做很多垂直 PROMA”，那就不能只在当前代码库里复用，还要支持打包迁移。

通用层至少要定义：

- 一个 vertical package 里包含哪些对象
- kernel、session profile、capability type、artifact template 怎样导出
- 哪些部分是 portable，哪些部分必须本地重绑
- 导入另一个产品时，哪些 compatibility check 必须先跑

### 通用能力原型

为了避免每个垂直都重新起名，建议先用一组跨领域稳定的 capability archetype 做第一层抽象。

最常见的 8 类如下：

| Archetype | 核心职责 | 稳定输入形态 | 稳定输出形态 |
|---|---|---|---|
| `rule` | 对给定条件做确定性约束或判断 | 上下文事实、约束条件、候选动作 | 允许/拒绝、约束集合、决策标签 |
| `signal` | 对对象或状态给出单点判定、分数或标签 | 观测值、特征、局部上下文 | 分数、标签、概率、触发标记 |
| `strategy` | 组合多个上游能力形成可执行决策逻辑 | 多个 signal/rule/model 的结果、目标、约束 | 行动计划、路由决策、执行配置 |
| `model` | 学习或推理某种输入到输出的映射 | 样本、特征、训练配置或推理输入 | 预测、表示、生成结果、模型状态 |
| `transform` | 把一种表示变成另一种表示 | 原始输入、中间结构、转换参数 | 规范化结构、派生特征、重写结果 |
| `evaluator` | 对候选结果做质量、风险或一致性评估 | 候选结果、评价标准、上下文 | 分数、诊断、通过/失败、改进建议 |
| `workflow-node` | 工作流中的一个可编排执行单元 | 当前状态、依赖产物、节点参数 | 更新后的状态、节点产物、后续触发信号 |
| `integration-adapter` | 把内部能力系统与外部系统对接 | 标准化请求、认证信息、外部对象标识 | 标准化响应、同步结果、外部副作用记录 |

任何新领域先尽量映射到这 8 类之一，再决定是否需要新增 archetype。

这样做的价值是：

- Shared Shell 可以稳定支持一套 capability ops 生命周期
- Vertical Kernel 只需要声明本行业用了哪些 archetype、每类字段是什么

### 通用对话操作语法

如果希望“所有能力管理都通过对话完成”，那自然语言至少要被归约成一组稳定操作动词。

建议最小集合如下：

| 用户自然语言 | 归一化操作 |
|---|---|
| 把 A 和 B 组合成 C | `compose` |
| 按这个思路新建一个 | `create` |
| 基于现有能力改一下 | `update` |
| 先跑一下看看效果 | `test` |
| 正式加到系统里 | `register` |
| 替换原来的版本 | `replace` |
| 先别上线，只保存草稿 | `draft-only` |
| 停用/删除这个能力 | `deprecate` |

所以：

- “把能力 A 和能力 B 组合成一个新能力” = `compose(<target-type>)`
- “创建一个新的可训练能力并先验证” = `create(<trainable-type>)` + `test(<trainable-type>)` + 可选 `register(<trainable-type>)`

以后 Shared Shell 解析的不是业务词，而是这套归一化 capability ops。

Vertical Kernel 再决定：

- `<target-type>` 在本行业意味着哪些字段
- 哪类能力在本行业允许训练、验证、审批与发布

### 编译后的通用 Draft 契约

无论哪个垂直领域，通过对话生成能力时，最终都应该先产出一份结构化草案，而不是直接写死代码或 prompt。

建议通用草案结构如下：

```js
const capabilityDraft = {
  id: '<generated-id>',
  capabilityType: '<target-type>',
  archetype: '<archetype>',
  op: '<capability-op>',
  status: 'draft',
  sourceIntent: '<user-intent>',
  dependencies: ['<capability-a>', '<capability-b>'],
  spec: {
    objective: '',
    inputs: [],
    logic: [],
    outputs: []
  },
  validationPlan: ['schema-check', 'dry-run', 'domain-validation'],
  publication: {
    targetRegistry: '<registry-key>',
    approvalRequired: true,
    publishScope: '<scope>'
  }
}
```

真正的通用边界在这里：

- Shared Shell 负责把自然语言变成这种 draft
- Vertical Kernel 负责定义 `spec` 里到底有哪些字段、怎样才算验证通过

## Capability Standard

任何垂直 Proma 的能力项都不能只写“功能名”，必须至少带这些字段：

```js
{
  id: '<capability-id>',
  kind: '<capability-kind>',
  runtimeKinds: ['<runtime-kind>'],
  supportedEngines: ['codex', 'claude-code'],
  supportStatus: '<support-status>',
  origin: 'vertical-native',
  alignmentDecision: 'local-only',
  rationale: '<why-this-belongs-to-the-vertical-kernel>'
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

但这还不够。

上面这些字段只能回答“这个能力属于谁、准备给谁用、理论上在哪些 runtime 中出现”，还不能回答“它有没有真的跑起来”。

如果文档只写到这里，工程实现里就很容易出现下面这种假闭环：

- 前端可以 `@` / `/` / `#` 引用
- prompt 里能看到对应说明
- 但后端没有 resolver / dispatcher / executor
- 最终只是“注入描述”，并没有真实调用

这正是垂直 Proma 最常见的失败方式。

## Reference Is Not Execution

以后任何能力都必须明确区分 4 层：

1. `reference surface`
   - 用户怎么点名这个能力
   - 例如 `<mention-syntax>`、`<slash-command>`、`<capability-token>`
2. `resolution`
   - 后端如何把这段引用解析成一个能力实体
   - 例如解析出 `kind=<capability-kind>`、`id=<capability-id>`
3. `dispatch`
   - runtime 如何把这个能力交给真正的执行器
   - 例如 `<chat-dispatcher>`、`<agent-dispatcher>`、`<integration-dispatcher>`
4. `result return`
   - 执行结果如何回到会话、事件流、artifact 或结构化结果里

少任意一层，都不能叫“执行已接通”。

### 支持状态必须按闭环来判

- `real`
  - 已经完成 `reference -> resolution -> dispatch -> result return`
  - 至少在一个声明的 `runtimeKind` 里真实可跑
- `partial`
  - 只在部分 runtime 里闭环
  - 或执行能跑，但结果/事件/降级链还没打通
- `planned`
  - 只有文档、前端入口或 prompt 注入
  - 没有真实 dispatcher / executor

也就是说：

- 能引用，不等于能执行
- 能展示，不等于 runtime 已接入
- 能写进 prompt，不等于通路已经成立

## Execution Contract Extension

从现在开始，能力契约字段必须从“身份信息”扩成“身份 + 执行信息”。

建议最小结构如下：

```js
{
  id: '<capability-id>',
  title: '<capability-title>',
  kind: '<capability-kind>',
  origin: 'vertical-native',
  alignmentDecision: 'local-only',
  runtimeKinds: ['<runtime-kind>'],
  supportStatus: '<support-status>',

  reference: {
    syntaxes: ['<mention-syntax>'],
    autocompleteSource: '<autocomplete-source>'
  },

  resolution: {
    resolver: '<resolver-key>',
    entityType: '<entity-type>'
  },

  execution: {
    bindingType: '<binding-type>',
    dispatcher: '<dispatcher-key>',
    handler: '<handler-key>',
    resultShape: '<result-shape>'
  },

  returnPath: {
    eventChannel: '<event-channel>',
    artifactType: '<artifact-type>',
    userVisibleTrace: true
  },

  fallbackPolicy: 'explain-unavailable',

  authoring: {
    conversationManaged: true,
    capabilityType: '<capability-type>',
    lifecycle: ['draft', 'validated', 'registered'],
    compiler: '<draft-compiler>',
    validator: '<draft-validator>',
    registryWriter: '<registry-writer>'
  }
}
```

### 新增字段的意义

- `reference.syntaxes`
  - 解决“用户怎么点名”
- `reference.autocompleteSource`
  - 解决“前端补全从哪来”
- `resolution.resolver`
  - 解决“后端谁来解析”
- `execution.bindingType`
  - 解决“到底接的是 prompt、tool、workflow 还是 mcp”
- `execution.dispatcher`
  - 解决“哪一层来调度”
- `execution.handler`
  - 解决“真正执行函数是谁”
- `returnPath`
  - 解决“结果回到哪里”
- `fallbackPolicy`
  - 解决“没接通时如何如实降级”
- `authoring`
  - 解决“这个能力能不能通过自然语言被创建、修改、注册”

如果没有这些字段，能力表就只是名词表，不是运行时契约。

## Current Failure Pattern To Avoid

以后看到下面这种状态，必须直接判定为“文档不完整，禁止声称已支持”：

| 能力类型 | 引用 | 执行 | 正确判定 |
|---|---|---|---|
| Agent 工具 | 有 | 无 | `planned` |
| Skill | 有 | 只注入知识，不调执行器 | `planned` 或 `partial` |
| MCP | 有 | 后端未处理 | `planned` |

正确说法应该是：

- “有引用机制，但没有执行机制”
- “有能力暴露，但没有执行闭环”
- “有 UI 和 prompt，缺 resolver / dispatcher / return path”

而不是：

- “能力已接入”
- “只差一点 UI”
- “模型理论上会用到”

## Runtime Mode Taxonomy

`Shared Shell` 不只要定义边界，还必须定义“运行模式到底怎么落地”。

这里要严格区分 3 类概念：

### 1. Runtime Kind

这是系统级执行通路。

- `chat`
  - 单轮或短链条对话
  - 可带工具循环
- `agent`
  - 长链条编排
  - 带 stop / retry / permission / queue / resume / multi-agent

`runtimeKinds` 字段描述的就是这个层。

### 2. Permission / Execution Mode

这是 `agent runtime` 内部的执行策略，不是新的业务模式。

对照 Proma 当前源码：

- `acceptEdits`
  - 自动编辑
  - 文件编辑自动允许，危险操作需确认
- `bypassPermissions`
  - 完全自动
  - 对应很多人说的 `auto mode`
- `plan`
  - 只规划不执行
  - 先出计划，再等待用户批准继续

所以：

- `auto` 不是一个独立 runtime
- 它是 `agent runtime` 下的执行策略名
- 旧的 `auto` 应迁移到 `bypassPermissions`

### 3. Thinking Configuration

`think` 在 Proma 源码里不是一个独立运行模式，而是推理配置。

对照 `packages/shared/src/types/agent.ts`：

- `ThinkingConfig`
  - `adaptive`
  - `enabled`
  - `disabled`
- `AgentEffort`
  - `low`
  - `medium`
  - `high`
  - `max`

这意味着：

- `think` 不应该和 `chat / agent / plan / auto` 混成同一层
- 它是模型推理深度参数
- 应该作为 runtime 参数挂在具体请求上，而不是作为 capability 契约字段滥用

## Concrete Shared Shell Implementation

这部分必须从 Proma 源码拿，不是从业务文档脑补。

### Chat Runtime

Proma 当前 `chat runtime` 的实现不是“模型自己发挥”，而是明确的三段式：

1. `chat-tool-registry.ts`
   - 把已启用工具转换成 `ToolDefinition`
   - 同时附带 `systemPromptAppend`
2. `chat-tool-executor.ts`
   - 按工具名分发到真正的执行函数
3. `chat-service.ts`
   - 维护 `MAX_TOOL_ROUNDS`
   - 调用 provider
   - 处理 continuation messages
   - 执行 tool loop
   - 把工具活动和最终结果写回流式事件

所以 chat 里的 tool loop 不是一句“支持 tool loop”就完了，而是：

- 有 registry
- 有 executor
- 有 continuation loop
- 有结果回写

### Agent Runtime

Proma 当前 `agent runtime` 主要落在：

- `agent-service.ts`
  - IPC 薄层
  - 只负责实例创建和事件转发
- `agent-orchestrator.ts`
  - 真正的运行时核心
  - 并发守卫
  - session 生命周期
  - 环境构建
  - 工具/权限/事件流
  - retry
  - stop
  - auto-resume
  - multi-agent / team 结果收集

所以 agent runtime 的正确抽象不是“更聪明的 prompt”，而是：

- orchestrator
- event bus
- permission services
- resume / retry / stop
- agent teams

## Tool Registration Rule

以后所有垂直能力，都必须先回答自己属于哪种绑定方式：

- `prompt-only`
  - 只能注入说明，不可声称执行
- `chat-tool-registry`
  - 注册成 chat tool，由 tool executor 分发
- `agent-tool-registry`
  - 注册成 agent 可调用工具
- `mcp-server`
  - 通过 MCP server 暴露，再由 runtime 调用
- `workflow-step`
  - 不是自由工具，而是工作流节点

这一步不写清楚，后面一定会出现“前端能选，后端没人接”的问题。

## Frontend Mention Completion Rule

前端 `@` 引用补全也必须被视为 shared shell 的一部分，而不是零散 UI 功能。

它至少要有 3 层：

1. `autocomplete source`
   - 文件、Skill、MCP、factor、agent-tool 等的注册表
2. `mention token`
   - UI 插入的结构化引用文本
3. `backend resolver`
   - 把 mention token 解析成真正能力实体

如果只有前端补全，没有后端 resolver，那么它只是“好看的输入法”，不是能力系统。

## Where To Read Runtime Details

这份文档只定义边界和最小执行约束。

更具体的 Shared Shell 运行时实现，统一放到：

- `docs/architecture/proma-shared-shell-runtime.md`

以后再做任意垂直 Proma，必须把这两份文档一起看：

1. 先看边界标准
2. 再看 Shared Shell 运行时实现
3. 最后再编译 vertical kernel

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
6. `capability type schema set`
7. `evaluation checklist`

缺一个都意味着还在靠 prompt 临时拼。

## Further Reading

- `docs/architecture/proma-shared-shell-runtime.md`
- `docs/architecture/vertical-proma-canonical-data-model.md`
- `docs/architecture/vertical-proma-event-api-contract.md`
- `docs/guides/vertical-proma-adoption-playbook.md`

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
6. 能证明每个宣称“已支持”的能力已经闭合 `reference -> resolution -> dispatch -> return`

## Practical Rule Of Thumb

给任何一个变化做分类时，只问这两句：

1. 这是在定义系统怎样运行，还是在定义这个行业怎样才算做对？
2. 如果我换一个行业，这个东西还应该存在吗？

如果答案偏向运行机制和跨行业稳定性，就放到 shared shell。

如果答案偏向行业正确性和业务语义，就放到 vertical kernel。

这就是以后所有垂直 Proma 的第一层判定标准。
