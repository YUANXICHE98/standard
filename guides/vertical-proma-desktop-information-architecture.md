# Vertical PROMA Desktop Information Architecture

## Goal

这份文档把 `Vertical PROMA` 桌面端 UI 从“功能列表”推进到“信息架构”层。

重点不是界面长什么样，而是：

- 用户在桌面端应先看到哪些层级
- 哪些对象应作为一级导航，哪些只能作为详情对象
- 如何避免整套产品退化成一个只有聊天记录的大面板

## Core Rule

桌面端信息架构必须围绕平台对象组织，而不是围绕单一聊天流组织。

但这句话不能被误读成“做成对象管理后台”。

默认桌面端产物必须是 `session-centric workspace`，而不是 `dashboard-centric admin console`。

禁止把以下形态作为默认主界面：

- 首页统计卡片墙
- 按 `sessions / runs / events / approvals` 平铺的一组后台列表页
- 把真实工作区降级成二级页面

对象模型是底层组织原则，不是首页视觉形式。

最少要让用户始终能回答 4 个问题：

1. 我现在在哪个 workspace / project 里
2. 我当前正在看的 session / task 是什么
3. 这次运行产生了哪些 artifact / approval / capability 变化
4. 当前系统状态到底是运行中、阻塞中、可恢复，还是已经终结

## IA Layers

建议采用 4 层信息架构：

### 1. Workspace Layer

回答全局上下文问题。

典型对象：

- workspace
- project
- package
- recent sessions

### 2. Session Layer

回答“当前工作主线”问题。

典型对象：

- active session
- branched session
- handed-off session
- session runtime profile

### 3. Turn / Run Layer

回答“当前执行过程”问题。

典型对象：

- current turn
- turn history
- run timeline
- blocked / failed / completed 状态

### 4. Object Detail Layer

回答“某个重要对象的细节”问题。

典型对象：

- artifact
- approval
- capability
- trace
- error

## Primary Navigation Model

桌面端主导航建议固定为 5 个一级对象域：

1. `workspace`
2. `sessions`
3. `artifacts`
4. `approvals`
5. `capabilities`

`trace` 与 `runtime truth` 更适合嵌入 `sessions`、`artifacts`、`capabilities` 的 detail surface，而不是默认一级导航。

这 5 个对象域是平台 IA 的 canonical domain，不等于必须做成 5 个并列后台页面。

对面向真实工作的 vertical 产品，默认映射规则应为：

- `sessions` 作为主入口，直接落到工作台
- `artifacts`、`approvals`、`capabilities` 作为次入口或 inspect/interrupt surface
- `workspace` 用于切换上下文，而不是占据中心主画布

如果某个业务 vertical 已有更贴近使用心智的一级对象，例如“因子库”“策略库”“案例库”“实验集”“患者队列”，允许它们覆盖通用对象名出现在左栏主导航，但必须仍能回指 canonical object domain。

## Main Workspace Layout

推荐桌面端使用三栏或二栏半结构：

### Left Rail

- workspace/project selector
- session list
- quick filters
- vertical-specific working assets，例如因子库、策略库、案例库、资料库

### Center Work Area

- turn composer
- run timeline
- artifact result area
- blocked / running / completed state feedback
- 持续接收 agent 返回信息的主结果画布

### Right Inspect Panel

- approval detail
- artifact metadata
- capability provenance
- error envelope
- trace excerpt
- provider / model / agent 配置入口

规则：

- 左栏回答“去哪”
- 中栏回答“现在在干什么”，并承担主要人机交互
- 右栏回答“这个对象到底是什么”

补充规则：

- 底部输入区应属于 center work area 的一部分，而不是被隐藏到单独页面
- 如果存在 provider / model / tool policy 配置，应在右上角或右侧 inspect 中随时可达
- 关键配置未完成时，默认主界面应先落在 configuration gate，而不是假装可用的 session workspace
- `runs / events / recovery / security / compatibility` 默认属于当前 session 的上下文面板，不应先做成一级主工作页面
- `dashboard` 只能作为运维或平台总览副入口，不得作为默认首页

## Session-Centric Entry Rule

桌面端默认入口应优先落到 `session`，而不是“新建聊天”。

但这条规则有一个前提：

- 关键配置已经完成
- 用户知道当前 session 将使用什么 provider / model / knowledge / runtime policy
- 这些配置之后仍然可回看

如果前提不成立，默认入口应先落到 `configuration gate`。

首页至少应支持：

- 最近 session
- pinned session
- blocked session
- resumable session

如果 vertical 存在明确的工作对象层，例如“当前研究会话”“当前策略会话”“当前案例会话”，默认入口也应先落到该会话工作台，而不是落到平台总览。

## Artifact-Centric Secondary Entry

artifact 应是最强的次入口。

因此 artifact 入口至少要支持：

- 按 artifact type 查看
- 按 lifecycle state 查看
- 按 session / run 追溯来源

## Approval-Centric Interrupt Model

approval 不应只是一个角落通知。

它应作为全局中断对象被建模：

- 有全局 pending count
- 有一键跳转 detail
- 在相关 session / run 上显示 blocked 标记

## Capability Discoverability Model

capability 页的目标不是“展示工具市场”，而是：

- 让用户知道哪些能力真实可用
- 让用户知道哪些能力只是 `partial` 或 `planned`
- 让用户知道能力来自 shared shell 还是 vertical kernel

## Timeline Placement Rule

timeline 不应独立漂浮。

建议：

- session detail 中放主 timeline
- artifact detail 中放 artifact-specific timeline
- approval detail 中放 approval decision timeline

## Empty State Rule

至少要覆盖：

- no session
- no artifact
- no approval
- no visible capability
- no matching result

每种 empty state 都应说明：

- 当前为什么为空
- 用户下一步能做什么
- 这是不是错误

## Responsive Compression Rule

桌面端缩窄时，优先压缩 detail，不优先压缩 hierarchy。

可以先收右侧 inspect panel，但不要先把 workspace / session 层级打平。

补充约束：

- 所有主工作区都必须跟随当前窗口和容器边界变化
- 不能只让外框变化、内层内容还保留旧尺寸
- 中心线程、右侧 inspect、底部输入区必须共享同一套响应式断点和边界规则
- 放大后应扩展可用空间，缩小后应优先折叠次要面板，而不是让内容溢出或遮挡

## Acceptance

只有当下面几件事都成立时，才算桌面端 IA 合格：

1. 用户能始终定位 workspace / session / object 三层上下文
2. session 是主入口而不是单纯聊天入口
3. artifact 和 approval 都有独立可发现入口
4. capability 能以真实性状态被检索，而不只是名字列表
5. timeline 被嵌入对象关系，而不是漂浮日志
6. 默认首页不是统计后台，而是可直接开工的 session workspace
7. 用户能在一个连续工作台中完成“查看上下文 -> 发起输入 -> 接收结果 -> 检查中断/产物”
