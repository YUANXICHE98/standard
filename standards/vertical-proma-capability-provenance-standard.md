# Vertical PROMA Capability Provenance Standard

## Goal

这份标准回答：

- 一个 capability 到底来自哪里
- 它在新业务里是直接复用、适配复用，还是本地特化
- 它能在哪些 runtime 上工作
- 它到底是真的可执行，还是 UI 上看起来可执行

如果没有 provenance，能力列表就只是名字集合，不是可治理、可迁移、可验真的平台对象。

## Core Rule

每个 capability 都必须是结构化对象，而不是 prompt 里的随手提法。

最少要能回答 5 个问题：

1. 它是什么类型
2. 它来自哪里
3. 它与 shared shell / vertical kernel 的边界关系是什么
4. 它在哪些 runtime/engine 上真实可用
5. 它现在是 `real`、`partial` 还是 `planned`

## Capability Object Levels

需要区分 3 层：

### 1. Capability Type

定义一种能力 archetype，例如：

- knowledge-skill
- mcp-connector
- agent-tool
- artifact-compiler
- approval-handler

### 2. Capability Registry Entry

定义一个具体能力实例，例如：

- `sibyl-literature`
- `tavily`
- `github`
- `ssh-server`
- `docx-compiler`

### 3. Capability Binding

定义该能力在某个 session / turn / run 中如何生效，例如：

- pinned
- temporary
- inherited
- denied
- requires-approval

## Required Provenance Fields

每个 `CapabilityRegistryEntry` 至少应包含：

```js
const CapabilityRegistryEntry = {
  capabilityId: '<capability-id>',
  canonicalId: '<canonical-id>',
  title: '<title>',
  capabilityType: '<capability-type-id>',
  archetype: '<archetype>',
  origin: 'proma-shared' | 'vertical-native' | 'third-party' | 'platform-local',
  alignmentDecision: 'adopt' | 'adapt' | 'local-only' | 'reject',
  supportStatus: 'real' | 'partial' | 'planned',
  runtimeKinds: ['chat', 'agent'],
  supportedEngines: ['<engine-id>'],
  visibleScopes: ['workspace', 'project', 'session', 'turn'],
  dependencies: ['<capability-id>'],
  conflictsWith: ['<capability-id>'],
  approvalPolicyRef: '<policy-ref>',
  artifactEffects: ['<artifact-type-id>'],
  rationale: '<why this capability exists>'
}
```

## Origin Semantics

### `proma-shared`

来自跨业务可复用壳层能力，例如：

- provider/channel adapters
- chat runtime tools
- agent orchestration helpers
- trace, approval, package helpers

### `vertical-native`

来自某个垂直业务内核，例如：

- 行业特定 skill
- 行业对象校验器
- 行业 artifact compiler
- 行业评估器

### `third-party`

来自外部系统或外部服务，例如：

- Tavily
- GitHub
- 浏览器自动化
- CRM / ERP / 数据库连接器

### `platform-local`

来自某个平台自己的局部实现，不一定值得迁移。例如：

- 某个产品临时适配层
- 旧接口兼容桥
- 仅用于过渡的内部工具

## Alignment Decision Semantics

### `adopt`

可以跨业务直接复用，且不需要改核心语义。

### `adapt`

结构可复用，但名称、输入输出、展示或策略需要按业务适配。

### `local-only`

与当前业务强绑定，不应被当成 shared shell 标准件。

### `reject`

不应继续暴露到用户路径，或不应进入新 vertical 的通用包。

## Support Status Semantics

### `real`

同时满足：

- registry 中存在
- resolver 能识别
- executor / dispatcher 已接通
- 结果可回写到 event / trace / artifact / state
- 错误与审批链闭环存在

### `partial`

只接通了部分链路，例如：

- 可识别但不可执行
- 可执行但无法回流到 artifact
- 前端可选但运行时不完整

### `planned`

只有规范、设计或待办，没有真实运行能力。

## Capability Binding Ladder

任何能力都必须明确自己落在哪一级：

1. `prompt-only`
   只能被提示词提及，不能被 runtime 识别。
2. `resolver-only`
   runtime 可识别引用，但没有实际 dispatcher。
3. `dispatchable`
   可分发到执行器，但缺少完整状态回写或产物回流。
4. `fully-executable`
   执行、事件、trace、artifact、approval、error path 都完整。

只有第 4 级才允许在产品上标注为 `real`。

## Provenance Decision Matrix

| Capability Example | Origin | Alignment | Typical Runtime | Default Status |
|---|---|---|---|---|
| provider adapter | `proma-shared` | `adopt` | chat / agent | real |
| session trace viewer | `proma-shared` | `adopt` | agent | partial or real |
| domain artifact compiler | `vertical-native` | `local-only` | chat / agent | real |
| GitHub connector | `third-party` | `adapt` | chat / agent | partial or real |
| temporary compatibility bridge | `platform-local` | `reject` or `local-only` | varies | partial |

## Capability Provenance Map

每个 vertical package 都应交付一张正式映射表：

| capabilityId | title | origin | alignmentDecision | runtimeKinds | supportedEngines | supportStatus | owner | rationale |
|---|---|---|---|---|---|---|---|---|
| `<id>` | `<title>` | `<origin>` | `<decision>` | `<runtimes>` | `<engines>` | `<status>` | `<owner>` | `<why>` |

这张表是：

- capability picker
- runtime exposure
- package export
- compatibility check
- 文档验收

的共同来源。

## UI Exposure Rules

前端展示 capability 时，至少应显式暴露：

- capability title
- origin badge
- alignment badge
- runtime badge
- support status
- short rationale

禁止：

- 只显示一个名字，不显示真实性状态
- 把 `planned` 包装成可用功能
- 把 `partial` 显示成完整 agent/tool
- 把第三方连接器误标成 shared shell 原生能力

## Dependency And Conflict Rules

provenance 不只是标签，还会影响运行时约束。

每个 capability 应至少声明：

- `dependencies`
  运行前必须具备的能力、上下文或配置
- `conflictsWith`
  不可同时启用的能力
- `approvalPolicyRef`
  高风险能力对应的审批策略
- `artifactEffects`
  可能读写的 artifact 类型

## Packaging Rules

导出 vertical package 时：

- 必须一起导出 capability provenance map
- 必须保留 capability type 与 registry entry 的对应关系
- 必须在导入前做 origin/alignment/runtime/engine compatibility check

否则导入方无法判断：

- 哪些是 shared shell 缺口
- 哪些是 vertical kernel 缺口
- 哪些是第三方依赖缺口

## Acceptance

一个 capability 只有满足下面条件，才算进入 Vertical PROMA 通用实施包：

1. 有 type 与 registry entry
2. 有 provenance 字段
3. 有 binding level
4. 有 runtimeKinds 与 supportedEngines
5. 有 supportStatus
6. 有 dependency/conflict/approval 规则
7. 能被 package export/import 与 compatibility check 消费

## Common Failure Modes

- 把 capability 当成 UI 标签而不是平台对象
- 把“接了 prompt”当成“接了 runtime”
- 看见能点就说 `real`
- 不记录 capability 来历，导致迁移时无法拆 shared shell 与 business kernel
- 第三方连接器只写名字，不写依赖和审批约束
