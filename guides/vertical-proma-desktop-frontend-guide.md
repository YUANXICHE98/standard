# Vertical PROMA Desktop Frontend Guide

## Goal

这份文档专门回答桌面端前端实现问题：

- `Vertical PROMA` 的桌面端前端到底负责什么，不负责什么
- Electron `main / preload / renderer` 应怎样分层
- 前端怎样把 runtime truth、approval、artifact、session 这些对象展示出来
- 哪些地方允许做业务化 UI 适配，哪些地方绝不能让 UI 反向定义 runtime

这份文档不替代主规范，而是把已有规范收束成一份可直接指导桌面端完善的前端入口。

配套文档：

- `guides/vertical-proma-desktop-information-architecture.md`
- `architecture/vertical-proma-renderer-view-model-contract.md`
- `guides/vertical-proma-key-screen-flows.md`

## Core Position

桌面前端不是一个“把聊天框做漂亮”的层。

但它也不是一个“把平台对象分页列出来”的后台。

它至少同时承担 5 个职责：

1. 把结构化 runtime object 显示成用户可理解的界面
2. 把状态机变化显示成稳定的过程反馈
3. 把 approval、artifact、capability、session 的真实状态暴露出来
4. 把用户操作收集成结构化输入，再交给 runtime
5. 保证 UI 文案、按钮和 badge 不会超卖底层真实能力

结论：

- renderer 是 truth 的显示层，不是 truth 的定义层
- preload / IPC 是契约桥，而不是偷偷塞业务逻辑的夹层
- main 进程或服务层才是对象生命周期和执行闭环的归属处
- 默认前端形态应是人和 agent 协作的工作台，而不是 dashboard + CRUD 页面集合

## UI Intent Recognition Rule

很多前端返工，不是因为 CSS 不会写，而是因为一开始就没真正理解用户要的界面。

对 `Vertical PROMA` 来说，下面这些信号一旦连续出现，就说明用户要的不是“能用的后台页”，而是“真正可持续工作的 workbench”。

### 什么时候才算开始理解用户要的界面

不是当你听见“做漂亮一点”时。

而是当你同时听懂下面这些约束时：

1. 用户反复否定 `dashboard / admin console / 对象页堆叠`，说明核心诉求不是“补卡片”，而是把主要工作路径还给中心工作区。
2. 用户反复说“不是删按钮，是把按钮补成真功能”，说明界面评价标准不是清爽，而是 `surface 必须对应真实下一步动作`。
3. 用户反复强调“像 PROMA”“参考上游消息渲染和流式输出”，说明用户要的不是泛泛而谈的聊天框，而是：
   - user / assistant 层级清楚
   - thinking / reasoning 可折叠
   - streaming 有持续感
   - 结果、过程、输入在同一连续线程里自然衔接
4. 用户反复指出“白底白字”“内容被边缘挡住”“滚动不对”“欢迎区太大把对话挤窄”，说明界面问题已不是视觉风格，而是 `layout contract` 错了。
5. 用户反复强调“边改边截图”“用 Playwright 真看”，说明验收标准不是主观审美，而是：
   - 真实截图里是否顺眼
   - 真实任务流里是否好继续
   - 新状态是否落在用户看得见的地方

如果工程师到这一步还在围绕：

- 再加几张统计卡
- 再做几个弹窗
- 再删几个没接完的按钮
- 再把对象面板做完整

那就说明他还没理解用户要的是哪一种界面。

### 这类需求的正确翻译

一旦识别到上面的信号，需求应被翻译成下面这句话：

> 用户要的是一个 session-centric、center-first、message-result-process 混排的工作台；不是一个把平台对象展示得很全的管理后台。

这句话比“要美观”更接近真实需求。

## UI Rendering Standard

下面这些标准是通用标准，不是 `ScienceForge` 私有风格。

### 1. Config-First Entry Rule

任何 vertical 在进入真正工作台前，必须先把“是否已完成关键配置”说清楚。

这里的配置不是隐藏在设置页里的附属项，而是用户能不能继续工作的前置条件。

至少要覆盖：

- provider / model 是否已选定
- credentials / workspace / knowledge / retrieval / runtime policy 是否齐备
- 当前 session 采用的关键配置是什么
- 用户之后去哪里回看这些配置

强制规则：

- 未完成关键配置时，不应把用户直接放进看似可工作的主问答区
- 平台必须明确显示“还缺哪项配置、缺它会影响什么、补完后去哪继续”
- 已完成配置后，主工作台里也必须随时可回看，不允许配置做完就消失
- 如果用户之后修改关键配置，必须能看出它会影响哪些后续执行

