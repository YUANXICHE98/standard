# Vertical PROMA Key Screen Flows

## Goal

这份文档定义桌面端最关键的页面流程。

它不是像素稿，而是说明：

- 用户先到哪
- 遇到阻塞时如何被引导
- artifact、approval、capability 应怎样进入主流程

这些流程默认都必须在真实服务上验证，不接受只靠静态页面或假数据截图判定通过。

## Flow 0: Configuration Gate

推荐流程：

1. 用户进入 workspace home 或第一次打开 vertical
2. 平台先检查关键配置是否齐备
3. 若缺项，明确展示缺失项、影响范围、补齐入口和完成后的继续入口
4. 用户完成配置并确认可回看
5. 平台再允许进入 session workspace 或恢复已有工作

页面要求：

- 配置缺失时，不要默认把用户直接丢进可输入的主问答区
- 必须明确告诉用户“先配什么、为什么要先配、配完去哪继续”
- 已完成配置后，工作台里必须随时能回看当前关键配置
- 平台不得把“记住配置”外包给用户自己手工记忆而没有回看位置

## Flow 1: Resume Or Start Work

推荐流程：

1. 在已通过配置门的前提下进入 workspace home
2. 优先看到 `recent / pinned / blocked / resumable sessions`
3. 用户选择一个 session 或创建新 session
4. 进入 session workspace

页面要求：

- 不要默认只给一个空聊天框
- blocked session 必须明显标出
- resumable session 必须有直接恢复入口
- 不要把用户先落到统计 dashboard，再二次跳转去工作台
- 如果关键配置尚未完成，Flow 1 必须被 Flow 0 截断

## Flow 2: Active Session Work

推荐流程：

1. 用户在 session workspace 中发起 turn
2. center panel 显示 turn / run 状态推进
3. 右侧 panel 可查看当前 artifact、capability、error 或 trace 细节
4. turn 完成后，结果优先落到 artifact / result surface

页面要求：

- run timeline 必须显式区分 running / blocked / failed / completed
- 产物区域不能被聊天文本淹没
- 中心区域必须允许用户持续接收结果并继续输入，不应被拆散成多个后台页面
- 平台自己的澄清问题必须在当前 session 内发出，而不是让外部助手绕路来追问用户
- 用户的补充回答必须直接回到平台自己的运行链路，不得先由外部助手代收代填

## Flow 3: Approval Interrupt

推荐流程：

1. 全局 pending indicator 出现
2. 当前 session / run 同步显示 blocked 状态
3. 用户进入 approval detail
4. 用户执行 `approve / reject / revise`
5. UI 回到被阻塞的 session，显示恢复结果

页面要求：

- approval detail 必须显示 scope、effects、fallback
- revise 必须进入修订路径，不能只是一个普通拒绝
- 用户处理完 approval 后必须自然回到原工作流，而不是迷失在对象页导航中

## Flow 4: Artifact Review

推荐流程：

1. 从 session 或 artifact 导航进入 artifact detail
2. 查看 lifecycle、版本标签、来源 run/turn
3. 查看 supersede 关系
4. 决定是否 publish、compare 或继续修订

页面要求：

- published 与 superseded 必须同时可见
- artifact 详情页必须能回溯来源 session / turn / run

## Flow 5: Capability Truth Review

推荐流程：

1. 进入 capability page
2. 按 `real / partial / planned` 过滤
3. 进入某 capability detail
4. 查看 provenance、runtime、dependency、support evidence

页面要求：

- `partial` 必须说明缺口
- `planned` 必须和真实可执行入口明显区分

## Flow 6: Failure Recovery

推荐流程：

1. 当前 session 或 turn 显示 failed
2. error detail 打开
3. UI 展示 failure summary、linked refs、recovery action
4. 用户选择 retry / inspect / stop

页面要求：

- 错误展示不要只剩 toast
- recovery action 必须绑定正式对象
- recovery 不应要求用户先跳到独立“Recovery 页面”才能继续主要工作

