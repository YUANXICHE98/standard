# Proma Shared Shell Runtime Standard

## Goal

这份文档专门回答一个问题：

- Shared Shell 不只是“抽象概念”，在工程上到底怎么实现？

它是 `Vertical Proma Boundary Standard` 的执行层补充。

如果前一份文档回答“什么该复用、什么该本地化”，这一份回答的是：

- `auto / think / plan` 在 Proma 源码里分别是什么
- tool loop 怎样才算真的接通
- 工具注册机制怎样设计
- `@` / `/` / `#` 引用怎样从前端一路走到后端执行

## Source Basis

这份运行时标准直接对照 Proma 当前源码整理，核心依据包括：

- `apps/electron/src/main/lib/chat-service.ts`
- `apps/electron/src/main/lib/chat-tool-registry.ts`
- `apps/electron/src/main/lib/chat-tool-executor.ts`
- `apps/electron/src/main/lib/agent-service.ts`
- `apps/electron/src/main/lib/agent-orchestrator.ts`
- `packages/shared/src/types/agent.ts`
- `packages/shared/src/types/chat.ts`
- `apps/electron/src/renderer/components/agent/PermissionModeSelector.tsx`

## Runtime Taxonomy

### Chat Runtime

`chat runtime` 负责：

- provider/channel 调用
- 流式文本返回
- 短链条工具循环
- 附件与上下文注入
- 工具活动回写

Proma 当前并不是把 chat 做成“纯回答模式”，而是在 `chat-service.ts` 中维护：

- `MAX_TOOL_ROUNDS`
- `continuationMessages`
- `enabledToolIds`
- `thinkingEnabled`

这意味着 chat 也可以有自动工具循环，只是它仍然是短链条、单会话内的。

### Agent Runtime

`agent runtime` 负责：

- 长链条执行
- stop / retry / queue
- permission / approval
- session resume
- auto-resume
- multi-agent / teams
- 更丰富的事件流

Proma 里这层的核心不在 UI，而在 `agent-orchestrator.ts`。

`agent-service.ts` 只是 IPC 薄层，真正的调度、并发守卫、错误恢复和事件编排都在 orchestrator。

## Auto, Plan, Think: Exact Meaning

### Auto

Proma 源码里，`auto` 不是独立 runtime。

在 `packages/shared/src/types/agent.ts` 里，旧值会迁移为：

- `auto -> bypassPermissions`

因此：

- `auto` 本质是 `agent runtime` 的一个执行策略
- 它的意思是“权限默认放开，自动继续执行”
- 不是第三种与 `chat` / `agent` 平级的 runtime kind

### Plan

`plan` 也是 `agent runtime` 内部的执行策略。

它对应：

- 只规划，不执行
- 生成工具使用计划
- 等待用户批准后再退出 plan 阶段继续执行

在 Proma 里，这不是 UI 假按钮，而是：

- `PromaPermissionMode = 'plan'`
- 配合 `ExitPlanModeRequest` / `ExitPlanModeResponse`
- 以及 `agent-exit-plan-service` 这类审批链

### Think

`think` 在 Proma 源码里不是独立 mode，而是 reasoning 配置。

`packages/shared/src/types/agent.ts` 里定义了：

- `ThinkingConfig`
  - `adaptive`
  - `enabled`
  - `disabled`
- `AgentEffort`
  - `low`
  - `medium`
  - `high`
  - `max`

所以：

- `think` 应被归入“请求级推理参数”
- 不应与 `auto` / `plan` / `chat` / `agent` 混在同一层

## Tool Loop Is A Runtime Mechanism

Proma 的 `tool loop` 不是 prompt 习惯，而是标准运行时结构：

1. 工具注册
   - `chat-tool-registry.ts`
   - 根据启用状态返回 `ToolDefinition[]`
2. 工具执行器
   - `chat-tool-executor.ts`
   - 按工具名分发到真实 handler
3. continuation loop
   - `chat-service.ts`
   - 检查 `toolCalls`
   - 执行工具
   - 追加 continuation messages
   - 直到达到停止条件或轮数上限
4. 结果回写
   - 流式事件
   - tool activity
   - assistant message

结论：

- 只把工具名注入 prompt，不叫 tool loop
- 只有 registry + executor + continuation + return path 都存在，才叫 tool loop

