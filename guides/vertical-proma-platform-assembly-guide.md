# Vertical PROMA Platform Assembly Guide

## Goal

这份文档专门回答一个落地问题：

如果未来用户的操作形式是：

- 选一些 `Skill`
- 选一些 `MCP`
- 选一些 `Resources / Memory / Templates`
- 选一些 provider / model / engine 绑定

那系统如何把这些输入真正组装成一个可用的业务平台，而不是拼出一个看起来热闹、其实没有真相源的工具集合。

这份文档不是讲 UI 拖拽，而是讲“拖完之后后台到底要编译出什么”。

## Core Rule

不能直接把：

`Skill + MCP + Resource -> UI`

当成平台生成。

正确路径必须是：

`Selected Inputs -> Vertical Kernel Compilation -> Runtime Compilation -> Presentation Compilation -> Product Output`

白话版：

先把用户选的东西编译成“业务内核”，再让内核决定运行时，再让运行时决定工作台长什么样。

## The Five Layers

建议把平台装配过程稳定拆成 5 层。

### 1. Input Layer

用户显式选择或系统自动带入的输入。

包括：

- `Skills`
- `MCP servers`
- `Resources`
- `Memory packs`
- `Templates`
- `Provider / Model / Engine bindings`
- `Policies`

这一层的本质是“候选材料”。

它还不是平台。

### 2. Kernel Compilation Layer

把输入材料编译成真正的业务内核。

这层必须产出：

- `boundary map`
- `vertical kernel manifest`
- `task families`
- `artifact schema`
- `policy profile`

这一层解决的问题是：

- 这个业务平台到底服务谁
- 这个业务平台要完成哪些任务
- 这个业务平台会产出什么
- 这个业务平台有哪些风险

### 3. Runtime Compilation Layer

把业务内核翻译成运行时决策。

这层必须产出：

- `capability provenance map`
- `runtime support matrix`
- `approval thresholds`
- `agent / chat split`
- `engine routing rules`

这一层解决的问题是：

- 哪些能力真的可执行
- 哪些能力只是部分可执行
- 哪些任务应该交给 chat
- 哪些任务应该交给 agent
- 哪些动作要审批
- 哪些引擎负责哪类工作

### 4. Presentation Compilation Layer

把内核和运行时翻译成前端工作台和产品表达。

这层必须产出：

- `workspace preset`
- `presentation profile`
- `navigation profile`
- `result surface profile`
- `inspection surface profile`

这一层解决的问题是：

- 左边放什么
- 中间主工作区放什么
- 右边 inspect 放什么
- 什么对象上浮成主导航
- 什么对象只在上下文中出现

### 5. Product Output Layer

最终生成给用户实际使用的产物。

至少有 4 种标准输出形态：

- `workspace`
- `agent pack`
- `solution pack`
- `vertical platform`

## The Inputs: What Users Actually Select

从产品视角看，未来用户看到的很可能不是“写 kernel manifest”，而是“勾选、拖选、配置”。

这没问题。

但要先明确，用户每一类选择本质上在选什么。

### Skill

用户在选：

- 做事方法
- 标准流程
- 经验化操作模式
- 某类任务的高层语义

Skill 最适合承载：

- SOP
- task family hints
- artifact hints
- domain best practices

Skill 不应该单独决定：

- 最终产品导航
- 最终状态机
- 最终风险边界

### MCP

用户在选：

- 能力接入口
- 外部系统绑定
- 特定执行通道

MCP 最适合承载：

- external tool access
- engine bindings
- business system connectors

MCP 不应该单独决定：

- 产品是什么
- 任务是什么
- 结果怎么展示

## Skill + MCP Composition Rule

这里必须补一条系统级总规则：

- `Skill` 决定任务语义、做事方法、默认验收口径
- `MCP` 决定执行通道、数据接入、外部系统绑定
- `Platform Compiler` 决定它们如何被编译成真实可用的平台

也就是说：

不是 `Skill` 自己长出页面，
也不是 `MCP` 自己定义产品，
而是平台装配器把两者编译成：

- 业务任务族
- 运行时支持矩阵
- 用户工作台
- 验真与测试模板

白话版：

