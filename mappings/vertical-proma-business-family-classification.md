# Vertical PROMA Business Family Classification

## Goal

这份文档的目的不是给行业贴标签，而是判断：

- 哪些业务应该视为同一类 `vertical family`
- 哪些只是同一 family 下的 `domain variant`
- 它们的共性基座和真正分叉点分别在哪里

## Core Rule

不要按行业名先分。

先看下面 6 项是否相近：

1. domain entities
2. artifact target
3. workflow graph
4. capability bundle
5. policy threshold
6. evaluation rubric

如果这 6 项整体接近，只是行业对象不同，更适合作为同一 family 下的 domain variant。

如果这 6 项里有多项明显不同，就更适合作为不同 family。

## Recommended Families

如果按 `Vertical PROMA` 需要承载的大多数世界业务做抽象，建议优先收敛成 6 个主 family：

1. `research-analysis`
2. `knowledge-engineering`
3. `content-authoring`
4. `case-and-service`
5. `transaction-and-record`
6. `execution-and-governance`

其中，当前你最直接覆盖的是前 3 类：

- `research-analysis`
- `knowledge-engineering`
- `content-authoring`

## Family 1: Research Analysis

### Included Domains

- 科研
- 水利研究
- 量化研究

### Core Nature

这类业务的核心是：

- 检索和补证
- 形成分析和判断
- 组织假设、结论和方案
- 生成研究型或分析型 artifact

### Typical Entities

- problem
- evidence
- hypothesis
- experiment
- dataset
- metric
- finding

### Typical Artifacts

- research plan
- literature review
- experiment design
- analysis report
- strategy memo
- evaluation summary

### Typical Workflow

- retrieve
- structure
- analyze
- compare
- conclude
- revise

### Typical Bundle

- retrieve
- browse
- summarize
- compare
- analyze
- structured export

### Typical Thresholds

- evidence insufficient -> revise or handoff
- high-stakes recommendation -> human review
- publish-ready report -> review-before-publish

### Typical Evaluation

- evidence coverage
- reasoning quality
- consistency between claim and evidence
- usefulness of recommendation

### Domain Variants

#### `general-scientific-research`

强调：

- hypothesis
- experiment
- literature synthesis

#### `hydrology-research`

强调：

- spatiotemporal signals
- stations / basins / hydrological entities
- mechanism constraints
- forecasting artifacts

#### `quant-research`

强调：

- signals / factors / strategies
- backtest artifacts
- risk metrics
- strategy review and governance

### Why These Stay In One Family

它们虽然领域对象不同，但 agent 内部组合方式很接近：

- 都以 evidence / signal synthesis 为中心
- 都以研究型 artifact 为中心
- 都需要 revise / compare / review
- 都不是以强副作用执行为主

所以更适合作为一个 family 下的多个 domain variant。

## Family 2: Knowledge Engineering

### Included Domains

- 知识图谱

### Core Nature

这类业务的中心不是分析结论，而是：

- 构造结构化知识对象
- 对齐 schema
- 校验 entity / relation
- 维护知识一致性与 provenance

### Typical Entities

- entity
- relation
- schema
- ontology
- mapping
- alignment candidate
- provenance record

### Typical Artifacts

- graph snapshot
- triples / facts
- ontology revision
- mapping report
- alignment result
- validation report

### Typical Workflow

- extract
- normalize
- disambiguate
- align
- validate
- commit

### Typical Bundle

- extract
- classify
- normalize
- align
- validate
- graph compile / export

### Typical Thresholds

- low-confidence alignment -> human review
- schema-breaking change -> approval
- graph publish -> validation gate

### Typical Evaluation

- schema consistency
- entity / relation correctness
- alignment precision
- provenance completeness

### Why This Is A Separate Family

它和 research-analysis 的根本区别在于：

- artifact 更结构化
- workflow 更像知识加工流水线
- evaluation 更强调一致性和可验证性
- agent 目标是构造知识对象，不是形成分析判断

## Family 3: Content Authoring

### Included Domains

- 写本子的
- 报告、方案、材料、申请书、讲稿等文档生产

### Core Nature

这类业务的核心是：

- 把已有目标、约束和素材编译成可交付文档
- 组织表达
- 修订与审稿

### Typical Entities

- brief
- audience
- outline
- draft
- section
- revision note
- publication target

### Typical Artifacts

- proposal
- report draft
- application material
- presentation script
- plan document

### Typical Workflow

- intake
- outline
- draft
- revise
- review
- publish

### Typical Bundle

- outline generation
- drafting
- rewriting
- style adjustment
- consistency review
- export

### Typical Thresholds

- externally shared document -> review-before-publish
- policy-sensitive wording -> human review
- missing required sections -> stop or revise

### Typical Evaluation

- structure completeness
- audience fit
- clarity
- consistency
- publish readiness

### Why This Is A Separate Family

它和 research-analysis 的关键区别在于：

- 重心是成稿质量，不是研究判断质量
- workflow 是起草-修订-审稿闭环
- artifact 直接面向交付文档
- evaluation 更偏表达和发布质量

## Family 4: Case And Service

### Included Domains

- case 处理
- customer / client 服务
- ticket / 工单协同
- 法务案件跟进
- 医疗支持流程
- 项目交付协同

### Core Nature

这类业务的核心是：

- 围绕单个 case / customer / ticket / project 持续推进
- 处理状态、协同、责任、反馈和闭环

### Typical Entities

- case
- customer
- ticket
- request
- assignee
- status
- note
- escalation

### Typical Artifacts

- case summary
- service record
- resolution note
- escalation package
- delivery update

### Typical Workflow

- intake
- classify
- assign
- process
- escalate
- resolve
- close

