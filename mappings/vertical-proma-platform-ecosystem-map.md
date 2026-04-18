# Vertical PROMA Platform Ecosystem Map

## Goal

这份文档回答一个越来越关键的问题：

当我们手里同时有 `PROMA`、`OpenViking`、`MCP`、`Dify`、`RagFlow`、`Neo4j`、各种 `Skill` 和各种业务资源时，到底谁是什么、谁放哪一层、最后怎么组合成真正可用的业务平台。

这份文档尽量用白话来讲，不假设读者已经接受某一种架构立场。

它主要解决 4 个混淆：

1. 什么叫“生态”
2. 什么叫“基座”
3. `Skill / MCP / Memory / Engine` 到底算输入、能力还是平台
4. 从“拖选一堆能力”到“生成一个业务平台”，中间到底发生了什么

## One Sentence Summary

`AInHub Station` 不是某一个生态本身，而是一种把多个生态装配成业务平台的产品形态。

更具体一点：

- `PROMA` 更像工作台生态和运行时基座
- `OpenViking` 更像共享知识与经验生态
- `MCP` 更像通用连接生态
- `Dify / RagFlow / Neo4j / 项目系统` 更像执行引擎生态
- `Vertical PROMA` 更像装配规范和编译规则

## First: What Is An Ecosystem

“生态”不是一个仓库，也不是一个页面。

这里说的生态，指的是一整套你可以持续从中吸收能力、跟随更新、复用资产、接入组件的来源。

例如：

- `PROMA` 是一种生态
- `OpenViking` 是一种生态
- `MCP` 是一种生态
- `Dify / RagFlow / Neo4j` 也可以合起来看成一组引擎生态

生态的特点是：

- 它会持续变化
- 它不是只服务你一个项目
- 你可以从它那里拿到“可复用能力”

## Second: What Is A Base

“基座”不是“最厉害的那个生态”，而是“你自己的主承载层”。

基座必须回答这些问题：

- 工作台怎么跑
- session / turn / run / artifact / approval / trace 怎么管理
- agent 怎么执行、暂停、恢复、重试
- UI 怎么组织
- 最终业务平台靠什么被组装出来

一个系统可以连接很多生态，但最好只有一个主基座，或者最多一个上层基座加一个下层基座。

如果基座太多，系统就会散：

- 一部分真相在这里
- 一部分真相在那里
- 出问题时没人说得清谁是准的

## Third: What Each Piece Most Naturally Is

下面是最自然、最不容易打架的一种划分。

### 1. PROMA

最适合被理解为：

- 工作台生态
- 运行时基座
- shared shell 的主要来源

它最像“一个能跑起来的本地 AI 工作台底盘”。

它天然适合承载：

- provider / channel
- chat runtime
- agent runtime
- session / turn
- artifact / approval / trace / recovery
- 桌面端或工作台 UI 骨架

白话版：

`PROMA` 更像“这台车的底盘、驾驶舱和仪表盘”。

### 2. OpenViking

最适合被理解为：

- 共享知识生态
- 共享经验生态
- 团队共享脑

它最像“团队做过什么、怎么做的、有哪些标准做法、有哪些模板”的承载层。

它天然适合承载：

- `Memory`
- `Resources`
- `Skills`
- 经验记录
- 模板和参考资料
- 三层精度加载

白话版：

`OpenViking` 更像“团队的大脑和资料馆”。

### 3. MCP

最适合被理解为：

- 通用连接生态
- 能力接入协议
- integration 总线

它不应该被当作“平台本身”，而应该被当作“平台怎么接外部世界”。

它天然适合承载：

- 引擎连接
- 工具调用
- 外部系统接入
- 统一能力暴露方式

白话版：

`MCP` 更像“万能插座和标准接口”。

### 4. Dify / RagFlow / Neo4j / 项目系统

最适合被理解为：

- 可插拔引擎生态
- 专用能力端点

它们本身不是你的主工作台，也不是你的产品壳。

它们更像：

- `Dify` 负责 workflow 和应用编排
- `RagFlow` 负责文档理解和检索
- `Neo4j` 负责图谱和复杂关系查询
- 项目系统负责进度、任务、状态同步

白话版：

这些更像“发动机组”和“外接设备”。

## Fourth: Where Vertical PROMA Sits

`Vertical PROMA` 不应该和上面这些生态抢位置。

