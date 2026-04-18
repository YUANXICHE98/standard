# Vertical PROMA Acceptance Test Matrix

## Goal

这份文档不是测试建议，而是“别人拿到平台后怎么判定是否真接通”的正式矩阵。

如果这些测试没有跑过，就不能说平台已经完成 Vertical PROMA 接入。

## Test Suite Rule

正式验收不能只靠一份混合测试记录。

从现在开始，测试部分默认还必须遵守：

- `benchmarks/vertical-proma-test-benchmark-suite-standard.md`

也就是：

- 测试必须分类
- 每类测试都要有专属 benchmark
- 每类 benchmark 都要有对应 results 页
- 测试问题或测试场景必须按类别构建

最低分类默认包括：

1. 功能测试
2. 性能测试
3. 兼容性测试
4. 安全测试
5. 易用性测试
6. 界面测试

如果验收记录里没有把这些类别拆开，至少要显式写出：

- 本项目哪些类已覆盖
- 哪些类暂不适用
- 哪些类尚未执行

否则不得宣称“验收已完整”。

## Baseline Rule

凡是涉及下面这些验收：

- PROMA 对齐验收
- runtime truth 对照
- contract compatibility 判断
- upstream 行为回归检查

默认都必须对照 `PROMA` GitHub 上游最新可见版本。

并且验收记录必须显式写出上游仓库链接：

- `https://github.com/ErlichLiu/Proma`

如果验收针对的是某个固定 release / commit，而不是最新版本，必须把该版本号或 commit 写进验收记录。

不得只写模糊来源名，必须带完整 GitHub repo url。

## Frontend Validation Mode

凡是桌面前端验收，默认都必须采用真实使用验证，而不是页面清单验证。

强制要求：

- 使用真实服务
- 使用真实功能链路
- 使用仿真任务流执行
- 测试问题先从用户画像与任务族生成，再进入执行
- 记录沿途交互中哪些行、哪些不行
- 覆盖真实 agent 链路，而不是只验证普通 UI
- 在每个真实动作后观察到可解释的界面、状态或输出变化
- 使用 Playwright 交互证据与服务/运行日志证据联合验收
- 严禁用固定数据、模拟结果或静态占位内容冒充真实执行结果
- 严禁用一键全量自动化扫页代替仿真用户任务流
- 必须通过具体用户输入驱动测试步骤
- 严禁把 agent 在平台外完成的结果算作平台能力通过

不满足以上 4 条，不得宣称“前端已接通”。

更严格地说：

- 未拉起真实前端和真实后端服务，不得宣称“已完成前端验收”
- 未覆盖真实 agent 链路，不得宣称“已完成 agent 前端验收”
- 用户执行真实动作后若截图前后没有可解释变化，应优先按异常处理，而不是按通过处理
- 未同时核对 Playwright 证据与日志证据，不得宣称“已完成真实链路验收”
- 若结果来自固定样例、假数据或预填内容，不得宣称“已完成真实功能验收”

前端验收禁止仅使用下列证据：

- 静态页面截图
- 逐页点击记录
- 组件渲染截图
- 列表/卡片/badge 可见性检查
- 单独的后端成功日志
- 固定返回样例
- 预置演示文案

这些只能算辅助证据，不能代替真实任务链路验收。

联合验证要求：

- 每个关键动作都必须同时记录 Playwright 侧看到的界面变化
- 每个关键动作都必须同时记录日志侧看到的系统执行
- 必须判断两者是否一致

如果两者不一致，应优先判为异常，继续排查，而不是记为通过。

## Frontend Simulation Record

每条前端验收链路至少应输出以下记录：

- 仿真任务名称
- 所依赖的真实服务与数据前提
- 操作步骤序列
- 每一步的界面截图
- 每一步的“哪些行 / 哪些不行”
- 每一步动作之后页面发生了什么变化
- 每一步对应的日志 / trace / event 变化
- Playwright 观察与日志观察是否一致
- 阻塞点、误导点、低效点
- 是否可继续下一步
- 最终是否完成真实任务目标

其中“每一步动作之后页面发生了什么变化”必须具体写明，例如：

