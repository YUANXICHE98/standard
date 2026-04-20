# Vertical PROMA Quickstart Checklist

> **文档定位**：这是"执行清单版"（~400行），适合执行者边做边勾选。
>
> 概述版见 `guides/vertical-proma-adoption-guide.md`
>
> 详细实施手册见 `guides/vertical-proma-adoption-playbook.md`

## Goal

这份文档是"一键建立"的入口。任何业务接入 VERTICAL PROMA 时，必须按此 checklist 逐项执行，否则会漏掉关键功能。

## 问题根源

**为什么容易漏掉关键项？**

1. **文档分散**：adoption-playbook、acceptance-test-matrix、canonical-data-model 分布在不同文件，执行时容易只看模板而忽略验收标准
2. **顺序不强制**：文档有推荐阅读顺序，但没有"必须按此执行"的强制约束
3. **验收后置**：往往做完才想起来验收，而不是边做边对照

## 必须遵守的原则

### 1. 先看验收标准，再动手

不要从 kernel-manifest-template 开始写，先看 acceptance-test-matrix 知道最终要过哪些测试。

### 2. 按 Work Package 顺序执行，不要跳过

每个 WP 都有明确的前置依赖，跳过会导致后续功能无法正常工作。

### 3. 每完成一个 WP，立即对照验收标准

不要等到最后才验收，每个 WP 完成后立即跑对应的测试。

### 4. 实现顺序服从 family 依赖，不服从行业名顺序

不要按“科研做一套、知识图谱做一套、写本子再做一套”的方式推进。

正确顺序是：

1. 先补 `shared shell`
2. 再补 `vertical kernel`
3. 再落 `domain variant`
4. 最后接 `task prompt / UI copy / 当前任务交互`

判断标准：

- 跨 family 都需要的对象，先做
- 只在某个 family 内变化的规则，后做
- 只跟某个具体任务相关的内容，最后做

如果把这条顺序反过来，就会出现：

- 每个业务都各自实现 session / approval / trace
- family 本来该共享的 runtime 被按行业名拆碎
- prompt 和 UI 文案反过来定义系统边界

这条规则的理论依据，见：

- `mappings/vertical-proma-business-family-classification.md`
- `mappings/vertical-proma-business-family-proma-mapping-matrix.md`
- `project-docs/2026-04-07-vertical-proma-boundary-standard.md`

### 5. 先定用户画像，再定测试问题

不要先让模型随便想测试问题。

必须先明确：

- 谁在用
- 真实任务是什么
- 用户会怎样开口
- 用户能接受什么失败

没有用户画像，就不要开始真实验收。

### 6. 先定工作对象，再画页面

不要先做 `Dashboard / Sessions / Runs / Events` 再回头猜业务。

必须先明确：

- 左栏的一级对象到底是什么
- 中间主要承接什么结果
- 底部输入是为了继续什么任务
- 右上角或右侧到底承接哪些配置与检查

如果页面词汇主要是内部对象名，而不是用户工作对象名，说明方向已经歪了。

### 7. Skill + MCP 先划边界，再接前端

必须先定义：

- 哪些由 `Skill` 负责语义和流程
- 哪些由 `MCP` 负责执行和数据
- 哪些由平台编译器负责展示与验真

终端用户默认不直接面对 `MCP` 名称。

### 8. 不允许“平台没做，agent 偷做”

如果结果来自隐藏能力、外部临时推理、或平台声明之外的链路，就不能记到平台能力里。

宁可报错，也不要假装平台已经接通。

---

## Phase 0: 准备工作

### 0.1 阅读核心文档

按顺序阅读：

| 序号 | 文档 | 状态 |
|------|------|------|
| 1 | `standards/vertical-proma-boundary-standard.md` | [ ] |
| 2 | `architecture/vertical-proma-canonical-data-model.md` | [ ] |
| 3 | `guides/vertical-proma-adoption-playbook.md` | [ ] |
| 4 | `benchmarks/vertical-proma-acceptance-test-matrix.md` | [ ] |
| 5 | `templates/vertical-proma-kernel-manifest-template.md` | [ ] |

### 0.2 准备业务信息

收集以下信息：

| 信息项 | 说明 | 已填写 |
|--------|------|--------|
| 业务名称 | | [ ] |
| 目标用户 | | [ ] |
| 核心任务 | 至少 3 个 | [ ] |
| 高风险操作 | | [ ] |
| 需要的能力类型 | factor/strategy/model 等 | [ ] |
| Session Profile | 至少 1 个 | [ ] |

### 0.3 先补三张表，再开工

| 表名 | 最低要求 | 已填写 |
|------|----------|--------|
| 用户画像表 | 至少 3 类真实用户 | [ ] |
| 任务族表 | 每类用户至少 3 个真实任务 | [ ] |
| Skill-MCP 边界表 | 写清语义层、执行层、展示层分工 | [ ] |

### 0.4 真实服务前提检查

