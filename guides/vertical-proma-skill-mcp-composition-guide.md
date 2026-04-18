# Vertical PROMA Skill MCP Composition Guide

## Goal

这份文档专门解决“平台装配时如何编译 `Skill + MCP`”这个问题。

它偏构建侧，不偏测试侧，也不偏单项目排障侧。

如果你要看：

- 产品使用视角：去 `vertical-proma-skill-mcp-product-usage-guide.md`
- 测试防呆视角：去 `vertical-proma-acceptance-test-matrix.md`
- 单项目问题账本：去 `2026-04-11-quantflow-test-issue-ledger.md`

下面继续回答一个反复出现的误区：

- 选了很多 `Skill`
- 接了很多 `MCP`
- 页面也做出来了

但最后做出来的并不是一个真正可用的平台，只是一个看起来很热闹的拼装壳子。

所以这里要把 `Skill + MCP` 的关系写死成系统规则，而不是项目临时口头说明。

## One-Sentence Rule

`Skill` 管“这类事怎么做”，`MCP` 管“通过什么去做”，平台管“把它编译成谁能用、怎么验真、怎么继续做下去的产品”。

## What Each Layer Owns

### Skill Owns

- task family 语义
- 常见用户意图
- 标准操作顺序
- 产物偏好
- 默认测试口径
- 常见失败提醒

`Skill` 不拥有：

- 真实执行状态
- provider 是否真的可用
- 页面最终导航
- 最终审批边界

### MCP Owns

- 外部系统连接
- 工具调用入口
- 数据读写入口
- provider / engine 绑定
- 运行时返回

`MCP` 不拥有：

- 用户画像
- 业务目标
- 页面主工作流
- 结果表达逻辑

### Platform Compiler Owns

- persona -> task family 映射
- task family -> runtime 映射
- runtime -> presentation 映射
- acceptance / evidence 模板
- supportStatus 标注

## Recommended Product Form

默认产品表达应是：

- 左边：用户工作对象
- 中间：主交互与主结果区
- 下方：继续提问或继续动作入口
- 右上或右侧：模型、provider、agent、数据源、日志/trace 检查位

不是：

- 左边全是后台对象页
- 中间只有统计卡片
- 底部状态栏塞满内部对象名字

## Three User Modes

### 1. Business User

他不该看到：

- MCP 名称
- capability registry 结构
- session transport 术语

他应该看到：

- 我连的是哪个模型
- 我连的是哪个数据源
- 我现在能做哪些业务动作
- 这个结果是不是刚才那个动作产生的

### 2. Operator / Tester

他应该能看到：

- 当前动作走了哪个 skill
- 命中了哪个 MCP
- 关键日志和 trace
- supportStatus 是 `real / partial / planned`

### 3. Builder

他应该能配置：

- 选哪些 skill
- 选哪些 MCP
- 哪些对象上浮成一级导航
- 哪些能力是默认可见
- 哪些能力只是调试可见

## Test Rule Written Into The System

后续只要平台提到“已接通”“已完成”“已支持”，就必须能提供下面四类证据：

1. 真实用户动作
2. 可解释的页面变化
3. 对应的日志 / trace / event 变化
4. 结果来源能回指真实 runtime

四者缺一，不得记为通过。

## Strict Prohibitions

### 1. No Mock Result Masquerading As Real

- 固定样例
- 预填答案
- 假数据卡片
- 随机生成但没有真实来源的结论

都不能按真实能力通过。

### 2. No One-Click Sweep As Real Testing

- 扫页
- 扫按钮
- 扫 badge
- 扫卡片

不能代替真实任务流测试。

### 3. No Off-Platform Solving

agent 自己在平台外把事做完，再把结果塞回页面，这是最需要明确禁止的。

只要结果不是由声明中的 `Skill + MCP + runtime` 链路产出，就不能算平台能力。

## How To Compile Skill + MCP

### Step 1. Compile Skill

先提取：

- 用户画像
- 任务族
- 产物类型
- 默认流程
- 默认风险

### Step 2. Compile MCP

再提取：

- 可执行动作
- 输入输出 contract
- 数据与服务依赖
- 失败模式
- 日志观测点

### Step 3. Join At Runtime Matrix

把前两者编译到：

- 哪类任务能执行
- 哪类任务只能部分执行
- 哪类任务必须报错
- 哪类任务需要人工审批

### Step 4. Generate Presentation

最后才决定：

- 左栏放哪些业务对象
- 中间显示哪些过程和结果
- 底部输入如何继续任务
- 右侧如何看运行依据

## Copywriting Rule

所有底部状态、侧边状态、角标状态都必须优先使用用户语言。

禁止默认使用：

- Session connected
- capability loaded
- registry ready

优先使用：

- 已连接模型
- 已连接行情数据
- 已连接检索
- 已连接策略执行
- 当前结果来自本次真实分析

## Default Acceptance Hook

建议所有 Vertical 项目在接入时都直接引用：

- `/Users/cheyuanxi/Desktop/vertical-proma-docs-2026-04-07/benchmarks/vertical-proma-acceptance-test-matrix.md`
- `/Users/cheyuanxi/Desktop/vertical-proma-docs-2026-04-07/guides/vertical-proma-quickstart-checklist.md`
- `https://github.com/ErlichLiu/Proma`

把 `Skill + MCP` 的拼装、验真、展示统一纳入同一套接入标准。