- 新增了哪条消息、哪段结果、哪张产物卡片
- 哪个状态从 `running` 变成 `blocked / completed / failed`
- 哪个 approval 出现、消失或被决策
- 哪个 artifact 新生成、被更新或被 supersede
- 日志中出现了哪条请求、哪次 agent 执行、哪次状态推进

如果无法指出动作后的可见变化，该步骤不得记为有效验证。

如果只能指出日志变化，却无法指出用户可见变化，该步骤也不得记为有效前端验证。

如果页面返回了一个看起来“像答案”的内容，但无法证明它来自当前真实请求、当前真实数据链路或当前真实 agent 执行，该步骤也不得记为有效功能验证。

如果该结果实际由平台声明之外的隐藏能力、临时外援或人工代做得到，也不得记为有效平台验证。

推荐直接使用：

- `benchmarks/vertical-proma-simulation-test-template.md`
- `benchmarks/vertical-proma-long-question-benchmark-standard.md`
- `benchmarks/vertical-proma-test-benchmark-suite-standard.md`

## Long-Question Benchmark Rule

从现在开始，`Vertical PROMA` 的真实使用验收不能只依赖：

- 短问题
- 功能点检查
- 页面菜单遍历
- 一键自动化扫页

还必须补一组“长问题 benchmark”。

这里的“长问题”不是单纯字数长，而是问题里至少显式包含以下内容中的 3 类以上：

1. 任务目标
2. 约束条件
3. 失败条件
4. 后续动作
5. 对真实性或证据的要求

验收要求：

- 至少一组 benchmark 必须不带 `@skill` / `#mcp`
- 至少一组 benchmark 必须覆盖澄清场景
- 至少一组 benchmark 必须覆盖多阶段任务
- 至少一组 benchmark 必须要求页面证据与日志证据一起成立
- 至少一组 benchmark 必须检查“平台真实做的”和“模型平台外代做的”边界

如果没有补这一组 benchmark，不得宣称：

- 已完成真实使用验收
- 已完成复杂任务验收
- 已完成 agent 工作台验收
- 已完成 Skill + MCP 产品化验收

对于 long-question benchmark 的题目设计、执行方式和回填要求，统一参考：

- `benchmarks/vertical-proma-long-question-benchmark-standard.md`

## Session

### 新会话创建

- 创建后生成稳定 `sessionId`
- 自动装配 `SessionManifest`
- 默认 `SessionProfile`、policy、binding 来源可追溯
- 前端上用户能从默认工作台自然进入会话，而不是先进入统计后台再寻找入口

### 会话切换

- 切换后 context / binding / policy 重新装配
- 上一个 session 的临时 override 不泄漏
- 切换操作后中心工作区、右侧 inspect、底部输入区都能保持连贯，不打断真实使用

### 刷新恢复

- 刷新后 `SessionManifest` 恢复一致
- pending approval、当前 run、可见 artifacts 不丢

### Branch / Merge / Handoff

- `branch` 产生新 session manifest
- `merge` 触发 conflict 检查
- `handoff` 后原 session 默认只读

## Turn

### 临时 Turn Override

- `temporaryPolicy` 只作用于当前 turn
- `temporaryBinding` 只作用于当前 turn
- `carryback` 仅白名单字段进入 session

### Turn 执行闭环

- `turn.started` 后一定进入 `completed`、`failed` 或 `cancelled`
- blocked turn 经审批后能恢复，不重复创建 turn
- 用户能在同一工作台中看到过程反馈、结果返回与下一步输入入口

## Capability

### Draft -> Validate -> Register

- capability draft 创建成功
- validate 返回结构化错误或通过
- register 后进入 registry

### 旧版本兼容解析

- deprecated capability 在旧 session 中仍可解析
- replace 后 version resolution 稳定

## Artifact

### 生命周期

- `created -> validated -> committed -> published` 正常流转
- published artifact 不允许无审批原地覆盖
- superseded artifact 仍可被旧 trace 回溯

## Approval

### 审批决策

- `approval.requested` 可查询
- `approve / reject / revise / expire` 都有明确后果
- blocked run 恢复后不会重复创建审批对象
- approval 处理链路在前端中不应迫使用户脱离原 session 工作流

## Trace

### 关联链

- 每个 run 至少生成一个 trace
- trace 能关联 session / turn / capability / artifact
- failure / recovery 事件可回放

## Packaging

### 导入导出

