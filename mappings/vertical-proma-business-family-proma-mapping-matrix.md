# Vertical PROMA Business Family To PROMA Mapping Matrix

## Goal

这份文档不是再做一遍业务分类，而是把 `business family` 正式映射到 `PROMA` 基座。

它回答：

- 每个 business family 在 `PROMA` 上哪些是 shared shell 常量
- 哪些是 vertical kernel 变量
- runtime / capability / approval / artifact / UI 的典型对应关系是什么

## Baseline Rule

凡是本矩阵里涉及 `PROMA` 对齐判断的地方，默认都以最新上游 GitHub 版本为基线：

- `https://github.com/ErlichLiu/Proma`

如果某次矩阵评审使用固定 tag / commit，而不是最新版本，必须显式记录。

## Reading Rule

这张矩阵不能单独读。

建议与下面文档配套阅读：

- `mappings/vertical-proma-business-family-classification.md`
- `standards/vertical-proma-boundary-standard.md`
- `architecture/vertical-proma-agent-kernel-composition-standard.md`
- `templates/vertical-proma-kernel-manifest-template.md`

## Matrix

| Business Family | Business Goal | Typical Artifacts | Typical Workflow Shape | Default Runtime Tendency | Shared Shell Constants | Vertical Kernel Variables | Typical Capability Bundle | Approval / Threshold Profile | Evaluation Focus | UI Emphasis | PROMA Mapping Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `research-analysis` | 检索、分析、判断、形成方案和研究型产物 | report / plan / experiment design / strategy memo | retrieve -> structure -> analyze -> compare -> conclude -> revise | `chat + agent hybrid` | session / turn / artifact lifecycle / trace / review gate / capability execution | evidence schema / hypothesis model / artifact schema / workflow stages / domain metrics | retrieve + summarize + compare + analyze + export | high-stakes recommendation review / publish review / evidence insufficiency handoff | reasoning quality / evidence coverage / usefulness | session + artifact + evidence timeline | 最接近 `PROMA` 的研究、分析、长链调研与结果沉淀场景 |
| `knowledge-engineering` | 构造和维护结构化知识对象 | graph snapshot / triples / ontology revision / mapping report | extract -> normalize -> disambiguate -> align -> validate -> commit | `agent-first` | session / capability execution / artifact lifecycle / validation gate / trace / approval hook | entity schema / relation schema / ontology constraints / alignment workflow / provenance rules | extract + classify + normalize + align + validate + graph export | low-confidence alignment review / schema-breaking approval / publish validation gate | structural correctness / alignment precision / provenance completeness | artifact + validation + provenance detail | 更偏结构加工和 schema 校验，不是纯分析型问答 |
| `content-authoring` | 把目标和素材编译成可交付文档 | proposal / draft / script / material package | intake -> outline -> draft -> revise -> review -> publish | `chat-led with agent review loops` | session / artifact lifecycle / review gate / trace / versioning | audience model / outline schema / section rules / style policy / publication rule | outline + draft + rewrite + consistency review + export | publish review / wording sensitivity review / missing-section stop | draft quality / clarity / audience fit / publish readiness | artifact-first + revision panel + review history | 映射到 `PROMA` 的文档生产、材料编排、审稿与版本化能力 |
| `case-and-service` | 围绕 case / customer / ticket 持续处理和协同 | case summary / resolution note / escalation package | intake -> classify -> assign -> process -> escalate -> resolve -> close | `agent workflow with strong state progression` | session / run state / handoff / approval hook / trace / message history | case schema / SLA rules / responsibility semantics / escalation policy / closure criteria | intake structuring + lookup + routing + response drafting + update | escalation threshold / supervisor review / sensitive case approval | closure quality / timeliness / escalation appropriateness | case queue + state timeline + responsibility panel | 更像长期 case 流转，不像一次性研究或文档编写 |
| `transaction-and-record` | 处理结构化事务、记录、审批、归档 | filled form / record entry / reconciliation report / archive package | intake -> validate -> enrich -> reconcile -> approve -> record -> archive | `workflow agent` | validation pipeline / approval hook / artifact lifecycle / audit trace / state machine | field schema / reconciliation rules / archive policy / record completeness rules | extraction + validation + normalization + reconciliation + structured writeback | mismatch review / archive gate / record approval | field completeness / record correctness / auditability | structured form + audit panel + record history | 更贴近 `PROMA` 的 typed artifact、审批与可追溯记录处理 |
| `execution-and-governance` | 对外部系统做安全执行、发布、变更、回滚和治理 | execution plan / change record / approval packet / rollback record / verification report | plan -> approve -> execute -> verify -> rollback or finalize | `agent runtime` | approval intercept / queue / resume / stop / retry / trace / rollback-aware artifact lifecycle | target system semantics / execution policy / rollback rule / verification rubric / governance constraints | plan + validate + approval + controlled execution + verify + rollback support | approval-required by default / production review / unsafe signal stop or rollback | execution safety / rollback readiness / governance compliance | approval center + execution timeline + verification / rollback panel | 最接近 `PROMA` 里强副作用、强治理、强恢复的 agent 场景 |