## Tool Registration Mechanism

### Chat Tool

Proma 的 chat tool 注册机制至少包含：

- `meta`
  - 标题、说明、参数、是否可用
- `definition`
  - 转成 provider 可理解的 `ToolDefinition`
- `availability`
  - 凭据或配置是否满足
- `systemPromptAppend`
  - 工具额外说明
- `executor binding`
  - 哪个 handler 真正执行

如果你在垂直产品里只做了：

- 工具名字
- UI 选择器
- prompt 注入

那还不能叫“工具注册完成”，因为缺了 execution binding。

### Agent Tool

Proma 的 agent tool 侧更接近 SDK / orchestrator 绑定：

- `AgentDefinition`
- `SAFE_TOOLS`
- permission service
- ask-user / exit-plan
- session event bus

所以 agent tool 的设计必须把这些一起考虑：

- 谁可以调
- 哪些工具允许
- 哪些要审批
- 事件怎样回显

## Capability Binding Ladder

以后 Shared Shell 里，任何能力都必须在文档里明确落在哪一层：

1. `prompt-only`
   - 只能解释，不执行
2. `resolver-only`
   - 后端能识别，但无 dispatcher
3. `dispatchable`
   - 能调度到 executor，但返回链不完整
4. `fully-executable`
   - 可执行且结果会回到事件流/产物/状态

只有第 4 层，才能在 UI 上标成 `real`。

## Mention And Autocomplete

前端 `@` 补全不是装饰，它是 Shared Shell 的一部分。

标准结构应该是：

1. `autocomplete source`
   - 文件索引
   - Skill registry
   - MCP registry
   - domain capability registry
   - agent-tool registry
2. `mention token`
   - 统一的结构化引用文本
3. `backend parser`
   - 解析出 `kind` / `id`
4. `resolver`
   - 查到能力实体
5. `dispatcher`
   - 路由到真正执行器

Proma 现有共享类型里已经能看到这类基础设施痕迹：

- `SEARCH_WORKSPACE_FILES`
- `mentionedSkills`
- `mentionedMcpServers`

这说明引用不是“纯前端字符串玩法”，而是 runtime 的输入结构。

## Session Runtime Contract

Shared Shell 如果没有 session contract，就不可能做到“所有 chat 行为一致”。

Capability 解决的是“系统里有什么能力”，但 session 解决的是：

- 当前会话到底看见什么
- 当前会话到底怎么运行
- 当前会话切换、恢复、销毁时状态怎样变化

所以 session 不是 UI 状态，而是 Shared Shell 的一等运行时对象。

### Session Manifest Schema

