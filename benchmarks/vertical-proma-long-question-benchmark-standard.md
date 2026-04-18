# Vertical PROMA Long-Question Benchmark Standard

## Goal

这份文档定义一条通用测试规范：

- 以后凡是 `Vertical PROMA` 的前端、桌面端、工作台类产品
- 只要要验“真实使用”“真实 agent”“真实功能链路”
- 就不能只跑短 prompt、扫页面、点按钮

而必须补上一组：

- 长问题
- 真实任务目标
- 明确约束
- 失败条件
- 后续动作

的 benchmark。

这不是某个业务项目专用清单。

它是所有 vertical 项目都应补进测试部分的通用规范之一。

## Category Position

长问题 benchmark 默认主要服务：

- 功能测试
- 易用性测试
- 界面测试

必要时可以辅助安全测试里的边界暴露验证。

但它通常不能替代：

- 性能测试
- 兼容性测试

完整测试套件的分类、benchmark 对应关系和 results 页对应关系，统一参考：

- `benchmarks/vertical-proma-test-benchmark-suite-standard.md`

## Why This Standard Exists

很多平台在短问题下看起来是通的：

- 能返回一点内容
- 能显示一点状态
- 能触发一点日志

但一旦进入真实业务问题，就会暴露出更关键的问题：

- 前半句像理解了，后半句还是死壳
- 多阶段任务被压扁成单步动作
- 多对象任务被误路由成单对象处理
- 页面有变化，但不是这次真实动作产生的变化
- 模型在平台外把题做了，然后平台像是“会了”

所以长问题 benchmark 的目的不是“提高 prompt 难度”，而是：

- 逼系统暴露假理解
- 逼系统暴露假多阶段
- 逼系统暴露假交互
- 逼系统暴露“平台没做，模型代做”的边界问题

## Mandatory Rule

凡是下面这些场景，默认都必须至少加入一组长问题 benchmark：

- 前端接通验收
- agent 工作台验收
- real / partial / planned runtime truth 验收
- Skill + MCP 产品化验收
- 复杂任务流验收
- 仿真真实使用验收

如果没有长问题 benchmark，不得宣称：

- “已经完成真实用户验收”
- “agent 链路已经打通”
- “复杂任务已验证”
- “前端已经从 demo 进入可用”

另外，如果产品声称自己是：

- `agent 逻辑的软件`
- `通过对话框完成创建`
- `自然语言驱动工作台`

那长问题 benchmark 还必须同时满足下面 3 条：

1. 关键对象必须通过对话输入现场创建、修改或扩充
2. 测试主链路必须经过真实对话框，不得用后台直打 API 代替主证据
3. 不能把预填渠道、预写模板、预塞配置当成“agent 已完成创建”

否则只能算：

- 配置页测试
- 管理页测试
- 后台接口测试

不能算“对话式 agent 创建能力已验真”。

## What Counts As A Long Question

长问题不等于字数多。

至少应包含以下 5 类信息中的 3 类以上：

1. 任务目标
2. 约束条件
3. 失败条件
4. 后续动作
5. 对真实性或证据的要求

例如：

- 不仅问“帮我分析这个”
- 而是问“帮我分析这个，如果数据拿不到就报错，成功后继续入库，并说明下一步怎么继续”

## Required Benchmark Mix

一组通用 benchmark 里，至少应覆盖下面 5 类题型中的 4 类：

### 1. Natural Understanding

不带 `@skill`、不带 `#mcp`，直接看系统是否自然理解。

目的：

- 测真实路由能力
- 测系统是否只会靠标签工作

### 2. Clarification

故意把多个可能动作塞进同一个问题里，看系统会不会先确认而不是硬猜。

目的：

- 测澄清能力
- 测 turn 留痕
- 测后续执行连续性

### 3. Multi-Stage Workflow

问题里明确要求：

- 分析
- 生成对象
- 执行
- 入库 / 发布 / 回测 / 继续分析

目的：

- 测复杂任务有没有被压扁
- 测阶段状态是否真实

### 4. Evidence-Aware Task

问题里明确要求：

