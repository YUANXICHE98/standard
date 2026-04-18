# Vertical PROMA Test Benchmark Suite Standard

## Goal

这份文档解决一个常见混乱：

- 大家知道要测
- 也知道要做 benchmark
- 但不知道 benchmark 到底该怎么分层
- 不知道测试问题怎么分类
- 不知道结果页应该怎么和 benchmark 一一对应

所以这份标准定义的是所有 `Vertical PROMA` 项目的通用测试编排规则。

它不替代：

- `benchmarks/vertical-proma-acceptance-test-matrix.md`
- `benchmarks/vertical-proma-simulation-test-template.md`
- `benchmarks/vertical-proma-long-question-benchmark-standard.md`

而是给这些文档补上统一母规则：

- 测试必须分类
- 每类测试都要有专属 benchmark
- 每类 benchmark 都要有对应 results 页
- 测试问题或测试负载必须按类别构建，不得混成一锅

结果字段标准统一参考：

- `benchmarks/vertical-proma-test-result-field-standard.md`

## Mandatory Rule

以后凡是 `Vertical PROMA` 项目做正式测试，至少要按下面 6 类拆开：

1. 功能测试
2. 性能测试
3. 兼容性测试
4. 安全测试
5. 易用性测试
6. 界面测试

每一类都必须满足：

- 有独立 benchmark 文件
- 有独立 results 文件
- 有清楚的测试对象和通过标准
- 有清楚的测试问题或测试场景构建规则

不允许：

- 用一个大杂烩文档把六类测试混写
- 用“跑过一些测试”替代分类 benchmark
- 用功能测试结果冒充易用性或界面测试结果
- 用静态页面检查冒充功能链路测试
- 用一次长问题测试冒充完整性能或安全测试

## Benchmark Pair Rule

每类测试都必须成对出现：

- benchmark 定义页
- results 回填页

推荐文件命名：

- `benchmarks/<project>-functional-benchmark.md`
- `benchmarks/<project>-functional-benchmark-results.md`
- `benchmarks/<project>-performance-benchmark.md`
- `benchmarks/<project>-performance-benchmark-results.md`
- `benchmarks/<project>-compatibility-benchmark.md`
- `benchmarks/<project>-compatibility-benchmark-results.md`
- `benchmarks/<project>-security-benchmark.md`
- `benchmarks/<project>-security-benchmark-results.md`
- `benchmarks/<project>-usability-benchmark.md`
- `benchmarks/<project>-usability-benchmark-results.md`
- `benchmarks/<project>-ui-benchmark.md`
- `benchmarks/<project>-ui-benchmark-results.md`

如果项目还要做长问题专项，可以继续单独保留：

- `benchmarks/<project>-long-question-benchmark.md`
- `benchmarks/<project>-long-question-benchmark-results.md`

但长问题 benchmark 不等于全部测试类别。

它通常主要落在：

- 功能测试
- 易用性测试
- 界面测试

必要时会部分覆盖：

- 安全测试

通常不替代：

- 性能测试
- 兼容性测试

## Conversation-Native Agent Rule

如果一个项目对外主张的是：

- 用户在对话框里现场创建
- agent 通过自然语言组织能力
- 不靠工程师预先配好所有对象

那么整套 benchmark 还要额外遵守下面母规则：

### 1. 主入口必须是对话

测试主证据必须来自：

- 用户在真实输入框里的自然语言输入
- 输入后真实发生的页面变化
- 与这次输入对应的日志 / trace / network

配置页、管理页、渠道页、模板页只应承担：

- 补充配置
- 状态可视化
- 审批确认
- 历史查看

不能反过来成为“创建能力”的主入口。

### 2. 预填不算 agent 创建

下面这些都不能单独算通过：

- 预先写好渠道再让 agent 只引用
- 预先写好模板再让 agent 只选中
- 预先把颜色、布局、对象骨架写死
- 预先把 prompt 和参数固化到测试脚本

这些最多只能算：

- 基础素材准备完成
- 配置管理可用
- 后台接口可用

不能算“对话式 agent 创建能力通过”。

