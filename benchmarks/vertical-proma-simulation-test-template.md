# Vertical PROMA Simulation Test Template

## Goal

这份模板用于所有 `Vertical PROMA` 项目的前端、桌面端和工作台类产品验收记录。

它不是页面勾选清单，而是“基于真实服务、真实功能、真实 agent 链路”的仿真真实使用记录模板。

默认要求：

- 必须拉起真实前端服务
- 必须拉起真实后端服务
- 必须接通真实 runtime / API / session / turn / artifact / approval / trace
- 必须覆盖真实 agent 执行
- 必须沿真实任务链路记录哪些行、哪些不行

如果一次测试不能满足以上条件，不得使用本模板声称“前端已接通”。

## Category Position

这份模板主要服务下面 3 类测试：

- 功能测试
- 易用性测试
- 界面测试

它不是性能测试、兼容性测试、安全测试的总模板。

如果一个项目要做完整测试套件，应先遵守：

- `benchmarks/vertical-proma-test-benchmark-suite-standard.md`

并把仿真测试结果明确挂到对应 benchmark / results 文件对上。

## Global Rules

### 1. Real Service Rule

不得只用以下方式替代真实验收：

- 静态 HTML
- 纯 mock 数据
- 组件孤立渲染
- 只看页面截图
- 只做页面跳转
- 固定结果演示
- 预置成功样例

### 2. Agent Coverage Rule

只要该产品包含 agent、模型、provider、tool execution 或 runtime orchestration，就必须在测试中覆盖：

- agent 真实参与执行
- agent 输出真实返回到工作区
- agent 导致的状态变化、产物变化或中断变化

未覆盖以上链路，不得宣称 agent 已被验证。

### 3. Visible Change Rule

在同一任务流中，只要用户执行了一个真实动作，界面就应出现可解释变化。

真实动作包括但不限于：

- 提问
- 发送
- 运行
- 重试
- 审批
- 恢复
- 发布
- 切换 provider / model / agent

可解释变化包括但不限于：

- 新消息出现
- 状态从 `idle` 变为 `running / blocked / completed / failed`
- 新 artifact 出现
- approval 出现、消失或状态变化
- timeline 新增事件
- 错误信息出现
- 结果区域发生结构化更新

如果执行了真实动作，但截图前后几乎没有变化，应优先判定为异常信号，而不是通过信号。

应至少排查：

- 请求是否真正发到后端
- agent 是否真正执行
- 前端是否真正订阅更新
- 结果是否被渲染到不可见区域
- 页面是否仍停留在静态假数据

### 4. Playwright Plus Log Rule

每条仿真链路都必须同时保留两类证据：

- Playwright 侧证据：点击、输入、截图、可见文本、可见状态
- 日志侧证据：后端日志、runtime log、event log、trace、agent 执行记录

两类证据必须一起判断。

不允许：

- 只因 Playwright 看起来点通了就判定通过
- 只因日志显示成功就判定通过

只有当“用户侧可见变化”和“系统侧真实执行”彼此对得上时，才可记为有效验证。

### 5. No Fake Result Rule

如果系统当前没有真实数据、真实检索结果、真实引擎响应或真实 agent 输出：

- 优先报错
- 优先暴露缺失依赖
- 优先显示空状态

不要：

- 显示固定答案
- 显示预埋 demo 结果
- 显示与当前问题无关的好看内容

目标是暴露问题，不是营造 demo 幻觉。

### 6. Long-Question Benchmark Rule

每次仿真真实使用测试，除了步骤记录外，还应显式说明本次是否属于“长问题 benchmark”。

如果属于，则：

- 题目必须来自用户画像与任务族，而不是临时凑一句长 prompt
- 问题里至少应同时包含任务目标、约束、失败条件、后续动作、真实性要求中的 3 类以上
- 不能只交短 prompt 的执行结果
- 必须逐题回填，不得只写总评

统一规则参考：

- `benchmarks/vertical-proma-long-question-benchmark-standard.md`