## Shared Shell Constant Set

跨这 6 个 family，最稳定的 `PROMA` 基座对象是：

- `SessionManifest`
- `TurnEnvelope`
- `CapabilityRegistryEntry`
- `ArtifactState`
- `PendingApprovalState`
- `TraceEnvelope`
- run / approval / artifact state machines
- resolver / dispatcher / executor pipeline

这些对象不应因为业务 family 变化而重写。

## Main Variable Set

跨 family 最常变化的 vertical kernel 槽位是：

- entity schema
- artifact schema
- workflow graph
- capability bundle
- policy threshold
- evaluation rubric
- domain glossary

这就是 business family 真正分化的地方。

## Dependency Order Derived From Business Family

这张矩阵不只是分类表，也隐含了实现顺序。

错误做法是：

- 先按行业名分别实现科研、知识图谱、写本子 runtime
- 每进一个业务就重写 session / approval / trace / artifact 生命周期

这样会把本来应该共享的壳层对象重复实现，最后 family 一多就失控。

正确顺序必须是：

1. 先实现 `shared shell constants`
2. 再实现 `vertical kernel variables`
3. 再实现 family 下的 `domain variant`
4. 最后才编译当前 task prompt 和具体交互

原因很简单：

- business family 决定的是“哪些东西应该变化”
- dependency order 决定的是“先把不该变化的做稳，再去填会变化的”

换句话说：

- `SessionManifest`、`TurnEnvelope`、`PendingApprovalState`、`TraceEnvelope` 这类对象，先做
- `workflow graph`、`policy threshold`、`evaluation rubric` 这类 family 变量，后做
- hydrology / quant / scientific-research 这类 family 内 variant，再后做
- prompt、copy、当前任务附加说明，最后做

## Family Logic Versus Build Order

business family classification 和工程完成顺序，不是两套独立逻辑，而是同一条链上的两个视角。

### Family Classification 回答

- 哪些业务能共享同一套壳层
- 哪些差异应该进入 vertical kernel
- 哪些只是同一 family 下的 variant

### Build Order 回答

- 哪些东西现在就该先做
- 哪些东西必须等 shared shell 稳定后再做
- 哪些东西只能在 family kernel 明确后再做

因此，接入一个新业务时，不应按“行业 A 做完再做行业 B”的顺序推进。

更合理的顺序是：

1. 先补齐跨 family 共用的运行时对象和状态机
2. 再定义当前 family 的 workflow / artifact / threshold / evaluation
3. 再写该 family 下各 domain variant 的 schema 与 bundle 偏好
4. 最后才接具体页面文案、task prompt、快捷入口

如果团队看完 family 分类后，仍然直接按行业拆 runtime，那说明矩阵只被当成业务标签表，还没有真正进入工程顺序。

## Runtime Interpretation

不要把这张矩阵读成“每个 family 只对应一种 runtime”。

更准确的解释是：

- `research-analysis` 常见 `chat + agent hybrid`
- `knowledge-engineering` 常见 `agent-first`
- `content-authoring` 常见 `chat-led with agent review loops`
- `case-and-service` 常见 `workflow agent`
- `transaction-and-record` 常见 `workflow agent`
- `execution-and-governance` 常见 `strong agent runtime`

最终仍应由 hardness profile 决定 runtime，而不是由 family 名称直接决定。

## Current Scope Mapping

在你当前重点范围里，映射应先这样落：

| Current Domain | Business Family | Note |
|---|---|---|
| 科研 | `research-analysis` | 通用科研研究场景 |
| 水利研究 | `research-analysis` | research family 下的 hydrology variant |
| 量化研究 | `research-analysis` | research family 下的 quant variant |
| 知识图谱 | `knowledge-engineering` | 独立 family |
| 写本子的 | `content-authoring` | 独立 family |

## Why This Matrix Matters

没有这张矩阵时，团队很容易出现两种错误：

### 1. 按行业名拆基座

结果：

- 水利、量化、科研各做一套 runtime
- 明明共性很强却重复造轮子

### 2. 只讲通用，不讲 family 差异

结果：

- 所有业务都被压成一个模糊 chat 平台
- workflow / artifact / threshold / evaluation 无法真正垂直化

这张矩阵的作用，就是在两者之间给出正式边界。

## Acceptance

一张 business family -> PROMA mapping matrix 至少要满足：

1. 每个 family 都明确 shared shell constants
2. 每个 family 都明确 vertical kernel variables
3. 每个 family 都有 runtime / bundle / threshold / evaluation / UI 对应关系
4. 当前重点业务可以被稳定映射进去
5. 对齐判断默认引用最新 `PROMA` GitHub 上游基线