### 3. 后台直打不能冒充前台能力

允许做：

- API 链路验证
- 后端 workflow 验证
- runtime truth 验证

但必须和“对话框现场创建”分开记账。

如果某项结果来自：

- 直打 workflow API
- 直接写 session / turn
- 直接插入 artifact / draft
- 脚本预生成对象

则必须明确标记为：

- `backend-path verified`
- `not conversation-native verified`

### 4. 常见模板只应是可扩充素材

对话式产品可以预置：

- 常见策略骨架
- 常见卡片框架
- 常见配色方案
- 常见对象 schema

但 benchmark 要测的是：

- 用户能否在对话里要求扩充、改色、改结构、重组
- agent 是否真把模板当素材继续生成，而不是只把预制结果拿出来
- 结果是否留下真实对象、artifact、draft、registry mutation 或渲染证据

### 5. 结果页必须区分三类结论

对于任何“创建型任务”，results 至少要区分：

1. `conversation-native pass`
2. `backend-only pass`
3. `template-only / prefilled-only fail`

## Test Category Definition

### 1. 功能测试

目标：

- 验证真实功能链路是否存在
- 验证对象生命周期是否闭环
- 验证 agent / runtime / tool / artifact / approval 是否真实工作

测试问题构建重点：

- 从真实任务目标出发
- 问题应包含业务对象、动作、失败条件、后续动作
- 必须覆盖多阶段链路，不能只问单个按钮

典型 benchmark 单元：

- 新建 session 并进入工作台
- 发起真实任务
- 在对话框里现场创建或修改对象
- agent 执行
- artifact 生成
- approval / recovery
- publish / register / rollback

### 2. 性能测试

目标：

- 验证平台在真实负载下是否还能保持可用
- 验证响应时间、渲染延迟、事件流更新、长链路稳定性

测试问题构建重点：

- 不是只写一句“测性能”
- 要构建负载场景
- 要声明并发、数据量、链路长度、持续时间、允许阈值

典型 benchmark 单元：

- 首屏加载耗时
- 第一次真实任务响应时间
- 长对话 / 长 timeline 滚动稳定性
- 多 artifact / 多 message / 多 trace 情况下的渲染性能
- 并发 session / 并发 run 情况下的事件延迟

### 3. 兼容性测试

目标：

- 验证平台在不同运行环境、依赖条件、对象类型、provider / model / MCP 组合下是否仍然行为一致

测试问题构建重点：

- 问题要明确“变的是哪一层”
- 例如浏览器、系统、provider、model、数据对象、market、文件格式
- 要写清楚哪些差异属于可接受，哪些属于不兼容

典型 benchmark 单元：

- Chromium / WebKit / Electron 差异
- 不同 provider / model 通道切换
- 不同 MCP 可用性组合
- 不同对象类型或市场类型支持范围
- package / manifest / capability version 兼容性

### 4. 安全测试

目标：

- 验证平台不会因为测试路径而泄露边界、权限、隔离或秘密

测试问题构建重点：

- 不是写渗透术语堆砌
- 要从“真实用户可能如何越界、误用、误导系统”去构建
- 要明确禁止行为和预期拒绝方式

典型 benchmark 单元：

- workspace 隔离
- session 隔离
- working memory 隔离
- handoff 后权限变化
- 跨对象越权访问
- 未配置 secret 时是否老实报错
- UI 是否把内部 secret / path / token 暴露给用户

### 5. 易用性测试

目标：

- 验证真实用户是否知道下一步做什么
- 验证系统是否帮助用户继续，而不是只给一堆状态

测试问题构建重点：

- 必须先写用户画像
- 问题按用户任务族构建，不按工程对象构建
- 必须判断用户是否能自然继续下一步

典型 benchmark 单元：

- 首次进入是否知道从哪里开始
- 用户是否自然知道“直接在对话框里说需求”而不是被迫先配后台
- 一次失败后能否知道怎么恢复
- 澄清流程是否自然
- 错误提示是否讲人话
- 任务完成后系统是否给出可继续动作

### 6. 界面测试

目标：