开始前必须确认：

- [ ] 真实前端服务已拉起
- [ ] 真实后端服务已拉起
- [ ] provider / model / MCP / data source 的真实可用状态已确认
- [ ] 关键配置已前置暴露，未完成配置时平台不会直接进入主问答
- [ ] 已存在稳定的配置回看位置，用户之后能看见自己当前到底接了什么
- [ ] 当前不是 mock 页面、固定样例页或演示兜底页
- [ ] 验收记录中已写明是否对照 `https://github.com/ErlichLiu/Proma`

---

## Phase 1: WP1 Boundary

**目标**：区分 shared shell 和 vertical kernel

### 1.1 交付物

| 交付物 | 文件路径 | 状态 |
|--------|----------|------|
| Kernel Manifest | `vertical-kernel/manifest.md` | [ ] |
| 边界决策矩阵 | 哪些是 shell，哪些是 kernel | [ ] |

### 1.2 验收标准

- [ ] 任意一个需求都能归类到 shell / kernel / presentation / integration
- [ ] manifest.md 包含完整的 Identity、Domain Boundaries、Entities
- [ ] non-goals 明确写出
- [ ] 已写清用户工作对象，不允许只剩后台对象
- [ ] 已写清 Skill 与 MCP 的边界，不允许语义层和执行层混写

---

## Phase 2: WP2 Canonical Data Model

**目标**：建立 source of truth

### 2.1 交付物

| 对象 | 模型类型 | 状态 |
|------|----------|------|
| VerticalKernelManifest | persistent | [ ] |
| SessionManifest | runtime + persistent | [ ] |
| TurnEnvelope | runtime + persistent | [ ] |
| CapabilityRegistryEntry | persistent | [ ] |
| CapabilityDraft | persistent | [ ] |
| Artifact | persistent | [ ] |
| ArtifactState | persistent | [ ] |
| TraceEnvelope | runtime + persistent | [ ] |
| PendingApprovalState | runtime + persistent | [ ] |

### 2.2 验收标准

- [ ] 每个对象都明确了是 persistent / runtime / compiled
- [ ] 对象之间的关系图已建立
- [ ] 存储层已实现（至少是文件存储）

---

## Phase 3: WP3 Session Layer

**目标**：让所有 chat 都有稳定会话语义

### 3.1 交付物

| 交付物 | 说明 | 状态 |
|--------|------|------|
| Session Profile | 会话模板定义 | [ ] |
| Session Manifest | 运行时真相 | [ ] |
| Session Store | 持久化层 | [ ] |
| Session-Capability Binding | 能力绑定 | [ ] |
| Session Hooks | 生命周期钩子 | [ ] |
| TurnEnvelope | Turn 级上下文 | [ ] |

### 3.2 验收标准（必须全部通过）

- [ ] 新建 session 后，生成稳定 `sessionId`
- [ ] 切换 session 后，binding/context/policy 重新装配
- [ ] 刷新后，session manifest 恢复一致
- [ ] resume 后，pending approvals 和 binding 不丢

---

## Phase 4: WP4 Capability Layer

**目标**：让能力不是"名字"，而是"可绑定、可执行、可演化对象"

### 4.1 交付物

| 交付物 | 说明 | 状态 |
|--------|------|------|
| Capability Type Schema | 能力类型定义 | [ ] |
| Capability Registry | 能力注册表 | [ ] |
| Version Rule | 版本演化规则 | [ ] |
| Compatibility Rule | 兼容性规则 | [ ] |
| Dependency Rule | 依赖规则 | [ ] |

### 4.2 验收标准

- [ ] capability create / update / deprecate / replace 有稳定状态机
- [ ] 旧版本 capability 在旧 session 中仍可解析
- [ ] capability 的 origin、supportStatus、runtimeKinds 都有定义

---

## Phase 5: WP5 Capability Mutation

**目标**：把自然语言能力管理接通

### 5.1 交付物

| 交付物 | 说明 | 状态 |
|--------|------|------|
| Intent Parser | 解析用户意图 | [ ] |
| Operation Planner | 生成操作计划 | [ ] |
| Draft Compiler | 编译草案 | [ ] |
| Validator | 验证草案 | [ ] |
| Registry Writer | 写入注册表 | [ ] |
| Runtime Exposure | 暴露到运行时 | [ ] |

### 5.2 验收标准

- [ ] 对话中创建能力后，后续 turn/session 真能解析和调用
- [ ] draft 创建成功
- [ ] validate 失败时返回结构化错误
- [ ] register 后进入 registry

---

## Phase 6: WP6 Artifact Layer

**目标**：让输出不只是消息，而是可管理产物

### 6.1 交付物

| 交付物 | 说明 | 状态 |
|--------|------|------|
| Artifact Lifecycle | 生命周期管理 | [ ] |
| Artifact Templates | 产物模板 | [ ] |
| Publish Rule | 发布规则 | [ ] |
| Archive Rule | 归档规则 | [ ] |
| Supersede Rule | 替代规则 | [ ] |