它最适合扮演的是：

- 装配规范
- 编译规则
- 平台生成规则

也就是说，`Vertical PROMA` 不是新的引擎，不是新的工作台，也不是新的知识库。

它做的事是：

- 规定 `shared shell` 和 `vertical kernel` 的边界
- 规定能力怎么声明 `real / partial / planned`
- 规定 prompt 怎么从 kernel 编译出来
- 规定 UI 怎么不撒谎
- 规定平台怎么验收

白话版：

`Vertical PROMA` 更像“总装工艺和装配标准”。

## The Core Chain

从“拖选 Skill 和 MCP”到“得到一个业务平台”，中间不能直接跳。

正确链路应该是：

1. 选择生态输入
2. 编译成业务内核
3. 编译成运行时决策
4. 生成工作台 / agent / 平台产物

不能直接这样：

`Skill + MCP -> UI`

更合理的是：

`Skill + MCP + Memory + Resources + Engine Bindings -> Vertical Kernel -> Runtime / Presentation -> Platform`

## Why Skill And MCP Are Not The Platform Themselves

这一点最容易误判。

你说得对，用户选中的 `Skill` 和 `MCP` 本身可能已经带有业务信息。

例如：

- 一个行业 Skill 里可能已经写了该行业任务怎么做
- 一个 MCP server 可能已经绑定了某个业务引擎
- 一个资源包里可能已经包含某类行业模板

但即便如此，它们仍然只是“平台输入”，不是“平台真相”。

原因很简单：

- 一个 Skill 可能适用于多个平台
- 一个 MCP server 可能被多个业务复用
- 一个资源包可能只覆盖知识，不覆盖执行风险
- 一个引擎绑定不等于一个完整任务体系

所以它们必须先被编译成更稳定的中间对象。

## The Middle Layer You Actually Need

如果以后真要做“拖选出来就能生成业务平台”，中间至少要有 6 个编译产物：

1. `boundary map`
2. `vertical kernel manifest`
3. `capability provenance map`
4. `runtime support matrix`
5. `workspace preset`
6. `presentation profile`

白话解释如下。

### 1. boundary map

它回答：

- 哪些东西属于 shared shell
- 哪些东西属于业务内核
- 哪些东西只是 presentation
- 哪些东西只是 integration

没有这张图，系统很快就会乱。

### 2. vertical kernel manifest

它回答：

- 这个业务平台到底服务谁
- 主要对象是什么
- 主要任务族是什么
- 主要产物是什么
- 风险和审批规则是什么

这才是“业务平台的核心说明书”。

### 3. capability provenance map

它回答：

- 某个能力来自哪里
- 来自 PROMA 壳层，还是来自业务 Skill，还是来自第三方引擎
- 它现在是 `real / partial / planned`

### 4. runtime support matrix

它回答：

- 哪些任务适合 chat
- 哪些任务适合 agent
- 哪些任务需要 workflow engine
- 哪些任务要审批
- 哪些引擎真的支持，哪些只是计划支持

### 5. workspace preset

它回答：

- 左栏有哪些导航
- 默认工作区加载哪些能力
- 哪些资源默认可见
- 哪些 provider / model / tool policy 默认启用

### 6. presentation profile

它回答：

- 这个 vertical 的工作台怎么表达
- 左侧是 session 还是案例库还是策略库
- 结果区强调文本、图表、表格还是流程
- 哪些对象上浮为主导航，哪些留在右侧 inspect

## Four Main Possibilities

下面是目前最值得认真看的 4 种对应形式。

它们都能成立，但适合的阶段和成本不一样。

### Option A: PROMA As The Main Base

定义：

- `PROMA` 做主基座
- `Vertical PROMA` 做装配规范
- `OpenViking` 作为共享 Skill / Memory / Resources 层
- `MCP` 连接 Dify / RagFlow / Neo4j / PM 等引擎

这时：

- 工作台真相在 PROMA
- 共享经验在 OpenViking
- 外部能力通过 MCP 接进来

最适合：

- 你要先做一个强本地工作台
- agent 要能本地开发、调试、跑代码
- UI 和 runtime 要非常可控

优点：

- 主体最清楚
- 运行时边界最稳
- 最符合“每人一个 Station，本地完成主要工作”的方向

风险：

- 需要围绕 PROMA 做较多壳层和装配扩展