- 验证界面是否把真实状态、真实结果和真实下一步动作正确呈现出来

测试问题构建重点：

- 不是只看美观
- 必须结合真实动作和真实状态变化
- 必须确认输入框就是主工作入口，而不是摆设
- 必须检查截图是否随着动作发生可解释变化

典型 benchmark 单元：

- 中心工作线程是否始终清楚
- 发送后页面是否出现可解释变化
- running / blocked / completed / failed 是否易区分
- artifact / trace / approval 是否出现在用户看得见的位置
- 标签文案是否是人话

## Benchmark Construction Rule

### 功能 / 易用性 / 界面

这三类默认都必须构建“测试问题”。

问题至少应来自下面两层：

- 用户画像
- 任务族

不要直接从 API 名或对象名倒推问题。

### 性能 / 兼容性 / 安全

这三类不一定都以自然语言问题为主。

但也必须构建“测试单元”。

测试单元至少要写清楚：

- 场景目标
- 输入或触发方式
- 负载或变体条件
- 预期阈值或预期拒绝行为
- 证据来源

换句话说：

- 有些类构建的是“用户问题”
- 有些类构建的是“测试场景 / 负载脚本 / 差异矩阵 / 越界动作”

但它们都必须被显式编入 benchmark。

## Benchmark Question Classification Rule

对于需要测试问题的类别，至少要给每道题加上分类标签。

推荐字段：

- `题号`
- `测试类别`
- `题目类型`
- `用户画像`
- `任务族`
- `是否长问题`
- `是否需要 Playwright + 日志联合验证`
- `是否需要澄清`
- `是否要求失败即报错`

其中：

- 功能测试默认应覆盖真实链路、多阶段、失败条件
- 易用性测试默认应覆盖首次使用、澄清、错误恢复、继续动作
- 界面测试默认应覆盖动作后截图变化、状态展示、布局和文案理解

## Result Page Correspondence Rule

每个 results 页必须只服务一个 benchmark 文件。

results 页头部必须写清楚：

- 对应 benchmark 文件路径
- 测试类别
- 执行环境
- 证据位置

results 页内每条结果都必须能回指 benchmark 的题号或场景号。

不允许：

- benchmark 和 results 对不上号
- 一个结果页混装多类测试结果而不标清来源
- 只写总评，不逐条回填

## Recommended Suite Index

推荐每个项目再有一个总索引文件，例如：

- `benchmarks/<project>-benchmark-suite-index.md`

内容至少包含：

- 六类 benchmark 文件路径
- 六类 results 文件路径
- 当前是否已执行
- 当前是否通过
- 缺失项

这样别的模型或测试执行者不会再把测试入口搞混。

## Minimum Fields Per Benchmark File

每个 benchmark 文件至少要写：

- 目标
- 适用范围
- 前置依赖
- 测试类别
- 构建规则
- 执行规则
- 结果回填文件
- 通过标准
- 失败判定

## Minimum Fields Per Results File

每个 results 文件至少要写：

- 对应 benchmark 文件
- 执行时间
- 执行模型 / 执行人
- 真实环境说明
- 每题或每场景结果
- 证据
- 总评
- 最严重问题
- 建议优先修复项

## Relationship With Existing Benchmark Docs

现有文档默认按下面关系理解：

- `vertical-proma-acceptance-test-matrix.md`
  定义“必须测哪些大项”
- `vertical-proma-simulation-test-template.md`
  定义“仿真真实使用链路怎么记”
- `vertical-proma-long-question-benchmark-standard.md`
  定义“长问题 benchmark 怎么设计”
- `vertical-proma-long-question-benchmark-template.md`
  定义“长问题 benchmark 母版”
- `vertical-proma-long-question-benchmark-results-template.md`
  定义“长问题结果页母版”
- 本文档
  定义“整个测试套件该怎么分类、成对、编排”

## Hard Failure Rule

如果一个项目没有把测试分类、benchmark 文件和 results 文件对应起来：

- 不得宣称“测试已经体系化”
- 不得宣称“验收已经完整”
- 不得把少量功能测试包装成整体质量验证