`Skill` 更像“这件事应该怎么做”，
`MCP` 更像“这件事能通过什么接入口去做”，
平台才是“把这件事做成用户能真的用的系统”。

### Default Exposure Policy

默认不应该让终端用户直接选 MCP。

推荐分 3 种模式：

#### 1. End-User Mode

- 用户只看到业务动作、业务对象、结果入口
- `MCP` 默认隐藏
- 只暴露“已连接模型 / 已连接数据 / 已连接检索 / 已连接交易通道”这类可理解描述

适合：

- 正式业务平台
- 日常使用工作台

#### 2. Advanced / Debug Mode

- 用户仍从 `Skill` 或业务动作进入
- 但可以展开看当前绑定了哪些 `MCP`
- 可以看 supportStatus、provider、日志、trace

适合：

- 平台调试
- 交付排障
- 能力验真

#### 3. Builder Mode

- 平台构建者可以显式选择 `Skill + MCP + Resource + Memory`
- 但输出必须经过 kernel / runtime / presentation 编译链
- 禁止“拖完直接生成一堆后台页”

适合：

- Vertical 平台装配
- 方案定制
- 行业模板编译

### Anti-Fraud Rule

平台装配器必须防止下面这种最危险的假接通：

- agent 自己用隐藏能力把问题做完
- UI 只是把结果显示出来
- 平台却被误判成“已经具备该能力”

所以任何一个可宣称“已接通”的业务能力，都必须能回答：

1. 这个结果由哪个 `Skill` 语义驱动
2. 这个结果通过哪个 `MCP / provider / runtime` 执行
3. 这个结果对应哪条真实日志、事件或 trace
4. 用户在页面上看到了什么可解释变化

只要其中任意一条答不上来，就不能算平台能力，只能算一次 agent 代做。

### Resource / Template

用户在选：

- 参考资料
- 模板
- 行业素材
- 知识输入

它们最适合影响：

- prompt compilation
- artifact formatting
- workflow default inputs

### Memory

用户在选：

- 历史经验
- 组织偏好
- 过往项目上下文

它们最适合影响：

- planning
- risk awareness
- reuse recommendations
- project acceleration

### Provider / Model / Engine Binding

用户在选：

- 真正的执行底层
- 不同任务的计算与服务承载方式

它们影响：

- runtime support
- performance / cost
- tool availability
- latency / reliability

## The First Hard Step: Boundary Compilation

用户即使只是在“拖几个 Skill 和 MCP”，系统也必须立刻做第一轮边界判断。

这一步回答：

- 哪些是 shared shell
- 哪些是 vertical kernel
- 哪些只是 integration
- 哪些只是 presentation customization

这是第一道防线。

没有它，后面最容易出现 4 种坏事：

1. Skill 里藏平台真相
2. MCP 里藏产品定义
3. UI 配置反向定义 runtime
4. prompt 偷偷承担业务内核

所以平台装配器第一步不是画页面，而是画边界。

## The Second Hard Step: Kernel Compilation

真正的平台不是“接了哪些能力”，而是“在某个业务里，到底要完成什么工作”。

因此装配器必须把用户选择编译成 `vertical kernel manifest`。

至少要落出这些字段：

- `mission`
- `users`
- `entities`
- `task families`
- `artifacts`
- `capabilities`
- `policies`
- `evaluation`

白话版：

如果系统不能回答“这个平台为谁服务、干什么、产出什么、什么算做好”，那它就还不是平台，只是拼出来的一堆能力。

## The Third Hard Step: Runtime Compilation

这一步最容易被省略，但其实最关键。

因为真正决定用户体验的，不只是“有什么能力”，而是：

- 哪些能力今天真的能跑
- 哪些只能跑一半
- 哪些任务应该让 agent 执行
- 哪些任务只能先聊天辅助
- 哪些动作必须审批

因此必须产出：

### capability provenance map

回答：

- 这个能力来自哪里
- 现在是 `real / partial / planned`
- 依赖哪些引擎、MCP、provider

### runtime support matrix

回答：

- 某类任务由谁执行
- 在什么环境下执行
- 有哪些前提条件
- 支持度如何

### approval / risk profile

回答：