## Record Header

```md
# 仿真测试记录

- 项目：
- 测试类别：`功能 / 易用性 / 界面`
- 对应 benchmark 文件：
- 对应 results 文件：
- 测试日期：
- 测试人：
- 前端服务地址：
- 后端服务地址：
- 运行环境：
- provider / model / agent 配置：
- 测试前置数据：
- 仿真任务名称：
- 真实任务目标：
```

## Task Definition

```md
## 任务定义

- 用户是谁：
- 用户此时想完成什么：
- 为什么这是一个真实任务，而不是演示动作：
- 预期最短完成路径：
- 关键中断点：
- 关键产物：
- 是否属于长问题 benchmark：
- 如果是，对应 benchmark 题号：
```

## Step Template

每一步都必须单独记录。

```md
## Step N

- 用户目标：
- 执行动作：
- 用户输入的具体问题：
- 预期系统反应：
- Playwright 观察到的界面变化：
- 日志 / trace 观察到的系统变化：
- 两者是否一致：
- 如不一致，初步怀疑点：
- 结果是否可证明来自当前真实请求：
- 实际界面变化：
- 实际状态变化：
- 实际输出变化：
- 截图文件：
- 哪些行：
- 哪些不行：
- 是否足以继续下一步：
- 问题等级：`none / low / medium / high / blocker`
- 备注：
```

## What Counts As A Valid Step

一个步骤只有在下面条件成立时才算有效：

1. 动作基于真实服务执行
2. 动作不是纯页面浏览
3. 能指出至少一个可解释的界面变化、状态变化或输出变化
4. 能判断该变化是否支持下一步工作
5. Playwright 侧证据与日志侧证据基本一致
6. 输出结果可回指当前真实请求，而不是固定样例或来源不明的展示内容

如果步骤做完后只能说“页面看起来差不多”“按钮点了但没明显变化”，则该步骤默认不算有效验证。

## Required Scenario Set

每个项目至少应覆盖以下场景中的适用部分：

1. 新 session 创建与进入工作台
2. 在工作台内发起一次真实任务
3. agent 返回结果并继续交互
4. artifact 生成与查看
5. approval interrupt 与恢复
6. failure / recovery
7. provider / model / agent 配置影响真实执行结果

如果某项目不存在其中某类能力，应明确写“本项目不适用”以及原因。

## Final Summary Template

```md
## 总结

- 是否完成真实任务目标：
- 任务链路是否真实接通：
- agent 是否真实接通：
- Playwright 与日志证据是否一致：
- 哪些设计最有效：
- 哪些设计最无效：
- 最大阻塞点：
- 最大误导点：
- 建议优先修改项：
```

## Failure Rule

出现以下任一情况，整条链路不得记为通过：

- 没有拉起真实前端服务
- 没有拉起真实后端服务
- 没有覆盖真实 agent 链路
- 动作后没有可解释变化
- 结果无法支撑下一步
- 用户必须跳出主工作台才能完成核心任务
- 结果来自固定数据、预埋文案或演示样例

## Screenshot Naming Suggestion

建议截图名采用以下格式：

`<project>-<task>-step-<nn>-<action>-<state>.png`

例如：

- `quantflow-factor-research-step-01-open-session.png`
- `quantflow-factor-research-step-03-agent-running.png`
- `quantflow-factor-research-step-04-approval-blocked.png`
- `quantflow-factor-research-step-05-recovery-completed.png`

## Long-Question Result Block

如果本次记录属于长问题 benchmark，每题执行完后，还应附下面这段：

```md
## Long-Question Benchmark Result

- 题号：
- 实际输入原文：
- 是否真实执行：
- 页面变化：
- 日志 / trace / network 证据：
- 输出内容摘要：
- 内容复杂度是否匹配问题复杂度：
- 是否疑似假交互：
- 是否疑似平台外代做：
- 截图文件：
- 结论：`通过 / 部分通过 / 失败`
- 失败点或风险：
```
