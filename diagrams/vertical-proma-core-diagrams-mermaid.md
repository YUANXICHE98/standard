# Vertical PROMA Core Diagrams

这份文件提供核心图的可直接查看版草稿。

说明：

- 这些图是通用结构图，不绑定某个具体项目
- 图中对象名以主规范为准
- 如果后续转成 drawio/svg，应保持这些语义不变

## 1. Canonical Object Graph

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

## 2. Shared Shell Component Map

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

## 3. Agent Orchestration Flow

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

## 4. Session Lifecycle Flow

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

## 5. Artifact Lifecycle Flow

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

## 6. Upstream Sync Flow

```mermaid
flowchart TD
  W[Watch Upstream] --> D[Diff]
  D --> C[Classify]
  C --> G[Compatibility Gate]
  G --> A[Apply]
  A --> V[Verify]
  V --> N[Update Local Notes]
```