- 哪些动作默认放行
- 哪些动作需要审批
- 哪些动作要人工接管

如果这一步没有正式产物，后续 UI 很容易撒谎。

## The Fourth Hard Step: Presentation Compilation

很多人一想到“生成平台”，马上想到的是页面。

但页面不应该直接从 Skill/MCP 生长出来，而应该从 kernel 和 runtime 一起编译出来。

这一步至少要回答：

- 默认主入口是 `session workspace` 还是 `workspace home`
- 左栏除了 session 还要不要出现业务对象库
- 业务对象库是“因子库 / 策略库 / 案例库”还是别的
- 中间主结果区是偏文本、偏图表、偏流程还是偏表格
- provider / model / agent 配置放哪里
- approval / recovery / events 是主页面还是上下文面板

白话版：

不是“用户选了因子 Skill，所以页面上直接多一个菜单”，而是“系统先知道这个 vertical 的核心工作对象是什么，再决定左栏是否应该出现因子库”。

## The Four Standard Output Forms

装配器的输出不该只有一种。

不同阶段、不同用户角色、不同交付目标，对应不同强度的输出形态。

### Output 1: Workspace

最轻。

产物包括：

- workspace preset
- default session template
- default capability set
- navigation profile
- simulation test stub

适合：

- 快速验证一个垂直方向
- 内部探索
- 轻量交付

### Output 2: Agent Pack

中等强度。

产物包括：

- vertical kernel manifest
- agent profile
- capability provenance map
- runtime matrix
- policy profile
- evaluation rubric

适合：

- 一个明确职责的业务 agent
- 行业 SOP agent
- 可复制的专项 agent 包

### Output 3: Solution Pack

更重。

产物包括：

- workspace preset
- agent pack
- engine binding preset
- resource bundle
- workflow templates
- delivery artifact templates
- onboarding notes

适合：

- 面向客户快速交付
- 售前和 PoC
- 方案级复用

### Output 4: Vertical Platform

最完整。

产物包括：

- business navigation
- session-centric workbench
- domain object library
- approval / recovery / evaluation surfaces
- engine routing profile
- acceptance test plan
- simulation test templates

适合：

- 长期运营的平台
- 多角色协同产品
- 多对象、多流程场景

## A Practical Assembly Pipeline

如果未来真要做“选中以后自动生成”，我建议流水线按下面顺序实现。

### Step 1. Collect Inputs

收集用户选择：

- selected skills
- selected mcps
- selected resources
- selected memory packs
- selected templates
- selected providers / models / engines

### Step 2. Normalize Inputs

先把输入归一化，不要直接拿原始描述往下传。

例如：

- Skill 转成结构化 capability hints
- MCP 转成 execution binding descriptors
- resource 转成 knowledge descriptors
- memory 转成 reuse context descriptors

### Step 3. Compile Boundary

生成：

- boundary map

判断：

- 哪些输入只是共享壳层能力
- 哪些输入真的构成业务内核
- 哪些只是 UI 和文案层修饰

### Step 4. Compile Kernel

生成：

- vertical kernel manifest

判断：

- 用户是谁
- 任务是什么
- 产物是什么
- 风险是什么

### Step 5. Compile Runtime

生成：

- capability provenance map
- runtime support matrix
- approval thresholds
- engine routing profile

### Step 6. Compile Presentation

生成：

- workspace preset
- presentation profile
- navigation profile

### Step 7. Generate Product Outputs

根据目标强度生成：

- workspace
- agent pack
- solution pack
- vertical platform

### Step 8. Generate Validation Assets

自动补齐：

- acceptance checklist
- simulation test plan
- Playwright + log validation template
- persona-driven task library
- runtime provenance report

这一步不能省。

因为如果平台生成了，却没有对应的真实服务验收模板，后面很快就会回到“做一页页面截图就算完成”的老路。

补充要求：

- 生成的测试资产必须先定义用户画像与任务族
- 测试问题必须从画像和任务目标出发，不得由模型临时随意发挥
- 每个关键动作都必须要求“截图有变化 + 日志有变化 + 两边说的是同一件事”
- 如果页面输出不变、只有日志在跑，或者日志没变化、页面却冒出答案，都应优先判异常