不允许：

- 先让用户提问，跑不通了再临时提示去配置
- 把配置只放在深层设置页，主流程里完全不强调
- 配完以后没有稳定回看位置，导致用户记不住当前到底用的是什么

### 2. Center-First Rule

默认先保护中心工作区，不先保护周边说明卡。

如果顶部摘要、欢迎区、说明区、统计区和右侧 inspector 同时存在，优先级应为：

1. 中心连续工作线程
2. 底部输入与继续动作
3. 当前 runtime / approval / artifact inspect
4. 摘要、说明、欢迎语

禁止出现：

- 说明卡比工作线程更高
- 顶部介绍区长期占用主要视口
- 右侧对象面板把中心线程压成一条窄缝

### 3. One Main Thread Rule

一个 session workspace 默认只能有一条真正主线程。

可以有：

- 中心主线程
- 右侧 inspect surface
- 底部持续输入区

但不要再做：

- 第二套独立聊天框
- 悬浮聊天框替代主线程
- “消息区一套 + 结果区另一套 + 对话弹窗第三套”

否则用户会失去“当前到底在哪条工作流里继续”的稳定感。

### 4. Real Action Surface Rule

每个主要按钮都必须满足三选一：

1. 真能执行当前动作
2. 真能把上下文写入输入区，帮助继续
3. 真能把用户带到当前阻塞点

如果做不到，就不要伪装成主动作按钮。

典型真动作包括：

- 写入项目介绍
- 写入当前上下文
- 起草下一步任务
- 去当前审批
- 查看当前运行

典型假动作包括：

- 只弹一个没有后续的介绍框
- 点了只加日志、不改变主工作流
- 文案写“执行 / 继续 / 处理”，实际只是展开对象详情

### 5. Platform-Owned Clarification Rule

用户是在和平台问答，不是在和隐藏在平台背后的外部助手问答。

所以澄清、追问、阻塞、失败和恢复，必须由平台自己在当前 session 中显式承担。

平台可以调用 PROMA、agent、model、tool、skill、MCP。

但这些都是平台的能力来源，不是替平台接管主对话的人。

强制规则：

- 需要补信息时，追问必须由平台当前 session 发出，而不是由外部助手绕路来问
- 用户回复后，必须直接进入平台自己的状态推进，而不是先被外部助手加工再回填
- 如果平台当前没有足够能力继续，必须明确显示“缺配置 / 缺上下文 / 缺能力 / 缺权限”
- 平台产出的结果必须能沿当前 runtime path 回溯，不能把 off-platform 的完成结果伪装成平台输出

不允许：

- 用户看见的是平台界面，实际却变成 PROMA 或外部助手在主导追问
- 外部助手先问用户，再把答案代填回平台相应位置
- 平台没有真的完成任务，但界面像是平台自己完成了

判断标准：

- 用户应能说清“刚才是谁在问我、我回给了谁、下一步是谁继续做”
- 如果答案是“外部助手偷偷接管了中间链路”，那这个交互就是错的

### 6. Message Hierarchy Rule

中心线程不能把 user、assistant、reasoning、artifact、blocked state 全部渲成同一种列表项。

最低要求：

- user 输入和 assistant 返回必须视觉分层
- assistant 卡必须有 header / body 的结构
- reasoning / thinking 默认弱化，不和最终结果抢同级视觉权重
- blocked / failed / running / completed 必须一眼区分

如果用户看一眼还分不出：

- 哪句是自己发的
- 哪段是系统最终返回
- 哪段只是过程判断
- 当前是不是卡在审批

那这个线程就还没渲染对。

### 7. Streaming Presence Rule

没有 token stream，也要有真实的“持续更新感”。

前提是它必须基于真实事件流，而不是假动画。

允许：

- 基于 SSE / event stream 的 running badge
- pulse dot
- “持续更新中”状态文案
- live turn 自动滚到最新

不允许：

- 没有真实状态推进，只放 loading shimmer
- 结果已经结束还假装在 streaming
- 线程其实没变，只做局部动画欺骗用户

### 8. Visibility Rule

真实结果必须默认出现在用户可见区域。

必须重点检查：

- 新消息是否落在不可见区域
- 最新 blocked turn 是否默认可见
- 新 artifact / approval 是否只在右侧角落变化
- 用户发完一条消息后，视线是否自然落到下一步应该看的位置