### 6.2 验收标准

- [ ] artifact 从 created -> validated -> committed -> published 正常流转
- [ ] published artifact 不被无审批覆盖
- [ ] superseded artifact 仍可被旧 trace 回溯

---

## Phase 7: WP7 Approval And Recovery

**目标**：让高风险操作、失败、恢复、人工接管可控

### 7.1 交付物

| 交付物 | 说明 | 状态 |
|--------|------|------|
| Pending Approval State | 审批状态 | [ ] |
| Approval Decision Contract | 审批决策契约 | [ ] |
| Failure Envelope | 失败封装 | [ ] |
| Recovery Strategy | 恢复策略 | [ ] |

### 7.2 验收标准

- [ ] approval request 可查询
- [ ] approve / reject / revise / expire 都有确定后果
- [ ] blocked run 恢复后不会重复创建审批对象

---

## Phase 8: WP8 Observability

**目标**：建立可排查、可验真的过程链

### 8.1 交付物

| 交付物 | 说明 | 状态 |
|--------|------|------|
| Trace Envelope | 追踪封装 | [ ] |
| Event Stream | 事件流 | [ ] |
| 关联规则 | run/session/turn/artifact | [ ] |

### 8.2 验收标准

- [ ] 每个 run 至少生成一个 trace
- [ ] trace 能关联 session / turn / capability / artifact
- [ ] 能从 artifact 追到 run，再追到 session 和 turn
- [ ] 每个关键前端动作都能对应到日志 / trace / event 变化
- [ ] 若页面有变化但日志无变化，已按异常处理
- [ ] 若日志有变化但页面无变化，已按异常处理

---

## Phase 9: WP9 Packaging

**目标**：让 vertical 可以被导出、导入、迁移

### 9.1 交付物

| 交付物 | 说明 | 状态 |
|--------|------|------|
| Vertical Package Manifest | 包清单 | [ ] |
| Compatibility Checks | 兼容性检查 | [ ] |
| Import/Export Workflow | 导入导出流程 | [ ] |

### 9.2 验收标准

- [ ] export 生成 package manifest
- [ ] import 前会跑 compatibility checks
- [ ] import 后 capability types / session profiles 可被加载

---

## 最终验收（10 条必须全部通过）

| 序号 | 测试项 | 状态 |
|------|--------|------|
| 1 | 新会话创建，生成稳定 sessionId | [ ] |
| 2 | 会话切换，binding/context/policy 重新装配 | [ ] |
| 3 | 刷新恢复，session manifest 一致 | [ ] |
| 4 | 临时 turn override，只影响当前 turn | [ ] |
| 5 | capability draft -> validate -> register | [ ] |
| 6 | 旧版本 capability 兼容解析 | [ ] |
| 7 | branch / merge / handoff | [ ] |
| 8 | approval reject / revise / expire | [ ] |
| 9 | artifact publish / supersede | [ ] |
| 10 | runtime truth 校验 | [ ] |

### 前端真实使用补充门槛

- [ ] 至少先定义 3 类用户画像，再写测试问题
- [ ] 至少执行 3 条真实任务流，禁止一键扫页代替
- [ ] 每条任务流都基于复杂、具体、可继续追问的真实问题
- [ ] 如果平台需要补充信息，追问发生在平台当前 session 内，而不是由外部助手代问后回填
- [ ] 未完成配置时，平台会先显示配置阻塞，而不是让用户先提问再失败
- [ ] 每个关键动作后都能指出截图发生了什么变化
- [ ] 每个关键动作后都能指出日志发生了什么变化
- [ ] 页面变化与日志变化已明确核对是否一致
- [ ] 所有结果都能回指真实请求、真实服务、真实执行链路
- [ ] 不存在固定结果、模拟结果、演示兜底结果冒充真实能力
- [ ] 窗口放大、缩小、右侧面板展开收起后，主线程、结果区、输入区都跟随容器变化

---

## 常见遗漏项

以下是最容易被遗漏的功能：

1. **Session Store** - 只写了 Session Profile，没有持久化层
2. **TurnEnvelope** - 没有实现 Turn 级别的上下文封装
3. **Artifact Lifecycle** - 输出只是消息，没有生命周期管理
4. **Trace Envelope** - 没有关联链，无法追溯
5. **Approval State** - 高风险操作没有审批机制

## Checklist 使用方法

1. **打印或复制**本 checklist
2. **每完成一项**，立即打勾
3. **每完成一个 Phase**，运行对应的验收测试
4. **先做用户画像表、任务族表、Skill-MCP 边界表**
5. **所有 10 条最终验收通过**，且前端真实使用补充门槛全部满足，才算完成接入

---

## 文档改进记录

| 日期 | 改进内容 |
|------|----------|
| 2026-04-09 | 新增 quickstart-checklist，解决"容易漏掉关键项"的问题 |