白话版：

这是“用 PROMA 当车，再把 OpenViking 和引擎都装上去”。

### Option B: PROMA As Workbench, OpenViking As Shared Brain

定义：

- `PROMA` 做个人工作台
- `OpenViking` 做团队共享脑
- `MCP` 连接共享脑和各引擎
- `Vertical PROMA` 负责把这些东西编译成某个行业站点

这时：

- 本地交互中心在 PROMA
- 团队知识中心在 OpenViking

最适合：

- 你很看重团队经验沉淀
- Skill 和资源复用是第一优先级
- 本地 Station 和团队共享脑的关系需要被强调

优点：

- 很贴合 PPT 里的说法
- 非常容易讲“每做一个项目系统更聪明”

风险：

- 必须特别小心双中心问题
- 要严格区分谁负责执行真相，谁负责知识真相

白话版：

这是“PROMA 当工作台，OpenViking 当大脑仓库”。

### Option C: MCP-First Assembly Platform

定义：

- 先把一切都做成 MCP 接入能力
- `PROMA` 只是其中一个消费端
- `OpenViking` 也是其中一个能力来源
- 各引擎统一挂在 MCP 后面

最适合：

- 你优先想做一个能力接入平台
- 想先解决“什么都能接”

优点：

- 扩展新系统很快
- 接线能力最强

风险：

- 很容易变成“能力市场”和“接线台”
- 不容易自然长成一个好用的工作台
- 平台产品感最弱

白话版：

这是“先把插线板做好，再考虑工作台”。

通常不建议把它当唯一主路径。

### Option D: Dual-Base Model

定义：

- 上层基座：`PROMA` 工作台
- 下层基座：`OpenViking + MCP + 引擎层`
- `Vertical PROMA` 负责两层之间的装配与编译

最适合：

- 你既想保留 PROMA 的工作台价值
- 又想强调 OpenViking 和共享引擎是更长期的组织资产

优点：

- 对外表述最顺
- 既保留“个人工作台”，又保留“团队共享脑”

风险：

- 需要很清楚的边界文件
- 否则就会变成“两套基座互相抢定义权”

白话版：

这是“上面一层是驾驶舱，下面一层是共享动力系统和共享脑”。

## Which One Is Best Right Now

如果目标是尽快落地，而且不想让系统概念爆炸，我的默认建议是：

先按下面的组合理解：

- 对运行时和工作台来说，采用 `Option A`
- 对组织叙事和经验沉淀来说，采用 `Option D` 的说法

也就是：

- 内部工程实现上，把 `PROMA` 当主工作台基座
- 对外架构叙事上，把系统说成“PROMA 工作台 + OpenViking 共享脑 + MCP 引擎连接”

这样最不容易打架。

## Four Product Output Forms

即使底层生态相同，最后生成出来的产品形态也不一定相同。

至少有 4 种产物形态是合理的。

### Form 1: Workspace

最轻量。

用户选：

- Skills
- MCP servers
- 资源包
- memory 包

系统生成：

- 一个业务 workspace
- 一套默认工作区配置
- 一套导航和默认能力

适合：

- 轻量知识助手
- 行业问答助手
- 报告和方案类平台

白话版：

这是“同一个 Station 里切出不同工作区”。

### Form 2: Agent Pack

比 workspace 更重。

系统生成：

- 一个 vertical kernel manifest
- 一组 capability 定义
- 一个 agent profile
- 对应 approval / evaluation / artifact 规则

适合：

- 行业交付 agent
- 专项执行 agent
- 有明确 SOP 和产物要求的场景

白话版：

这是“生成一个有明确职责和规则的业务 agent 包”。

### Form 3: Solution Pack

再重一层。

系统生成：

- workspace preset
- agent pack
- engine bindings
- workflow templates
- delivery artifacts
- onboarding docs

适合：

- 面向客户交付的解决方案模板
- 售前打包
- 行业方案快速复制

白话版：

这是“不是只给你一个 agent，而是给你一整套能交付的解决方案包”。

### Form 4: Vertical Platform

最重。

系统生成：

- 完整业务导航
- session-centric workbench
- 业务对象库
- approval / recovery / evaluation surface
- 多引擎接入
- 完整验收方案

适合：

- 你说的“构建出符合业务的平台”
- 多对象、多角色、多流程产品