如果状态更新真实发生了，但被渲染到视口外、折叠里、被大卡片挡住，产品上仍然算失败。

### 9. Light-Surface Contrast Rule

只要主线程是浅色工作台，消息区 markdown、code、quote、badge 就必须做局部配色重设。

不要把原本给深色面板写的文本样式直接搬到浅色消息卡里。

必须检查：

- 是否出现白底白字
- 引用块 / 代码块是否仍沿用深底主题
- heading / inline code / badge 在浅底上是否可读

这不是“调色问题”，而是消息组件是否真正适配当前工作台背景的问题。

### 10. Viewport-Bound Responsive Rule

前端放大、缩小、切分窗口时，布局必须跟着当前容器和视口一起变化。

不能出现“页面元素在变，内容宽高却还停留在旧尺寸”的假响应式。

这条规则不是视觉细节，而是工作台是否还能持续工作的前提。

必须满足：

- 中心工作区宽高跟随窗口和容器实时收缩、扩张
- 消息区、结果区、右侧 inspect、底部输入区都遵守同一套容器边界
- 页面缩窄时优先折叠次要面板，不允许主线程溢出到框外
- 页面放大时内容区可以合理扩展，但不能失去阅读宽度约束
- 浏览器缩放、系统缩放、窗口拖拽后，滚动容器和 sticky/fixed 区域仍然对齐

重点排查：

- 组件用固定像素把自己钉死，导致不跟父容器变化
- 外层容器变化了，内层消息流和结果区还保留旧宽度
- 右侧面板收起后，中间主线程没有及时回收空间
- 底部输入区或顶部栏位遮住内容，缩放后更明显
- 只有整页在缩放，真实工作区没有按容器重排

验收时至少要覆盖：

- 窗口从宽到窄连续拖拽
- 右侧 panel 展开/收起
- 长消息、长表格、长 artifact 卡片同时存在
- 系统缩放或浏览器缩放变化后重新检查边界

如果用户仍然看到：

- 内容不跟网页框子变化
- 一缩放就挡边
- 主线程和输入区错位
- 有的区跟着变，有的区不变

就说明响应式契约还没建立。

### 11. Layout Contract Before Decoration Rule

先修布局契约，再谈视觉装饰。

优先级应为：

1. 滚动边界正确
2. 中心线程宽度合理
3. 输入区固定且可继续
4. 最新状态默认可见
5. 再做配色、阴影、渐变、动效

如果下面这些还没对，就不要急着加装饰：

- 内容被边缘挡住
- 主线程高度不够
- 滚动容器层级错
- 打开项目后默认焦点不在当前任务

### 12. Beauty Standard For Vertical PROMA

`美观` 在这里不是 Dribbble 风格，也不是多加发光和渐变。

对 `Vertical PROMA`，更准确的标准是：

- 看上去像持续工作的地方，不像看板首页
- 用户一眼知道当前任务在哪里继续
- 结果、过程、阻塞点彼此关系清楚
- 画面密度高但不挤
- 颜色和层次帮助理解，不制造噪音

如果一个界面“很精致”，但用户还是不知道：

- 现在轮到我做什么
- 系统做到哪了
- 卡在哪
- 下一步去哪

那它依然不算好界面。

## Desktop Layering

建议桌面端最少分成 4 层：

### 1. Presentation Layer

位于 `renderer`。

职责：

- 页面布局
- 文案与视觉组织
- view model 展示
- 用户交互收集

禁止：

- 直接定义 capability 真相
- 在 renderer 本地硬写 session / turn / approval 主状态
- 用 if/else 推断 runtime 是否“应该算完成”

### 2. Frontend Domain View Layer

仍位于 `renderer`，但应和纯 UI 组件分开。

职责：

- 把后端对象映射成稳定 view model
- 统一 badge、timeline、status chip、artifact card 的显示逻辑
- 做前端只读聚合，例如把多个事件归并成一条用户可见 timeline item

这一层可以有：

- `session-view-model`
- `turn-view-model`
- `capability-view-model`
- `approval-view-model`
- `artifact-view-model`

但这些对象必须来自后端正式对象或事件流，不能自封为 source of truth。

### 3. Bridge Layer

位于 `preload` + IPC contract。

职责：

- 暴露受控 API
- 做参数校验、权限收口、错误归一化
- 把 renderer 需要的调用映射到 main/service

最重要的原则：