## Flow 7: Session Branch Or Handoff

推荐流程：

1. 在 session detail 发起 branch / handoff
2. 新 session 出现在 session list 中
3. 原 session 标注 lineage 关系
4. 用户可在新旧 session 之间切换查看

页面要求：

- lineage 必须可见
- handoff 后原 session 的只读语义必须明确

## Global UI Rules Across Flows

所有页面流程都应满足：

1. 每个核心动作都能回到 session 上下文
2. 每个中断对象都能定位到具体阻塞点
3. 每个 artifact 都能回溯来源
4. 每个 capability 都能看到真实性状态
5. 每个失败都能看到恢复路径
6. 窗口、浏览器框体、侧栏开合等导致容器尺寸变化后，主工作区必须同步跟随

补充规则：

7. 用户在大多数时间里应停留在同一个 session workspace 中完成工作
8. `runs / events / approvals / recovery` 默认是工作流内 surface，不是优先级更高的主页面
9. 不允许出现“窗口外框已缩放，但页面内容仍保持旧宽高”的假响应式

这条规则要明确检查：

- 中心线程是否跟随变化
- 右侧 inspect / artifact / trace 面板是否跟随变化
- 底部输入区是否跟随变化
- 滚动容器边界是否仍然对齐

如果只是浏览器框子变了、页面没变，这不是小瑕疵，而是通用布局缺陷。

## Simulation Test Rule

这 7 条流程的验收必须用“仿真真实使用”的方式执行：

1. 使用真实后端服务和真实前端界面
2. 按实际任务顺序操作，而不是按页面菜单顺序点击
3. 覆盖真实 agent 执行，而不是只覆盖普通页面操作
4. 每一步都记录：
   - 用户此刻目标是什么
   - 页面给出的引导是否足够
   - 哪些设计有效
   - 哪些设计无效
   - 是否足以支撑下一步
5. 沿途保留截图、动作记录、结果和问题判定
6. 每次真实动作后，都要检查截图、状态或输出是否发生可解释变化
7. 严禁使用固定 demo 数据或预埋结果代替真实执行
8. 严禁“一键测试全部页面”后直接判定平台可用
9. 必须由一连串具体用户问题驱动流程，而不是靠单个自动化脚本从头扫到尾
10. 如果平台需要补充信息，必须由平台当前 session 自己发问，不得由外部助手代问后回填
11. 配置缺失必须先暴露为显式阻塞，而不是让用户先提问再在半路失败

如果测试只覆盖“页面能打开、按钮能点、卡片能渲染”，该流程不算通过。

如果用户在同一任务流中已经执行了提问、发送、审批、恢复、重试、发布等真实动作，但截图与输出几乎没有变化，也不能判定通过，必须先排查：

- 请求是否真正发出
- agent 是否真正参与执行
- 前端是否真正接收到状态推进
- 结果是否真正进入当前工作区
- 页面是否正在展示固定假数据

如果系统展示了一个看似完整的结果，但该结果并非来自当前真实请求、真实检索、真实 agent 或真实引擎，也应判为异常，不得记为通过。

推荐记录格式：

- `benchmarks/vertical-proma-simulation-test-template.md`
- `benchmarks/vertical-proma-long-question-benchmark-standard.md`

补充要求：

- 这 7 条流程的真实验收，至少应有一部分由“长问题 benchmark”驱动，而不是只用短问题或菜单遍历驱动
- 对于提问、发送、审批、恢复、重试、发布等真实动作，截图前后应当发生可解释变化
- 如果动作已经发生，但截图几乎没有变化，应先按异常排查，而不是按通过处理
- 长问题 benchmark 的结果必须逐题回填，不能只给一句“这条流程测过了”

## Acceptance

如果一套桌面端 UI 不能稳定覆盖这 7 条流程，就说明它还只是聊天界面，不是 `Vertical PROMA` 桌面端。
