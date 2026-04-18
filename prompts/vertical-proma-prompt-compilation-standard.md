# Vertical PROMA Prompt Compilation Standard

## Goal

这份标准回答的是：

- 当 shared shell 和 vertical kernel 都已经定义好之后，prompt 应该怎样被编译出来
- 什么可以写进 prompt
- 什么绝不能只存在于 prompt

核心原则：

- `kernel is source of truth`
- `prompt is compiled view`

## The Three Prompt Layers

任何 Vertical PROMA 都只建议保留 3 层 prompt 输入：

1. `shared shell prompt`
2. `vertical kernel appendix`
3. `task prompt`

不要把所有内容糊成一大段 mega prompt。

## 1. Shared Shell Prompt

由 shared shell 编译而来，跨业务相对稳定。

可包含：

- 运行时行为边界
- tool loop 说明
- approval / stop / retry 原则
- artifact / trace / state 写回原则
- 对 session、turn、capability binding 的统一要求

不应包含：

- 某个行业专属对象定义
- 某个行业专属 artifact 字段
- 某个行业专属评分标准

## 2. Vertical Kernel Appendix

由 `VerticalKernelManifest` 编译而来。

可包含：

- domain entities 摘要
- task family 摘要
- artifact requirements
- domain risk policy
- evaluation rubric
- capability provenance 提示

它的作用是把 kernel 中与当前任务相关的部分投影给模型，而不是把整份 kernel 原样塞进去。

## 3. Task Prompt

由当前 turn/session/run 动态编译而来。

可包含：

- 当前用户目标
- 当前 task family
- 当前 session profile
- 当前 capability binding
- 当前 artifact target
- 当前 approval constraints
- 当前输出格式要求

## Compiler Inputs

编译 prompt 时，至少应消费下面对象：

- `VerticalKernelManifest`
- `SessionProfile`
- `SessionManifest`
- `TurnEnvelope`
- `CapabilityBinding`
- `ArtifactTemplate`
- `PolicySnapshot`

如果这些对象不存在，而是直接从 UI 文案或随机 if/else 拼装 prompt，说明平台还没有真正进入 Vertical PROMA 实施状态。

## Compilation Pipeline

推荐使用下面顺序：

1. 解析当前 `task family`
2. 选择对应 `session profile`
3. 装配当前上下文源
4. 解析 capability binding 与 support status
5. 注入 artifact target 与 evaluation rules
6. 注入 approval / failure / escalation constraints
7. 生成 `shared shell prompt`
8. 生成 `vertical kernel appendix`
9. 生成 `task prompt`
10. 输出 compiled prompt bundle

## Compiled Prompt Bundle

建议统一产出结构：

```js
const CompiledPromptBundle = {
  bundleId: '<bundle-id>',
  sessionId: '<session-id>',
  turnId: '<turn-id>',
  taskFamily: '<task-family-id>',
  promptLayers: {
    sharedShell: '<compiled-text-or-structured-block>',
    verticalAppendix: '<compiled-text-or-structured-block>',
    taskPrompt: '<compiled-text-or-structured-block>'
  },
  sourceRefs: {
    kernelRef: '<kernel-ref>',
    sessionProfileRef: '<profile-ref>',
    policySnapshotRef: '<policy-ref>',
    capabilityBindingRefs: ['<binding-ref>']
  },
  invalidationKeys: ['<cache-key>']
}
```

## What Must Never Live Only In Prompt

下面这些内容可以被 prompt 引用，但不能只存在于 prompt：

- task family 定义
- artifact schema
- approval policy
- capability provenance
- support status
- runtime kind
- evaluation rubric
- deprecation / compatibility rule

这些必须先存在于结构化对象里，再被编译进 prompt。

## Prompt Size Control

为了让跨业务移植可持续，prompt compilation 必须支持裁剪，而不是越堆越大。

最小裁剪原则：

- 只注入当前 task family 相关的 domain entities
- 只注入当前 session 可见的 capabilities
- 只注入当前 artifact target 所需的规则
- 不把完整历史原样复制进 prompt
- 不把 planned / rejected capabilities 写成当前可用能力

## Prompt And Runtime Consistency

编译器必须保证 prompt 中的执行承诺不超出真实 runtime。

例如：

- 如果 capability 是 `partial`，prompt 不能写成“你可以稳定执行”
- 如果 runtime 不支持 resume，prompt 不能要求自动恢复
- 如果 artifact publish 需要审批，prompt 不能暗示可直接发布

## Output Styles

prompt compilation 最好支持两种输出：

### Structured Prompt Input

适用于内部 runtime 或可消费 JSON/block 的引擎。

### Flattened Prompt Text

适用于只接受单段文本的 provider。

无论哪种形式，来源对象必须一致。

## Recommended Sections

编译后的 prompt 层建议稳定保留下列区块：

- role and runtime boundary
- current mission
- visible domain objects
- allowed capabilities
- required artifact behavior
- approval / risk constraints
- output contract

## Acceptance

一个平台只有满足下面条件，才算 prompt compilation 合格：

1. prompt 由 kernel/session/capability/policy 结构化生成
2. shared shell 与 vertical appendix 明确分层
3. task prompt 只承载当前任务差异
4. invalidation rule 明确
5. prompt 不夸大 runtime 能力

## Common Failure Modes

- 用一段超级长 prompt 代替 kernel manifest
- UI 改了名字，prompt 却还在使用旧能力/旧 artifact 语义
- 把 capability registry 没有的东西偷偷写进 prompt
- 只为某个 provider 手工调 prompt，而不保留结构化来源