Shared Shell 至少要维护一份结构化 session manifest：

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
  capabilityBinding: {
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

没有这份 manifest，就无法稳定回答：

- 为什么这个会话能看见某个能力
- 为什么切会话后行为变化
- 为什么恢复后策略漂移

### Session Lifecycle Hooks

Shared Shell 应把 session 生命周期显式建模成 hooks，而不是散落在页面逻辑里。

建议最小集合如下：

1. `onSessionCreate`
   - 初始化 session manifest 和默认 profile
2. `onSessionHydrate`
   - 从持久化存储恢复 session snapshot
3. `onSessionSwitch`
   - 切换当前 session，并重新装配 context / capability binding
4. `onSessionBeforeDispatch`
   - 在当前 turn 执行前冻结 policy snapshot
5. `onSessionAfterDispatch`
   - 回写 event、artifact、memory、binding 变更
6. `onSessionPersist`
   - 落盘当前 session manifest 与必要快照
7. `onSessionResume`
   - 处理中断恢复、auto-resume、恢复后的 rebind
8. `onSessionDestroy`
   - 做清理、解绑和最终归档

### Session-Capability Binding

Capability registry 只是“能力存在性”，不是“会话可见性”。

中间还必须有 session-capability binding 层，至少回答：

- 当前 session profile 默认暴露哪些 capability set
- 当前 turn 显式 mention 了哪些 capability
- 当前 session 临时启用了哪些 capability
- 哪些 capability 因 policy / scope / denial 被隐藏

建议把 binding 视为一个独立结果，而不是顺手拼到 prompt 里：

```js
const sessionCapabilityBinding = {
  sessionId: '<session-id>',
  visible: ['<capability-id>'],
  pinned: ['<capability-id>'],
  temporary: ['<capability-id>'],
  denied: ['<capability-id>'],
  resolutionOrder: ['pinned', 'temporary', 'profile-default', 'global-default']
}
```

### Session Context Assembly

运行时还必须明确 context assembly，而不是让不同页面各自拼接上下文。

建议统一走一条装配链：

1. session manifest
2. 当前 turn 输入
3. session memory
4. artifact snapshot
5. workspace snapshot
6. capability binding
7. prompt compilation

这一步如果不统一，就会出现：

- 同一项目不同 chat 上下文不一致
- 恢复后的 chat 看见的上下文和首次进入不一致
- capability draft 改了，但当前 session 还在用旧上下文

为了避免每个产品都自己发明 context source 格式，建议再补一个统一 descriptor：

```js
const contextSourceDescriptor = {
  sourceId: '<source-id>',
  sourceKind: '<source-kind>',
  scope: '<scope>',
  freshnessPolicy: '<freshness-policy>',
  priority: '<priority>',
  truncationPolicy: '<truncation-policy>'
}
```

### Session Persistence And Resume

Proma 里已经有 session resume / auto-resume 这一层，所以 Vertical PROMA 文档里不能只写“支持恢复”，必须写清楚恢复契约。

至少要区分 3 类内容：

- `restorable manifest`
  - profile、policy、binding、context scopes
- `restorable execution state`
  - 当前 run、队列、pending approval、continuation state
- `non-restorable volatile state`
  - 临时 UI 展开态、瞬时 hover、一次性提示

只有这样，系统才能在刷新、切 chat、重启后保持行为一致。

### Pending Approval State

如果 runtime 有 approval / plan / ask-user 这类中间态，就不能只把它们当消息文本。

建议统一维护：

```js
const pendingApprovalState = {
  approvalId: '<approval-id>',
  sessionId: '<session-id>',
  scope: '<approval-scope>',
  requestedBy: '<runtime-component>',
  blockingRunId: '<run-id>',
  expiresAt: '<timestamp>',
  decisionOptions: ['approve', 'reject', 'revise']
}
```

这样 session resume、branch、handoff 时，待审批对象才不会丢。

### Turn Overrides

session manifest 解决的是长期默认值，但运行时还必须显式处理 turn overrides。

建议把每个 turn 也看成一个小型 envelope：

```js
const turnEnvelope = {
  turnId: '<turn-id>',
  sessionId: '<session-id>',
  input: '<user-input>',
  temporaryPolicy: {
    permission: '<optional-override>',
    thinking: '<optional-override>',
    effort: '<optional-override>'
  },
  temporaryBinding: {
    pinned: ['<capability-id>'],
    temporary: ['<capability-id>']
  },
  carryback: {
    persistToSession: ['<field-key>'],
    volatileOnly: ['<field-key>']
  }
}
```

没有这层，session 和 turn 的边界就会混掉。

### Capability Version Resolution

runtime 不只要解析 capability id，还要解析 capability version。

至少要统一下面这几步：

1. mention token -> canonical capability id
2. canonical id -> preferred version
3. preferred version -> session-compatible version
4. incompatible 时返回 migration / deprecation 提示

否则旧 chat 恢复、session resume、registry 替换后，解析结果会漂移。

### Branch, Merge, Handoff Semantics

如果 Shared Shell 允许 branch / merge / handoff，这三者都必须是运行时语义，不是 UI 文案。

最少要定义：

- branch snapshot 复制哪些内容
- merge 时 manifest / binding / memory / artifact 谁优先
- handoff packet 里必须带哪些状态
- handoff 后是否允许原 session 继续写入

这部分不定义，session lifecycle 就仍然是不完整的。

建议至少把 handoff packet 也结构化：

```js
const handoffPacket = {
  handoffId: '<handoff-id>',
  sourceSessionId: '<session-id>',
  targetRuntime: '<runtime-kind-or-engine>',
  manifestSnapshot: '<session-manifest-ref>',
  bindingSnapshot: '<binding-ref>',
  pendingApprovals: ['<approval-id>'],
  artifactRefs: ['<artifact-id>'],
  memoryRefs: ['<memory-id>']
}
```

## Shared Runtime Auxiliary Contracts

session、capability、turn 都立起来以后，Shared Shell 还需要一组辅助契约，避免实现时再次各写各的。

### Identity And Scope Resolution

运行时必须能稳定解析：

- 当前请求属于哪个 `user`
- 哪个 `organization`
- 哪个 `workspace`
- 哪个 `project`
- 哪个 `session`
- 哪个 `turn`

建议至少维护一个统一对象：

```js
const scopeEnvelope = {
  userId: '<user-id>',
  orgId: '<org-id>',
  workspaceId: '<workspace-id>',
  projectId: '<project-id>',
  sessionId: '<session-id>',
  turnId: '<turn-id>'
}
```

没有这层，binding、artifact、approval、trace 都会漂。

### Artifact Lifecycle Runtime

artifact 不只是“生成一个文件/对象”，运行时还要认识它当前处于哪个阶段。

```js
const artifactState = {
  artifactId: '<artifact-id>',
  lifecycle: '<artifact-lifecycle-state>',
  producedBy: '<run-or-capability-id>',
  visibleScopes: ['<scope-id>'],
  supersedes: ['<artifact-id>']
}
```

这样 session resume、merge、publish 才能正确处理 artifact。

### Approval Decision Runtime

除了 `pendingApprovalState`，还要定义审批结果对象：

```js
const approvalDecision = {
  approvalId: '<approval-id>',
  decision: '<approve-reject-revise-expire>',
  decidedBy: '<subject-id>',
  decidedAt: '<timestamp>',
  carryEffects: ['<effect-key>']
}
```

这样拒绝、修改、过期才能被后续 recovery / rollback 统一消费。

### Failure And Recovery Runtime

运行时还应该统一 failure envelope，而不是只抛字符串错误：

```js
const failureEnvelope = {
  failureId: '<failure-id>',
  kind: '<failure-kind>',
  scope: '<scope>',
  retryable: true,
  compensationRequired: false,
  recoveryStrategy: '<recovery-strategy>'
}
```

有了它，retry、resume、人工接管才会走同一套语义。

### Observability And Trace Runtime

运行时需要一个统一 trace envelope，把 session、turn、capability、artifact 关联起来：

```js
const traceEnvelope = {
  traceId: '<trace-id>',
  parentTraceId: '<parent-trace-id>',
  sessionId: '<session-id>',
  turnId: '<turn-id>',
  runId: '<run-id>',
  capabilityId: '<capability-id>',
  artifactId: '<artifact-id>'
}
```

这层不统一，产品侧永远只能“看起来像有过程”，但排查不了真实链路。

### Compilation And Invalidation Runtime

Shared Shell 还要显式维护编译与失效任务，而不是靠页面刷新碰运气：

```js
const invalidationTask = {
  taskId: '<task-id>',
  trigger: '<trigger-kind>',
  affectedScopes: ['<scope-id>'],
  affectedArtifacts: ['<artifact-id>'],
  actions: ['recompile-prompt', 'rebind-capabilities', 'refresh-context']
}
```

### Dependency And Conflict Runtime

能力系统一旦支持 compose / replace / deprecate，就必须有统一冲突对象：

```js
const conflictEnvelope = {
  conflictId: '<conflict-id>',
  kind: '<conflict-kind>',
  entities: ['<entity-id-a>', '<entity-id-b>'],
  resolutionPolicy: '<resolution-policy>'
}
```

### Portability And Packaging Runtime

如果 vertical proma 要跨产品迁移，就要有统一 package manifest：

```js
const verticalPackageManifest = {
  packageId: '<package-id>',
  kernelRef: '<kernel-ref>',
  capabilityTypeRefs: ['<type-ref>'],
  sessionProfileRefs: ['<profile-ref>'],
  artifactTemplateRefs: ['<template-ref>'],
  compatibilityChecks: ['<check-id>']
}
```

## Conversation-Native Capability Ops Runtime

如果产品目标是“从自然语言对话框完成一切”，那 Shared Shell 还必须支持另一条运行时链路：

- 不只是执行任务
- 还要通过对话创建、修改、测试、注册能力本身

这条链路的通用名字建议固定为：

- `conversation-native capability ops`

它不是量化专属，也不是科研专属，而是所有垂直 Proma 都会反复遇到的通用需求。

### 它解决的不是问答，而是能力变更

例如用户在对话里提出：

- “把能力 A 和能力 B 组合成新能力”
- “创建一个新的可训练能力”
- “把这段逻辑整理成以后都能调用的能力”

这些都不该被当成普通回答请求，而应当被识别为：

- `create capability`
- `compose capability`
- `test capability`
- `register capability`

### Shared Shell 的标准流水线

这条运行时链至少要有 7 段：

1. `intent classifier`
   - 判断这是普通任务，还是 capability mutation request
2. `operation planner`
   - 输出 `create / compose / update / test / register / deprecate`
3. `type resolver`
   - 解析目标 capability type
4. `draft compiler`
   - 把自然语言转成结构化草案
5. `validator runner`
   - 调用对应 validator / sandbox / domain-check / dry-run
6. `registry writer`
   - 写入、更新、版本化、回滚
7. `runtime exposure`
   - 把新能力接入 autocomplete、resolver、dispatcher、executor

这里最关键的是最后一步。

如果系统只做到：

- 对话里说“已帮你生成能力”
- 数据库里留下一段说明文字

但没有把新能力暴露给后续 runtime，那依然是假闭环。

### Shared Shell 提供通用骨架

无论垂直领域是什么，下面这些都应由 Shared Shell 统一提供：

- capability mutation event schema
- draft / validated / registered / deprecated 状态机
- approval / publish / rollback 机制
- registry write audit trail
- compiler / validator / registry writer 的统一调度接口
- 新能力注册后的 autocomplete / resolver / dispatcher 刷新

这样换业务时，替换的是：

- capability type schema
- domain compiler
- domain validator

而不是重写整条对话控制链。

### Operation Planner 输出契约

为了让 Shared Shell 在不同垂直领域中保持一致，`operation planner` 的输出也应保持通用，不要混入领域名词。

建议最小结构如下：

```js
const capabilityMutationPlan = {
  intentKind: 'capability-mutation',
  op: '<capability-op>',
  targetType: '<target-type>',
  targetIdHint: '<suggested-id>',
  dependencies: ['<dependency-id>'],
  requestedActions: ['draft', 'validate', 'register'],
  missingInputs: [],
  approvalRequired: ['<approval-scope>'],
  compilerKey: '<domain-compiler>',
  validatorKey: '<domain-validator>',
  registryWriterKey: '<registry-writer>'
}
```

这个 plan 一旦成立，后面的运行时骨架就应该稳定不变：

- planner 产出 plan
- compiler 根据 plan 生成 draft
- validator 根据 plan 执行验证
- registry writer 根据 plan 落盘
- runtime exposure 把新能力接到 autocomplete、resolver、dispatcher、executor

## Runtime Correctness Checklist

一个 Shared Shell 运行时设计完成，至少满足：

1. `chat` 和 `agent` 两类 runtime 明确区分
2. `auto` / `plan` 被定义为 agent 执行策略，而不是新的 runtime kind
3. `think` 被定义为 reasoning config，而不是假的模式按钮
4. tool loop 具备 registry、executor、continuation、return path
5. mention/autocomplete 具备 source、parser、resolver、dispatcher
6. capability mutation request 具备 intent、compiler、validator、registry writer、runtime exposure
7. 每个能力都能证明自己不是“只可引用，不可执行”

## ScienceForge Current Gap Pattern

对照这套标准，ScienceForge 当前最需要避免的就是下面三类假闭环：

| 场景 | 当前状态 | 缺失层 |
|---|---|---|
| Agent 工具 `@<capability-token>` | 有引用，无执行 | resolver + dispatcher + return path |
| Skill 选择器 | 有选择，主要是说明注入 | execution binding |
| MCP 选择器 | 有选择，后端常未真正处理 | dispatcher + executor |

所以后续实施顺序不能再是：

- 先做前端引用
- 再做 prompt 说明
- 最后才想执行

正确顺序应当是：

1. 先定义 binding type
2. 再定义 resolver / dispatcher
3. 再做前端引用和补全
4. 最后才声明 `supportStatus = real`

## Further Reading

- `docs/standards/vertical-proma-boundary-standard.md`
- `docs/architecture/vertical-proma-canonical-data-model.md`
- `docs/architecture/vertical-proma-event-api-contract.md`
- `docs/guides/vertical-proma-adoption-playbook.md`