## Different Users, Different Entry Points

同一套装配器，不同角色看到的入口最好不一样。

### 1. 产品 / 业务负责人

他们最适合的入口：

- 选择行业模板
- 选择目标用户
- 选择核心任务
- 选择交付形态

他们不该一上来就看：

- MCP schema
- engine bindings
- event contract

### 2. 平台管理员 / 架构师

他们最适合的入口：

- 选 shared shell 版本
- 选 engine binding
- 配 capability provenance
- 配 approval policy
- 看 runtime support matrix

### 3. 业务专家

他们最适合的入口：

- 选 Skills
- 选 Resources
- 选行业模板
- 补任务族和产物定义

### 4. 前端 / 产品实现者

他们最适合的入口：

- 看 workspace preset
- 看 navigation profile
- 看 presentation profile
- 看 simulation test plan

他们不应该直接拿 Skill 列表生页面。

更不应该拿 `MCP` 名称直接做底部状态栏文案。

例如：

- `已连接 Session`

这类文案默认不成立，因为它描述的是内部运行时对象，不是用户能理解的业务连接状态。

应优先表达成：

- 已连接模型
- 已连接行情数据
- 已连接知识检索
- 已连接交易执行
- 已连接工作区

## What Must Never Be Generated Directly

下面这些东西不能直接从用户的勾选项“一步生成”，必须经过中间编译层：

- 最终导航结构
- 最终状态机
- 最终审批策略
- `real / partial / planned`
- 最终 artifact lifecycle
- 最终评估标准

原因很简单：

这些已经属于平台真相，而不是输入材料本身。

## The Most Common Failure Modes

### Failure 1: Tool Market Illusion

表面上选了很多 Skill 和 MCP，最后只是生成了一个“能力市场”。

问题是：

- 看起来能做很多
- 但不知道具体为谁服务
- 不知道什么算完成

### Failure 2: Prompt Blob Illusion

把所有输入直接拼成一个大 prompt。

问题是：

- 短期能跑
- 长期不可维护
- 无法证明边界

### Failure 3: Admin Console Illusion

从输入直接拼出一堆后台页：

- sessions
- runs
- events
- approvals

问题是：

- 看起来像平台
- 实际不是工作台

### Failure 4: Engine-Equals-Product Illusion

误以为“接上 Dify / RagFlow / Neo4j”就等于产品完成。

问题是：

- 引擎只是能力底层
- 不是业务平台本身

### Failure 5: Agent Did It Off-Platform

误把“模型自己做掉了任务”当成“平台能力已经接通”。

问题是：

- 真正的平台调用链没被验证
- 用户以为自己测的是产品，实际测的是模型外援
- 一旦换环境、换 provider、换客户数据就暴露

这是 Vertical 项目里必须优先防的系统性误判。

## Recommended Default Strategy

如果要尽快开始做，我建议默认策略如下：

1. 第一阶段只支持生成 `workspace` 和 `agent pack`
2. 第二阶段再支持 `solution pack`
3. 第三阶段再支持 `vertical platform`

这样做的原因是：

- `workspace` 和 `agent pack` 足够验证编译链对不对
- 一开始就做完整平台生成器，复杂度太高
- 先把 kernel compilation 和 runtime compilation 做稳，前端才不会继续长歪

## White-Box Summary

如果一定要用一句最白的话总结这份文档，可以这样说：

未来用户可以通过选 `Skill / MCP / 资源 / 记忆 / 引擎` 来快速搭平台，
但系统内部绝不能直接把这些勾选项拼成页面或 prompt，
而必须先把它们编译成正式的业务内核和运行时规则，
最后再生成工作台、agent 包或完整平台。

而且这个生成过程还必须自带防呆：

- 不让 `MCP` 直接暴露成面向终端用户的主交互
- 不让隐藏 agent 能力冒充平台已接通能力
- 不让没有日志与页面双证据的结果通过验收

## Next Documents

这份文档之后，最值得继续写的是：

1. `vertical-proma-workspace-preset-standard.md`
2. `vertical-proma-agent-pack-standard.md`
3. `vertical-proma-solution-pack-standard.md`
4. `vertical-proma-platform-output-standard.md`