- bridge 负责 transport contract，不负责业务判断
- renderer 不能绕开 bridge 直接碰 Node 能力

### 4. Runtime / Object Layer

位于 `main` 进程或后端服务。

职责：

- session / turn / approval / artifact / trace 正式对象
- 状态机推进
- 事件记录
- capability resolver / dispatcher / approval resume

这层才是桌面端平台真相源。

## Frontend Source Of Truth Rule

桌面端前端必须明确区分 3 种东西：

### 1. Runtime Truth

来自正式对象、状态机和事件流。

例如：

- 当前 session 是否 `active`
- 当前 turn 是否 `blocked`
- 某 capability 是否 `real / partial / planned`
- 某 artifact 是否 `published / superseded`

### 2. UI Interpretation

来自 renderer 对 runtime truth 的可视化解释。

例如：

- badge 颜色
- 时间线名称
- 卡片排序
- 面板折叠规则

### 3. Product Copy

来自业务语义包装。

例如：

- “研究助手”
- “实验计划”
- “送审”
- “一键继续”

规则是：

- `runtime truth` 可以驱动 `UI interpretation`
- `UI interpretation` 可以承载 `product copy`
- 但 `product copy` 不得反向定义 `runtime truth`

补充约束：

- 不能因为要暴露 runtime truth，就把 UI 退化成平台后台
- 不能因为要展示 approval / artifact / capability，就把用户主路径拆成一排对象页
- truth 应嵌入工作流可见，而不是把工作流让位给 truth 面板

## Default Workspace Shape

如果一个 vertical 没有给出更强的业务设计，桌面端默认应采用下面这个工作台骨架：

### Left

- session list
- 当前 vertical 的核心业务资产入口
- quick filters / recent / pinned / blocked

### Center

- 主结果画布
- 连续消息与结构化结果混排区
- run / blocked / failed / completed 状态反馈
- 底部输入区

### Top Right Or Right Panel

- provider / model / agent 配置
- 当前 approval / artifact / trace / error inspect

默认禁止以下退化实现：

- 以 `Dashboard` 作为主首页
- 首屏只有统计卡片和“创建 session / 创建 run”按钮
- `Runs`、`Events`、`Approvals`、`Recovery` 全部做成并列主页面
- 真正的人机交互区被压缩成一个次级 tab

## Desktop Frontend Must-Have Surfaces

如果要把桌面端前端说清楚，至少要把下面 7 个界面对象讲明白。

### 1. Session Surface

至少展示：

- 当前 session 标识
- runtime kind
- session state
- 继承来源或 handoff 来源
- 最近一次 hydrate / persist / merge 结果

### 2. Turn Surface

至少展示：

- 当前 turn 输入
- 当前 turn state
- 是否存在 temporary binding / temporary policy
- 运行中的 runId
- 最终输出与 carryback 结果

对大多数 vertical，turn surface 应直接嵌入中心工作区，而不是放进独立后台页。

### 3. Capability Surface

至少展示：

- capability title
- origin
- alignment decision
- runtime kinds
- support status
- rationale

这部分应直接对齐 `vertical-proma-capability-provenance-standard.md`。

### 4. Runtime Truth Surface

至少展示：

- `real / partial / planned`
- truth 依据来自何处
- 如果是 `partial`，缺的是哪一段链路
- 当前 platform/engine 是否支持

不能只给一个彩色 badge，不给证据。

### 5. Approval Surface

至少展示：

- pending approval 列表
- approval detail
- requested action
- scope envelope
- expected effects
- `approve / reject / revise`

这部分应直接对齐 `vertical-proma-approval-ui-protocol.md`。

approval surface 默认应作为中断面板出现，而不是先让用户离开当前工作流再去另一个系统页面寻找。

### 6. Artifact Surface

至少展示：

- artifact type
- lifecycle state
- published / archived / superseded 关系
- 来源 run / turn / session
- 当前可查看版本

### 7. Trace / Timeline Surface

至少展示：

- 用户可见的关键事件时间线
- run blocked / resumed / failed / completed
- artifact publish / supersede
- approval request / decision

注意这里显示的是“时间线”，但其底层必须能追溯到正式 `EventEnvelope`。

timeline 应服务于当前任务理解，不应变成独立日志产品。

## Real-Use Testing Rule

桌面前端的默认测试方式必须从实际使用出发，而不是从页面枚举出发。

默认要求：