- export 生成 `VerticalPackageManifest`
- import 前运行 compatibility checks
- import 后 capability types / session profiles / kernel manifest 可加载

## Runtime Truth

### `real / partial / planned`

- UI 声明与后端真实能力一致
- `partial` 不伪装成 `real`
- `planned` 不进入可执行路径
- 真实性状态展示不能以牺牲主工作流为代价退化成后台说明页

## Security And Isolation

### 隔离规则

- 跨 workspace 默认禁止引用 draft
- 跨 session 默认不继承临时 binding
- handoff 后原 session 不可写
- published artifact 不可原地改

## Minimal Pass Rule

一套平台至少要覆盖下面 10 条测试，才算完成最低接入：

1. 新会话创建
2. 会话切换
3. 刷新恢复
4. 临时 turn override
5. capability draft -> validate -> register
6. 旧版本 capability 兼容解析
7. branch / merge / handoff
8. approval reject / revise / expire
9. artifact publish / supersede
10. runtime truth 校验

前端补充最低通过要求：

1. 至少 3 条真实任务流仿真测试
2. 至少 1 条包含 approval interrupt 的真实链路
3. 至少 1 条包含 failure / recovery 的真实链路
4. 每条链路都附“哪些行 / 哪些不行”的逐步记录
5. 所有链路均基于真实服务，不得只用静态 mock 页替代
6. 每条链路都必须覆盖真实 agent 输出或 agent 驱动状态变化
7. 每个关键动作后都必须能指出至少一个可解释的界面变化、状态变化或输出变化
8. 所有关键结果都必须能回指真实请求、真实日志或真实 trace，不接受来源不明的“演示结果”
9. 测试问题来源必须能回指既定用户画像与任务族，而不是临时发挥
10. 平台必须能证明结果来自声明中的 `Skill + MCP + runtime` 链路，而不是 agent 外挂代做
11. 至少补 1 组长问题 benchmark，不得只用短问题通过前端验收
12. 长问题 benchmark 必须逐题回填，不得只给总体印象

补充规则：

- 以上测试如果带有 `PROMA` 对齐判断，必须注明所对照的 upstream 版本来源
- 以上测试如果带有 `PROMA` 对齐判断，必须显式写出 upstream GitHub repo url

## Cross-Project Warning Table

下面这张表不是某一个项目的事故单，而是跨项目的 `VERTICAL CHECK` 警戒表。

这些问题之所以要单独列出来，是因为它们最容易被团队误判成：

- “功能其实已经通了”
- “只是前端小问题”
- “先演示，后面再补”

但真实情况往往相反：

- 这些问题一旦存在，平台就很容易变成假接通、假完成、假可用

后续任何 Vertical 项目上线前，都应逐项对照。