白话版：

这是“真正生成一个垂直平台，而不是只生成一个 agent”。

## Role-Based Explanation

同一套架构，对不同角色要用不同说法。

### 对老板 / 负责人怎么说

重点不是技术名词，而是：

- 这套东西是不是越做项目越聪明
- 资产是不是能积累
- 新项目是不是越来越快
- 新人是不是更快上手

适合这样讲：

- `PROMA` 提供每个人的 AI 工作台
- `OpenViking` 提供团队共享经验和标准做法
- `MCP` 让我们能不断接新引擎和新系统
- `Vertical PROMA` 让这些能力可以被装配成不同业务平台

老板最关心的，不是 `session` 或 `trace` 是什么，而是：

- 能不能复用
- 能不能提速
- 能不能沉淀壁垒

### 对产品经理怎么说

重点是：

- 我们不是从零做每个产品
- 而是在一个通用基座上装配垂直平台

产品经理最该理解的是：

- 什么是通用能力
- 什么是垂直业务差异
- Skill / MCP / 资源包如何变成一个产品
- 为什么不能直接用“拖几个工具”替代“定义业务内核”

### 对架构师怎么说

重点是边界：

- `PROMA` 负责 shared shell
- `OpenViking` 负责共享 memory / resources / skills
- `MCP` 负责 integration contract
- 引擎负责 execution substrate
- `Vertical PROMA` 负责 kernel compilation

架构师最该盯住的，是：

- 真相源在哪
- capability provenance 怎么定义
- runtime matrix 怎么编译
- presentation 不得反向定义 runtime

### 对研发怎么说

重点是：

- 哪些代码是通用壳层
- 哪些代码是业务内核
- 哪些只是接第三方
- 哪些只是 UI 表达

研发最怕的是：

- Skill 里藏业务真相
- prompt 里藏策略
- MCP server 里藏产品规则
- UI 文案偷偷决定状态机

所以研发最需要的，是中间编译产物，而不是口头架构图。

### 对交付 / 咨询 / 售前怎么说

重点是：

- 我们不是“临时做一个 demo”
- 而是在一个可复用平台上快速装配一个行业版本

他们最适合用的说法是：

- `Workspace` 适合快速验证场景
- `Agent Pack` 适合做专项能力包
- `Solution Pack` 适合做方案交付
- `Vertical Platform` 适合做长期平台建设

## Recommended Default Path

如果当前要推进落地，我建议默认采用下面的路线：

1. 把 `PROMA` 定义为工作台与运行时主基座
2. 把 `OpenViking` 定义为共享知识与经验基座
3. 把 `MCP` 定义为统一接入层
4. 把 `Dify / RagFlow / Neo4j / 项目系统` 定义为可插拔引擎层
5. 把 `Vertical PROMA` 定义为平台装配和编译规则
6. 先生成 `Workspace` 和 `Agent Pack`
7. 再向 `Solution Pack` 和 `Vertical Platform` 演进

原因很直接：

- 一开始就做“平台生成器”太重
- 先把“选择输入 -> 编译 kernel -> 生成 workspace / agent”这条链打通，后面很多东西都会自然起来

## A Simple Mental Model

如果一定要用最白话的一套比喻，可以这样记：

- `PROMA` = 驾驶舱和底盘
- `OpenViking` = 团队大脑和资料馆
- `MCP` = 标准接口和插座
- `Dify / RagFlow / Neo4j` = 外接发动机和专用设备
- `Vertical PROMA` = 总装工艺和装配标准
- `AInHub Station` = 最终给人开的那台业务车

## Non-Goals

这份文档不试图解决：

- 哪个开源项目“更厉害”
- 是否要完全照搬某个上游
- 某个具体业务 vertical 的字段定义
- 某个具体 UI 页面怎么排版

这份文档只做一件事：

把多个生态、多个基座候选、多个平台形态之间的关系讲清楚。

## Next Documents To Write

如果要继续往下收束，最值得继续补的文档有 3 份：

1. `vertical-proma-platform-assembly-guide.md`
   讲“从 Skill/MCP/Memory/Engine 到 platform”的编译过程。

2. `vertical-proma-workspace-preset-standard.md`
   讲 workspace 这一层的正式产物结构。

3. `vertical-proma-agent-pack-standard.md`
   讲 agent pack 这一层的正式产物结构。