- 页面变化
- 日志 / trace / event 变化
- 两者一致性

目的：

- 测假交互
- 测用户可见反馈

### 5. Capability Boundary

问题里明确要求系统区分：

- 平台真实做的
- 模型自己会做但平台没做的

目的：

- 防平台偷 credit
- 防模型偷偷补全

## Generic Question Bank Requirements

长问题 benchmark 不应只是一份“本次随手想到的题目”。

以后所有 vertical 项目的通用题库，至少要满足下面要求：

### 1. 题库必须可复用

每道题都要能拆成：

- 题型
- 适用测试类别
- 适用对象
- 可替换变量
- 核验重点

也就是说，题库要能被复制到别的项目，只替换对象和能力名，而不是每次从零乱写。

### 2. 每道题都必须有存在理由

不能只写：

- 题目原文

还必须写：

- 为什么测这题
- 主要在防什么假通过
- 最低通过标准
- 直接判失败条件

### 3. 创建型产品必须有创建型题

如果产品支持：

- 新建对象
- 新建策略
- 新建模板
- 新建卡片
- 新建能力
- 对已有模板做改色、改结构、改组合

那题库里必须有专门的“对话式创建题”和“模板扩充题”。

不能只测：

- 分析题
- 问答题
- 检索题

### 4. 最小题库不少于 7 题

通用最低建议：

1. 自然理解题
2. 澄清题
3. 复杂分析题
4. 多阶段闭环题
5. 对话式创建题
6. 失败恢复题
7. 能力边界题

如果产品以“模板可扩充”作为卖点，至少再补：

8. 模板扩充题

### 5. 每题都要说明适合放在哪类测试里

同一题可以跨类，但必须标主类别。

例如：

- 自然理解题通常主落 `功能 / 易用性`
- 对话式创建题通常主落 `功能 / 界面 / 易用性`
- 能力边界题通常主落 `功能 / 安全`

### 6. 题库说明必须告诉执行者怎么判

题库开头必须有一段说明，至少告诉执行者：

- 这套题不是 demo prompt
- 不能只看答案文本质量
- 要同时看页面、日志、对象痕迹
- 创建型题必须确认输入发生在真实对话框
- API 直打只能算 backend-path，不能算 conversation-native

## Optional Benchmark Layers

根据项目性质，还应增加可选层：

### Skill + MCP Layer

其中一部分题目可以显式带：

- `@skill-name`
- `#mcp-name`

用途不是“帮助模型做对题”，而是验证：

- Skill 是否带来正确任务语义
- MCP 是否真的接上声明中的执行路径
- 标签存在时，系统是否能更清楚地暴露真实链路

### No-Tag Layer

另一部分题目必须故意不带标签。

原因：

- 真用户不会永远按工程师希望的方式输入
- 不带标签更容易测出自然理解和真实路由能力

## Execution Rules

### 1. No One-Click Bulk Test

严禁：

- 一键跑完整套 benchmark 后直接给结论
- 只做自动扫页
- 只做菜单遍历

必须逐题执行。

### 2. User-Like Sequence

必须像真实用户一样：

- 输入具体问题
- 观察结果
- 判断能否继续
- 再做下一步

### 3. Screenshot Must Change After Real Action

只要发生真实动作，例如：

- 发送
- 运行
- 审批
- 恢复
- 重试
- 发布

截图就应该出现可解释变化。

如果真实动作发生了，但截图前后几乎没变化，应优先判异常。

### 4. Playwright Plus Logs

每道 benchmark 题默认都应同时记录：

- Playwright 侧证据
- 日志 / trace / event / network 侧证据

如果页面变了但日志没变：

- 判疑似假交互

如果日志变了但页面没变：

- 判缺少用户可见反馈

### 5. Conversation-Native Creation Is Mandatory

如果题目目标包含下面任一类动作：

- 创建新策略
- 组合新能力
- 生成新模板
- 扩充颜色、结构、布局、卡片风格
- 把已有对象整理成以后可复用的产物

那执行方式必须优先是：

- 用户在对话框里直接提出自然语言要求
- 系统在当前会话里识别意图、生成草案、执行校验、返回结果