| Check ID | 问题类型 | 真实症状 | 为什么严重 | VERTICAL CHECK 要求 |
| --- | --- | --- | --- | --- |
| `frontend-session-create-crash` | 会话入口阻断 | 用户点击“新建会话”后页面报错，真实链路无法开始 | 连测试入口都进不去，后面所有能力验证都失真 | 必测“新建会话”真实点击后是否真的进入会话，且控制台无异常 |
| `frontend-null-dom-write` | 前端状态更新缺守卫 | 页面给不存在的 DOM 节点写值，导致运行时异常 | 这是典型“界面看着在、路径一走就炸”的问题 | 所有关键入口动作必须过一遍真实点击和 console/exception 检查 |
| `natural-language-routing-miss` | 自然语言没进真实能力 | 用户明确写了标的、策略或动作，系统却掉到普通聊天或错误链路 | 能力本身可用，但用户路径不可用，属于假接通 | 除显式 `@strategy/@factor` 外，必须测试自然语言是否能进真实能力 |
| `complex-task-collapse` | 复杂任务被压扁 | 用户要求“预测 + 回测 + 入策略库”，系统只执行了其中一段 | 这会把平台伪装成“会回答”，但不会真正做事 | 必测长问题、多阶段问题，检查是否真的形成连续动作链 |
| `clarification-card-empty` | 澄清 UI 半残 | 页面弹出“需要确认”，但没有有效选项或选项不完整 | 用户无法继续，等于流程中断 | 所有澄清卡片必须可继续下一步，不能只出现标题和空壳 |
| `fake-fallback-answer` | 假兜底答案 | 模型/接口失败后，前端仍返回默认帮助文案或演示答案 | 会把失败伪装成成功，是最危险的演示型缺陷 | 真链路失败时必须明确报错，不得展示固定帮助文本冒充结果 |
| `artifact-create-contract-mismatch` | 前后端协议不一致 | 日志显示 `artifact.create` 调了，但前端发错字段，后端 400 | 界面看似完成，实际没有真正落盘 | 每个 artifact 创建动作都必须核对请求协议、返回码、artifactId |
| `artifact-ui-not-synced` | 后台成功，界面没跟 | 日志已有真实 `artifactId`，但产物页和右侧仍显示“暂无产物” | 这是“系统动了，用户看不到”的典型不一致 | 每个 artifact 成功创建后，必须检查产物页、右侧面板、消息区是否同步变化 |
| `artifact-id-not-returned` | 展示字段断裂 | artifact 已创建，但消息卡片仍显示 `Artifact ID: N/A` | 用户无法把结果和真实落盘对象对应起来 | 结果卡片必须能显示真实 runId / artifactId / source 等关键回指信息 |
| `stale-service-hit` | 测到旧服务 | 页面结果一直像旧逻辑，根因是端口上挂着陈旧进程或旧容器 | 如果不校验真实服务实例，整个验收都会跑偏 | 开测前必须确认端口对应进程、服务版本、日志时间线都指向当前代码 |
| `real-path-hidden-bug` | 后端真链路有隐藏 bug | 某条主链路在真服务下直接 500，原因是死代码、错依赖或未定义函数 | 假数据时代看不见，真实服务一跑就暴露 | 所有主链路都必须直接发真实 API 请求验证，不只看 UI |
| `symbol-extraction-overreach` | 标的抽取过宽 | 前端把 `MACD / RSI / 筛出更值得继续研究的` 也当成标的 | 结果会污染 universe，产生伪排序 | 对股票/币种/产品名抽取必须有人类语义约束，不能只靠大写 token |
| `unsupported-target-misparse` | 不支持对象时对象识别错 | 用户问某个不支持的标的 / 产品 / 文档，系统却把别的文本片段当成失败对象 | 失败虽然被报出来了，但失败对象都错了 | 不支持对象测试必须检查错误文案是否准确指向真实对象 |
| `real-service-vs-ui-drift` | UI 与日志不一致 | Playwright 侧有结果，日志侧没有对应请求，或反过来 | 说明界面可能是假渲染，或系统缺用户反馈 | 每个关键动作都必须做 Playwright 证据与日志证据双侧对照 |
| `sse-instability-visible` | SSE 稳定性问题 | 控制台频繁出现 `ERR_CONNECTION_REFUSED` / 重连日志 | 即使主功能暂时能跑，也会影响状态流与用户信任 | 验收时必须记录 SSE/stream 是否稳定，不能只看最终结果 |
| `mock-data-disguised-as-real` | 固定数据冒充真实服务 | 用户给的是一个任务域，系统却返回另一套固定结果模板 | 这是最典型的“看起来很像结果，实际上是旧假壳” | 凡是结果内容与用户任务域不匹配，必须直接判失败并排查数据来源 |
| `natural-language-comparison-miss` | 多对象比较没进筛选链 | 用户明确要求“比较一组对象并排序”，系统却掉回澄清或聊天 | 平台不能要求用户都学 `@capability` 才能使用 | 必测自然语言多对象比较、排序、筛选是否能进入真实执行链 |
| `footer-copy-not-human` | 状态文案不讲人话 | 例如把内部 session/runtime 对象直接写成“已连接”对象 | 用户不知道系统到底连的是模型、数据还是检索 | 底部状态栏必须只展示用户能理解的对象，如模型、行情源、检索、工作区 |

## How To Use This Table

执行 `VERTICAL CHECK` 时，不是只勾“有这个功能”，而是要按上表逐条追问：

- 这个问题有没有在真实服务里跑过
- 是否同时看了 Playwright 画面和日志
- 如果失败，失败对象是不是说对了
- 如果成功，成功结果是不是和当前任务域真的匹配
- 用户下一步能不能自然继续

只要其中任一项答不上来，就不应记为通过。