- 使用真实服务，不使用纯静态假页作为主要验收依据
- 走真实功能，不以“按钮能点开”替代“任务能完成”
- 覆盖真实 agent 执行链路，不以普通页面跳转替代 agent 验证
- 用仿真任务流覆盖关键路径，而不是只按页面清单逐页点击
- 记录沿途哪些交互有效，哪些交互无效，哪些信息不足以支撑下一步

强制要求：

- 必须同时拉起真实前端服务与真实后端服务
- 必须接通真实 runtime、真实 API、真实 session / turn / artifact / approval / trace 链路
- 必须验证 provider / model / agent 配置是否真实影响执行结果
- 必须在同一任务链路中观察 agent 返回、状态推进、产物变化与中断恢复
- 必须混合使用 Playwright 侧交互证据与服务/运行日志证据联合判断
- 严禁用固定 demo 数据、假结果或静态占位内容伪装成功能接通
- 如果真实数据暂时不可得，优先暴露错误、空状态或缺失依赖，而不是显示貌似正常的假结果
- 严禁把“一键跑完整套测试”当成真实使用验证
- 测试时必须通过连续的具体用户输入驱动流程，而不是靠预埋固定样例自动播放

联合判断原则：

- Playwright 负责回答“用户实际看到了什么、点到了什么、是否还能继续”
- 服务日志、runtime log、trace、event log 负责回答“系统是否真的执行了、agent 是否真的参与了、状态是否真的推进了”
- 两类证据必须互相对照，不能只看其中一边

推荐做法：

- 用 Playwright 执行真实交互、截图、读取可见文本和界面状态
- 同时读取后端日志、runtime log、event/trace 记录
- 逐步对照“这次点击/输入”是否真的对应了一次请求、一次 agent 执行、一次状态变化或一次产物变化

如果 Playwright 看到界面变化，但日志没有对应执行记录，应优先怀疑：

- 前端假动作
- 本地假数据
- 状态未真正提交

如果日志显示系统已执行，但 Playwright 侧看不到可见变化，应优先怀疑：

- 前端未订阅更新
- 结果落到了不可见区域
- 关键反馈没有暴露给用户

同一任务流中的每一步操作，都应带来可解释的界面变化、状态变化或输出变化。

例如：

- 发起一次新问题后，应看到新的运行状态、消息、时间线、产物或错误反馈
- 处理一次 approval 后，应看到 blocked 状态解除、结果恢复或进入修订分支
- 执行 retry / recovery 后，应看到新的状态推进，而不是页面静止不变

如果用户执行了一个真实动作，但截图前后没有可解释的变化，应优先视为异常信号，至少检查：

- 动作是否没有真正发到后端
- agent 是否没有真正执行
- 前端是否没有订阅到真实状态更新
- 页面是否停留在假数据或静态渲染
- 结果是否被错误地渲染到不可见区域
- Playwright 观察与日志记录是否互相矛盾

## User-Facing Copy Rule

桌面端不得把内部对象名、内部状态名、内部连接对象直接拿来当用户文案，除非该 vertical 的真实用户确实理解这些术语。

高风险例子：

- `已连接 Session`
- `已连接 Turn`
- `Run 已完成`
- `绑定成功`

这些词对实现者可能有意义，但对业务用户往往没有意义。

更合理的方向通常是：

- 已连接模型
- 已连接检索
- 已连接知识库
- 已连接数据源
- 当前工作会话已打开

规则：

- 文案优先表达“用户现在能做什么”
- 不优先表达“内部对象当前叫什么”
- 如果某个状态只能用内部术语解释清楚，应在 inspect 或开发视图中展示，而不是默认主视图中直接裸露

禁止把下列动作当成前端验收完成：

- 证明每个页面都能打开
- 证明每个按钮都有视觉反馈
- 证明列表、badge、统计卡片都能渲染
- 证明提问后页面截图几乎不变，只多了一个选中态或轻微 hover
- 证明 agent 相关入口存在，但没有观察到真实输出变化

只有当用户能借助真实服务完成一条完整任务链路时，前端才算真正接通。

## Renderer State Rule

renderer 可以有本地状态，但只能分成以下几类：

- 纯展示状态
- 交互状态
- 请求中状态
- 后端对象快照缓存

允许：

- 面板展开收起
- tab 选择
- 排序、筛选、搜索
- optimistic disabled 状态

不允许：

- renderer 自己发明 approval terminal state
- renderer 自己决定 artifact 已经 published
- renderer 自己把 run phase 等同于 turn state machine

## Desktop Navigation Model