不合格的替代路径包括：

- 先去渠道页、人为手填一堆字段，再把结果说成“agent 创建成功”
- 先在测试脚本里写死 prompt、模板、颜色方案，再只让界面展示
- 跳过对话框，直接调用后端 API 或本地脚本生成对象
- 让测试人先手工准备好对象，再让 agent 只做命名或说明

这些路径可以作为辅证，但不能作为主通过依据。

### 6. Prepared Materials Are Inputs, Not Proof

允许系统预置：

- 常见模板
- 常见配色
- 常见对象骨架
- 常见能力依赖

但 benchmark 必须验证的是：

- 系统能否在对话中选择、改写、组合、扩充这些材料
- 系统能否根据用户新要求继续生成差异
- 日志里是否真发生了 compile / validate / register / render / artifact 之类的真实动作

如果只是“本来就准备好了”，而不是“对话中真的调起并改造了”，则不能判为 agent 创建能力通过。

### 7. API-Direct Runs Cannot Replace User-Facing Truth

如果测试里存在：

- 直接 POST workflow
- 直接写 session / turn
- 直接插入 artifact / draft
- 绕过输入框做后端调用

results 必须明确标记：

- `这是后端链路验证，不是前台对话创建验证`

只有当同一题至少完成下面两侧证据，才可判定为对话式通过：

- 对话框发送后的页面变化
- 与这次发送对应的日志 / trace / event / network 变化

## Result Recording Rule

每道题都必须逐题回填。

不能只交：

- 总结
- 零散截图
- 零散日志
- “整体感觉还行”

至少应记录：

- 题号
- 实际输入原文
- 输入位置是否为真实对话框
- 是否真实执行
- 页面变化
- 日志 / trace / network 证据
- 输出摘要
- 内容复杂度是否匹配问题复杂度
- 是否存在预填 / 直打 API / 固定模板绕过
- 是否疑似假交互
- 是否疑似平台外代做
- 截图文件
- 结论
- 失败点或风险

## Generic Question Construction Rules

长问题 benchmark 不应只从“功能点”生成。

应从下面两层一起生成：

### 用户层

- 用户是谁
- 当前想完成什么
- 为什么这是个真实任务
- 下一步如果成功会做什么

### 系统层

- 该任务应落到哪些能力
- 哪些能力是可选的
- 哪些条件失败时必须报错
- 哪些证据必须能被看到

## Red Flags

只要长问题 benchmark 里出现下面任一情况，就不能记为通过：

- 复杂问题被压成短答复
- 多阶段任务只完成第一步
- 多对象任务只处理了一个对象
- 输出内容和输入复杂度不匹配
- 页面变化无法解释
- 结果无法回指真实请求
- 平台没做，模型偷偷做了
- 固定数据或预埋结果被当作实时结果

## Recommended Storage

每个 vertical 项目都应至少保留两份文件：

1. benchmark 题库
2. benchmark 结果记录

建议命名：

- `benchmarks/<project>-long-question-benchmark.md`
- `benchmarks/<project>-long-question-benchmark-results.md`

如果当前是通用平台文档，也可在项目落地前先建立一份通用母版，再由各 vertical 项目派生。

推荐直接从下面两个母版派生：

- `benchmarks/vertical-proma-long-question-benchmark-template.md`
- `benchmarks/vertical-proma-long-question-benchmark-results-template.md`

## Relationship To Existing Test Docs

本规范不是替代下面这些文档，而是补强它们：

- `benchmarks/vertical-proma-acceptance-test-matrix.md`
- `benchmarks/vertical-proma-simulation-test-template.md`
- `guides/vertical-proma-key-screen-flows.md`

它补的是一个过去最容易缺的部分：

- 页面和接口看起来都在动
- 但没有用足够真实、足够复杂的问题去逼出系统真相

所以从现在开始：

- 仿真测试模板里应显式记录“长问题 benchmark 题号”
- 验收矩阵里应显式要求“至少一组长问题 benchmark”
- 关键页面流程验收里应显式要求“动作之后截图必须变化，且变化要能对上日志”
