# Vertical PROMA Core Diagrams

这份文件提供核心架构图的可直接查看版。

## 说明

- 这些图是通用结构图，不绑定某个具体项目
- 图中对象名以主规范 `architecture/vertical-proma-canonical-data-model.md` 为准
- 如果后续转成 drawio/svg，应保持这些语义不变
- 本文档合并了文字索引与 mermaid 实现，方便阅读和复用

---

## 1. Canonical Object Graph

核心持久化对象及其关系。

```mermaid
flowchart TD
  VPM[VerticalPackageManifest]
  VKM[VerticalKernelManifest]
  SP[SessionProfile]
  CT[CapabilityType]
  CRE[CapabilityRegistryEntry]
  CD[CapabilityDraft]
  SM[SessionManifest]
  TE[TurnEnvelope]
  RUN[Run]
  AS[ArtifactState]
  TR[TraceEnvelope]
  PA[PendingApprovalState]

  VPM --> VKM
  VPM --> SP
  VPM --> CT
  VKM --> SP
  VKM --> CT
  CT --> CRE
  CRE --> CD
  SM --> TE
  TE --> RUN
  RUN --> AS
  RUN --> TR
  RUN --> PA
```

---

## 2. Shared Shell Component Map

跨业务复用的壳层组件及其依赖关系。

```mermaid
flowchart LR
  PC[Provider / Channel]
  CR[Chat Runtime]
  AR[Agent Runtime]
  SS[Session Subsystem]
  CE[Capability Execution]
  AP[Approval / Permission]
  AT[Artifact / Trace]
  PS[Package / Sync]

  PC --> CR
  PC --> AR
  SS --> CR
  SS --> AR
  CE --> CR
  CE --> AR
  AP --> AR
  AP --> CE
  AT --> CR
  AT --> AR
  PS --> SS
  PS --> CE
```

---

## 3. Agent Orchestration Flow

agent 运行时的执行与审批流程。

```mermaid
flowchart TD
  Q[Queued Run] --> S[Scheduler]
  S --> R[Run Started]
  R --> E[Execute Step / Agent Work]
  E -->|approval required| B[Blocked]
  B -->|approved| RS[Resume]
  B -->|rejected| F[Failed / Safe Exit]
  E -->|success| A[Artifact / Trace Writeback]
  A --> C[Completed]
  RS --> E
```

---

## 4. Session Lifecycle Flow

会话从创建到关闭的状态转换。

```mermaid
stateDiagram-v2
  [*] --> created
  created --> hydrated
  hydrated --> active
  active --> blocked
  blocked --> active
  active --> branched
  active --> handed_off
  active --> merged
  active --> closed
```

---

## 5. Artifact Lifecycle Flow

产物从创建到发布/替代的状态转换。

```mermaid
stateDiagram-v2
  [*] --> created
  created --> validated
  validated --> committed
  committed --> published
  published --> superseded
  committed --> archived
  published --> archived
```

---

## 6. Upstream Sync Flow

与上游 PROMA 同步的流程。

```mermaid
flowchart TD
  W[Watch Upstream] --> D[Diff]
  D --> C[Classify]
  C --> G[Compatibility Gate]
  G --> A[Apply]
  A --> V[Verify]
  V --> N[Update Local Notes]
```

---

## 规则

这些图不是可选插图，而是后续把整套方法包变成真正参考资料的必要部分。

每个图对应的详细定义见：

- Canonical Object Graph → `architecture/vertical-proma-canonical-data-model.md`
- Shared Shell Component Map → `architecture/proma-shared-shell-runtime.md`
- Agent Orchestration Flow → `architecture/vertical-proma-agent-orchestration-standard.md`
- Session Lifecycle Flow → `architecture/vertical-proma-state-machine-specs.md`
- Artifact Lifecycle Flow → `standards/vertical-proma-artifact-immutability-supersede-standard.md`
- Upstream Sync Flow → `sync/vertical-proma-proma-upstream-sync-protocol.md`