桌面端建议不要围着“一个大聊天框”建全部信息结构。

至少应形成 3 层导航：

### 1. Workspace / Project Navigation

回答“我当前在哪个项目、哪个工作上下文里”。

### 2. Session / Task Navigation

回答“我当前在跑哪个 session、哪个任务分支里”。

### 3. Object Detail Navigation

回答“当前消息、artifact、approval、capability 详情是什么”。

如果缺少这三层，桌面端会很快退化成：

- 聊天有了
- artifact 也能点开
- 但用户不知道它属于哪个 session / turn / run

## Event-Driven UI Rule

桌面端前端完善时，优先接事件流，不要优先接字符串日志。

更稳定的顺序应该是：

1. 先定义正式事件
2. 再定义 view model 映射
3. 最后决定界面长什么样

而不是：

1. 先画一个过程面板
2. 再用文本拼阶段
3. 最后才发现恢复、审批、回放都接不上

前端至少要能稳定消费这几类事件：

- `session.*`
- `turn.*`
- `run.*`
- `approval.*`
- `artifact.*`
- `capability.*`

## Electron-Specific Boundary

针对 Electron，再加 4 条边界：

### 1. Renderer Never Owns Execution

renderer 不直接跑工具执行、长链 agent 调度、文件系统副作用。

### 2. Preload Is Contract, Not Logic Dump

preload 只暴露受控接口，不积累业务编排。

### 3. Main Owns Runtime Coordination

main 或后端服务负责：

- 执行调度
- 生命周期推进
- 本地资源访问
- IPC 终态写回

### 4. UI Can Be Verticalized, Contracts Cannot

科研桌面版可以用“研究计划”“实验”“文献”等语言。

但底层仍应落回：

- session
- turn
- capability
- approval
- artifact
- trace

## What Is Already Covered In The Pack

就当前文档包而言，桌面前端所需基础已经分散存在于这些文档：

- `project-docs/2026-04-07-vertical-proma-boundary-standard.md`
  说明 presentation layer 可以变，但不能反向定义 runtime。
- `architecture/vertical-proma-event-api-contract.md`
  定义前端应消费的正式事件。
- `architecture/vertical-proma-state-machine-specs.md`
  定义前后端必须共用的状态机。
- `standards/vertical-proma-capability-provenance-standard.md`
  定义 capability 在 UI 上必须暴露的真实性字段。
- `standards/vertical-proma-approval-ui-protocol.md`
  定义 approval UI 的最低字段和恢复规则。
- `mappings/vertical-proma-reference-implementation-mapping-scienceforge.md`
  标出 ScienceForge 当前 renderer / runtime 的真实落点和缺口。

这说明“前端有没有写”这个问题，答案是：

- 约束已经写了
- 但桌面前端实现入口还不够集中

## What Was Missing Before This Guide

在这份文档之前，主要缺 4 件事：

1. 没有一份专门面向桌面端前端的集中说明
2. 没有把 `renderer / preload / main` 的边界明确写成一份桌面规则
3. 没有把前端必备界面对象收成一个列表
4. 没有把“哪些可以前端解释，哪些绝不能前端定义”集中表述

## Recommended Next Step For ScienceForge Desktop

如果接下来要继续完善 `ScienceForge` 的桌面版，建议按下面顺序推进：

1. 先把 `session / turn / approval / artifact / capability` 的后端正式对象补齐
2. 再把事件流和 API surface 接稳定
3. 再统一 renderer 的 view model 层
4. 最后再做桌面端交互和信息架构打磨

不要反过来先做大规模 UI 改版。

如果只按通用桌面 UI 方法包推进，建议阅读顺序改为：

1. `guides/vertical-proma-desktop-frontend-guide.md`
2. `guides/vertical-proma-desktop-information-architecture.md`
3. `architecture/vertical-proma-renderer-view-model-contract.md`
4. `guides/vertical-proma-key-screen-flows.md`
5. `architecture/vertical-proma-event-api-contract.md`
6. `architecture/vertical-proma-state-machine-specs.md`

## Acceptance For Desktop Frontend Narrative

只有当下面几件事都成立时，才能说桌面前端叙述已经“做好”：

1. 能说清 renderer / preload / main 边界
2. 能说清前端展示的 source of truth 来自哪里
3. 能说清 capability / approval / artifact / session / turn 五类对象怎样上屏
4. 能说清 UI 哪些地方可业务化，哪些地方不能超卖 runtime
5. 能直接指导后续 Electron 代码完善顺序