### Typical Bundle

- intake structuring
- summarization
- rule lookup
- case routing
- response drafting
- status update

### Typical Thresholds

- SLA risk -> escalate
- low-confidence resolution -> human review
- sensitive case -> approval or supervisor review

### Typical Evaluation

- resolution correctness
- response timeliness
- escalation appropriateness
- closure quality

### Why This Is A Separate Family

它和前 3 类的区别在于：

- 核心对象是 case / customer / ticket，而不是研究对象、知识对象或文档对象
- workflow 是状态推进和协同闭环
- evaluation 更看处理闭环和服务质量

## Family 5: Transaction And Record

### Included Domains

- 表单处理
- 记录录入
- 对账
- 审批录入
- 归档
- 发布登记

### Core Nature

这类业务的核心是：

- 结构化记录处理
- 表单、台账、审批、归档等流程化事务

### Typical Entities

- record
- form
- ledger
- approval item
- reconciliation item
- archive entry

### Typical Artifacts

- filled form
- record entry
- approval log
- reconciliation report
- archive package

### Typical Workflow

- intake
- validate
- enrich
- reconcile
- approve
- record
- archive

### Typical Bundle

- extraction
- field validation
- normalization
- reconciliation
- structured writeback
- audit export

### Typical Thresholds

- missing required field -> stop
- record mismatch -> review
- final archive / publish -> approval gate

### Typical Evaluation

- field completeness
- record correctness
- reconciliation accuracy
- audit trace completeness

### Why This Is A Separate Family

它和 case-and-service 的区别在于：

- 中心不是持续协同的 case，而是结构化事务和记录本身
- workflow 更偏 validate / reconcile / archive
- evaluation 更偏记录正确性与审计性

## Family 6: Execution And Governance

### Included Domains

- 外部动作执行
- 变更、发布、运维
- 审批、回滚、治理
- 强副作用执行流程

### Core Nature

这类业务的核心是：

- 对外部系统产生真实副作用
- 需要强审批、强审计、强恢复、强回滚

### Typical Entities

- change request
- execution plan
- target system
- approval object
- rollback plan
- governance rule

### Typical Artifacts

- execution plan
- change record
- approval packet
- rollback record
- verification report

### Typical Workflow

- plan
- approve
- execute
- verify
- rollback or finalize

### Typical Bundle

- plan synthesis
- validation
- approval handling
- controlled execution
- verification
- rollback support

### Typical Thresholds

- side effect -> approval-required
- production target -> human review
- unsafe verification signal -> rollback or stop

### Typical Evaluation

- execution safety
- rollback readiness
- verification completeness
- governance compliance

### Why This Is A Separate Family

它和其他 family 的最大区别在于：

- 强副作用
- 强治理
- 强恢复与回滚
- agent 的正确性不只是“说得对”，而是“执行得安全”

## Shared Shell Across Families

这 6 个 family 虽然不同，但都可以稳定共用：

- session
- turn
- approval
- artifact lifecycle
- trace
- capability execution
- agent orchestration
- renderer object model

## Difference Matrix

| Dimension | Research Analysis | Knowledge Engineering | Content Authoring | Case And Service | Transaction And Record | Execution And Governance |
|---|---|---|---|---|---|---|
| primary goal | 分析与判断 | 结构化知识构建 | 文档生产与交付 | case 处理与协同闭环 | 结构化事务与记录处理 | 安全执行与治理 |
| typical artifact | report / plan / evaluation | graph / mapping / validation | proposal / draft / script | case summary / resolution | form / record / archive | change / rollback / verification |
| workflow center | evidence synthesis | extract-align-validate | outline-draft-revise | intake-assign-resolve | validate-reconcile-record | plan-approve-execute-verify |
| main bundle | retrieve + analyze | extract + align + validate | draft + rewrite + review | intake + routing + response | extraction + validation + writeback | validation + approval + execution |
| strongest threshold | evidence / review | validation / schema gate | review / publish gate | escalation / supervisor review | mismatch / archive gate | approval / rollback / stop |
| main evaluation | reasoning quality | structural correctness | draft quality | closure quality | record correctness | execution safety |

## Current Focus Mapping

你当前提到的主要业务映射如下：

- 科研 -> `research-analysis`
- 水利研究 -> `research-analysis`
- 量化研究 -> `research-analysis`
- 知识图谱 -> `knowledge-engineering`
- 写本子的 -> `content-authoring`

也就是说：

- 当前直接重点覆盖前 3 个 family
- 后 3 个 family 主要是为了让通用方法包对世界上更大范围的业务成立

## What Should Not Be Split Too Early

在当前范围里，下面这些不建议一开始就拆成独立 family：

- 水利
- 量化
- 一般科研

更合理的做法是：

- 先归到 `research-analysis`
- 再在 kernel manifest 层做 domain specialization

## Recommended Structure For Current Scope

```md
- research-analysis
  - general-scientific-research
  - hydrology-research
  - quant-research

- knowledge-engineering
  - knowledge-graph

- content-authoring
  - proposal-writing
  - report-authoring
  - material-authoring

- case-and-service
  - customer-service
  - project-delivery
  - legal-case-support

- transaction-and-record
  - form-processing
  - reconciliation
  - archive-recording

- execution-and-governance
  - change-governance
  - release-operations
  - controlled-execution
```

## Acceptance

一个业务分类如果要被认为合理，至少应满足：

1. 同一 family 下的 workflow graph 足够相近
2. 同一 family 下的 artifact target 足够相近
3. 同一 family 下的 capability bundle 组合方式足够相近
4. 同一 family 下的 evaluation rubric 可以共享大框架
5. 只有 domain entities 和局部规则不同，而不是整套 agent logic 都不同
