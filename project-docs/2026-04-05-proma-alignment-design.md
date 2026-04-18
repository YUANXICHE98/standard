# Proma Alignment Design

**Goal:** 让 ScienceForge 不是“参考过一次 Proma”，而是形成一套长期可维护的对齐机制，持续复用上游在过程展示和壳层组织上的优点，同时保持科研工作流核心完全由本地控制。

## 1. 设计判断

这次设计不追求“把 ScienceForge 做成 Proma”，而是把系统拆成两层：

- 上层是可复用的交互壳层
  负责能力分层、过程展示、项目内对话的组织方式、失败后的可理解收尾。
- 下层是 ScienceForge 本地科研内核
  负责 Sibyl Skills、研究记忆、项目摘要、实验运行、项目级文件与产物语义。

真正要对齐 Proma 的，只是上层壳层里的“人怎么理解系统正在干什么”。真正不能跟着上游走的，是科研任务语义、项目状态模型、研究产物沉淀方式。

所以后续所有改动都必须先回答一个问题：这次改动属于“壳层复用”还是“科研内核”。只有前者才进入 Proma 对齐通道。

## 2. 边界模型

系统定义四个对齐桶，后续所有对上游的判断都放进这四类：

- `直接复用`
  适用于过程流可见性、项目壳层组织、能力分组这类通用交互模式。
- `需要适配后复用`
  适用于能力选择器、项目概览卡片、对话 timeline 这种结构可借用但语义必须本地化的部分。
- `明确不复用`
  适用于调试信息裸露、和科研无关的产品路径、会污染项目语义的上游实现。
- `ScienceForge 本地特化`
  适用于 Sibyl research pipeline、项目记忆、项目摘要压缩、实验运行与 artifact 体系。

这个边界不是文档装饰，而是后续代码里的第一层配置源。能力 registry、过程 phase、上游 watchlist 都必须引用同一份对齐定义。

## 3. 核心模块

建议新增两个核心模块，加一个已有模块增强：

- `src/lib/proma-alignment.js`
  作为全仓唯一的“对齐契约”。
  它定义每个 area 的 `decision`、`reason`、`appliesTo`、`origin`。
- `src/lib/project-run-phases.js`
  作为过程语义层。
  它只负责把底层 event 归一化成有限 phase，不负责具体 UI 文字。
- `src/renderer/capability-registry.js`
  从现在的纯分组元数据，升级为“能力来源 + 对齐状态 + 分组”的组合 registry。

这三个模块会把当前散在 `server.js` 和 `src/renderer/app.js` 里的硬编码判断抽出来。这样后面要改一句文案，不需要顺手改乱一整条执行链。

## 4. 数据契约

### 4.1 Capability entry

每个能力项都补齐以下字段：

```js
{
  kind: 'skills' | 'mcps',
  name: 'sibyl-literature',
  title: '文献调研',
  category: 'research',
  origin: 'proma-inspired' | 'scienceforge-native' | 'shared-system',
  alignmentDecision: 'adopt' | 'adapt' | 'local-only' | 'reject',
  rationale: '...'
}
```

这意味着能力选择器不再只是“有没有这个能力”，而是同时能回答：

- 它属于哪一层
- 它为什么在这里
- 它和 Proma 的关系是什么

### 4.2 Run event

后端 append 的 run event 保留现有 `type`，但增加一个稳定字段：

```js
{
  type: 'skill_started',
  phase: 'skill_prepare'
}
```

这里的 `phase` 才是面向产品设计的正式语义。`type` 继续用于调试和状态机，`phase` 用于用户能否看懂过程。

### 4.3 Project summary block

项目概览继续维持三行制：

- `当前判断`
- `当前阶段`
- `下一步`

但它的来源要明确限制在项目级记忆与稳定 artifact，不允许直接吃最近一轮 chat-response。这样它才能继续扮演“项目主线”，而不是“最近一轮对话的回声”。

## 5. 过程流设计

当前最大问题不是没有事件，而是事件和用户理解层混在一起。后续过程流分两层：

- 内层 phase
  `context_build -> skill_prepare -> external_lookup -> result_merge -> fallback_finalize -> completed`
- 外层展示 copy
  例如：
  - `先让 @sibyl-literature 看这轮任务`
  - `开始调用 /tavily 查真实结果`
  - `有一段过程没完整结束，先基于已拿到的信息继续`

这样做有两个好处：

- 后端状态可以稳定演进，不需要每次同步改文案。
- 前端文案可以单独优化，不会影响编排正确性。

也就是说，未来如果要继续吸收 Proma 的过程表达，主要改的是外层 copy 和分段方式，而不是去碰底层 run 逻辑。

## 6. 失败与收尾

这次设计把“Skill 超时后仍然 running”定义为架构级错误，不再视为普通 bug。

原则是：

- 任何进入 fallback 的分支，都必须走统一 finalize helper。
- finalize helper 负责三件事：
  - 保存最终 artifact
  - 追加 `step_completed` 或明确的 terminal step
  - 追加且只追加一次 `run_finished`

这样系统可以允许中间能力失败，但不能允许整轮 run 失去终点。

对用户来说，这意味着看到失败提示时，也一定能看到一轮任务如何安全结束，而不是卡在半空。

## 7. 上游复用机制

为了真正做到“随着 GitHub 上的 Proma 更新去复用别人的优点”，需要一条固定 review 流，而不是临时比差异。

建议新增一份 `proma-watchlist`，每条关注项记录：

- 关注 area
- 来源
- 当前判断
- owner
- 最近一次 review 时间

review 时只做三种判断：

- `直接复用`
- `需要适配`
- `明确忽略`

然后只为被接受的 area 开新的 ScienceForge 任务。这样可以避免“看到上游改了很多，于是本地跟着乱改”。

## 8. 验证策略

验证不再只做“能不能点通”，而是覆盖这次设计真正关心的 4 件事：

- 能力选择器是否能看出分层和来源
- 过程流是否是人话，而不是编排器日志
- Skill 超时后是否一定终态收尾
- 项目概览是否仍保持项目级，不被最近对话污染

最少需要两条回归：

- 正常路径：`纯 MCP / 正常完成`
- 降级路径：`Skill + MCP / Skill 超时但整轮完成`

## 9. 实施顺序

推荐实施顺序如下：

1. 先做对齐契约
2. 再做过程 phase 抽象
3. 再做 finalize helper
4. 再把 capability registry 接到对齐契约
5. 最后补上游 review 和回归测试

这个顺序的原因很直接：

- 先定边界，否则后面所有改动都只是局部修补
- 先稳住 phase 和收尾，否则 UI 继续优化也只是粉饰不稳定状态机
- 最后再扩展 UI 呈现和 review 机制，才不会建立在摇晃的底座上

## 10. 非目标

这轮不做这些事：

- 不把 ScienceForge 的研究内核改写成 Proma 的抽象
- 不追求一次性同步上游全部交互
- 不重做整套前端视觉
- 不扩展新的研究 workflow 语义

这轮只解决一个核心问题：让 ScienceForge 形成“壳层可借力、内核不失控”的长期演进结构。
