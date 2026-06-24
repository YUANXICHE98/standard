# Vertical PROMA 软件构建规范

> **文档定位**: 跨平台的通用软件构建规范，适用于任何AI应用平台实施。
>
> 从具体平台实现经验提炼出的可复用模式。

## 目标

这份规范回答的是：

- 如何构建一个符合Vertical PROMA架构的AI应用平台
- 各层之间的契约边界在哪里
- 核心对象的结构定义
- 实施的标准顺序和验收标准

适用对象：
- 从零开始构建AI应用平台的团队
- 改造现有聊天/Agent产品的工程师
- 需要评估平台架构完整度的技术负责人

## 核心原则

### 1. 先定义数据，再定义流程

永远不要从prompt或UI开始。正确顺序：

1. 定义业务内核 (Kernel Manifest)
2. 定义数据模型 (Canonical Data Model)
3. 定义事件契约 (Event/API Contract)
4. 定义生命周期状态机
5. 实现运行时层
6. 最后实现UI层

### 2. 三层模型分离

| 类型 | 特征 | 存储要求 |
|------|------|----------|
| **Persistent Models** | 跨刷新/重启存在 | 必须持久化到存储 |
| **Runtime Models** | 只在当前运行中存在 | 可从持久化对象恢复 |
| **Compiled Models** | 派生/可缓存 | 可重建，不作为唯一真相 |

### 3. 运行时决策驱动

每个task在进入执行前必须产出正式的Runtime Decision：

- 不能边跑边猜runtime kind
- 不能依赖前端传递runtime参数
- 必须由backend根据task hardness独立判断

## 分层架构规范

### L2 业务内核层 (Business Kernel Layer)

**目标**: 建立业务语义基座，不随具体runtime变化

**核心对象**:

```typescript
interface KernelManifest {
  id: string;                    // 业务域唯一标识
  mission: string;               // 业务使命描述
  users: UserRole[];             // 目标用户角色
  entities: EntityType[];        // 业务实体定义
  taskFamilies: TaskFamily[];    // 任务家族分类
  artifactTypes: ArtifactType[]; // 产物类型定义
  capabilityTypes: CapabilityType[]; // 能力类型定义
  policies: Policy[];            // 业务策略规则
  successCriteria: SuccessCriterion[]; // 成功标准
}
```

**验收标准**:
- [ ] 任意需求都能归类到kernel/shell/integration
- [ ] 业务实体有正式定义，不只是prompt中的描述
- [ ] 任务家族有明确的trigger/input/output定义

---

### L3 规划理解层 (Planning Layer)

**目标**: 把"先做什么、再做什么"变成正式的Plan对象

**核心对象 - RuntimePlan**:

```typescript
interface RuntimePlan {
  id: string;
  runId: string;
  workflowId: string;
  status: 'pending' | 'running' | 'blocked' | 'completed' | 'failed';
  currentStepIndex: number;
  steps: PlanStep[];
  createdAt: Timestamp;
  updatedAt: Timestamp;
}

interface PlanStep {
  stepId: string;
  index: number;
  name: string;
  phase: ExecutionPhase;
  status: StepStatus;
  capabilityId?: string;
  artifactId?: string;
  startedAt?: Timestamp;
  completedAt?: Timestamp;
  blockedAt?: Timestamp;
  failedAt?: Timestamp;
  error?: string;
}

type ExecutionPhase = 
  | 'context_build' 
  | 'capability_selection' 
  | 'capability_execution' 
  | 'llm_synthesis' 
  | 'writeback_complete';
```

**必备函数**:

```typescript
// 创建运行时计划
function createRuntimePlan(params: {
  runId: string;
  workflowId: string;
  runtimeKind: RuntimeKind;
}): RuntimePlan;

// 推进到下一步
function advanceRuntimePlan(plan: RuntimePlan): RuntimePlan;

// 标记当前步骤阻塞
function markPlanStepBlocked(
  plan: RuntimePlan, 
  reason: string
): RuntimePlan;

// 从阻塞状态恢复
function resumePlanFromBlocked(plan: RuntimePlan): RuntimePlan;

// 标记步骤失败
function markPlanStepFailed(
  plan: RuntimePlan,
  stepIndex: number,
  error: string
): RuntimePlan;
```

**状态机规则**:

```
                      approval.requested
    ┌─────────────────────────────────────────┐
    │                                         ▼
pending ──▶ running ──────────────▶ blocked ──┘
              │    │                    │
              │    │ approval.decided   │ approved
              │    ▼                    │
              │  completed ◀────────────┘
              │
              ▼
            failed
```

**验收标准**:
- [ ] Plan对象持久化到独立存储
- [ ] 步骤状态变更时同步更新Plan状态
- [ ] 阻塞恢复时从阻塞点继续，不跳过步骤

---

### L4 参数确认层 (Runtime Decision Layer)

**目标**: 每轮run创建后产出正式的Runtime Decision，决定执行路径

**核心对象 - RuntimeDecision**:

```typescript
interface RuntimeDecision {
  // 六维任务硬度评估
  taskHardness: {
    epistemicOpenness: 'closed' | 'bounded-open' | 'open-ended';
    executionDepth: 'single-turn' | 'tool-loop' | 'workflow' | 'agentic';
    sideEffectRisk: 'none' | 'reversible' | 'approval-required' | 'high-stakes';
    artifactSpecificity: 'freeform-text' | 'typed-summary' | 'domain-record' | 'production-change';
    coordinationComplexity: 'solo' | 'multi-source' | 'multi-role' | 'handoff-critical';
    recoveryCost: 'low' | 'medium' | 'high' | 'critical';
  };
  
  // 运行时选择
  runtimeKind: 'chat' | 'agent';
  
  // 审批模式
  approvalMode: 'auto' | 'suggest' | 'require';
  
  // 是否需要澄清
  clarifyNeeded: boolean;
  
  // 能力包
  capabilityBundle: CapabilityBundle;
  
  // 决策理由
  decisionReason: string;
  
  // 元数据
  decisionId: string;
  runId: string;
  createdAt: Timestamp;
}

interface CapabilityBundle {
  explicitRefs: CapabilityRef[];     // 显式引用
  inferred: InferredCapability[];    // 自动推断
  resolved: ResolvedCapability[];    // 合并结果
  resolutionStrategy: ResolutionStrategy;
}
```

**六维硬度评估标准**:

| 维度 | 选项 | 说明 |
|------|------|------|
| Epistemic Openness | closed / bounded-open / open-ended | 知识开放性 |
| Execution Depth | single-turn / tool-loop / workflow / agentic | 执行深度 |
| Side-Effect Risk | none / reversible / approval-required / high-stakes | 副作用风险 |
| Artifact Specificity | freeform-text / typed-summary / domain-record / production-change | 产物特定性 |
| Coordination Complexity | solo / multi-source / multi-role / handoff-critical | 协调复杂度 |
| Recovery Cost | low / medium / high / critical | 恢复成本 |

**运行时选择规则**:

```
默认使用chat runtime，除非满足任一升级条件：
- executionDepth = workflow 或 agentic
- sideEffectRisk = approval-required 或 high-stakes
- coordinationComplexity = multi-role 或 handoff-critical
- recoveryCost = high 或 critical
```

**必备函数**:

```typescript
// 构建运行时决策
function buildRuntimeDecision(params: {
  task: Task;
  kernelManifest: KernelManifest;
  projectContext: ProjectContext;
  allowedCapabilities: Capability[];
}): RuntimeDecision;
```

**验收标准**:
- [ ] 决策在run创建时生成，不随执行变化
- [ ] 六维评估有明确的判断逻辑
- [ ] 决策对象持久化到run对象
- [ ] SSE流签名包含runtimeDecision用于变更检测

---

### L5 执行编排层 (Capability Execution Layer)

**目标**: 统一能力的选择逻辑和执行结果归一

**核心对象**:

```typescript
interface CapabilityResolver {
  // 解析显式引用
  parseExplicitRefs(input: string): CapabilityRef[];
  
  // 自动推断能力
  inferCapabilities(
    task: Task,
    kernelManifest: KernelManifest
  ): InferredCapability[];
  
  // 合并能力包
  mergeCapabilityBundle(
    explicit: CapabilityRef[],
    inferred: InferredCapability[],
    strategy: ResolutionStrategy
  ): CapabilityBundle;
  
  // 统一解析入口
  resolve(params: {
    task: Task;
    explicitInput: string;
    allowedCapabilities: Capability[];
  }): CapabilityBundle;
}

interface CapabilityExecutor {
  // 统一执行入口
  executeStep(
    step: PlanStep,
    bundle: CapabilityBundle,
    context: ExecutionContext
  ): ExecutionResult;
  
  // 结果归一化
  normalizeResult(
    result: RawExecutionResult
  ): NormalizedResult;
}
```

**显式引用格式**:

```
@skillName    - 引用命名skill
/mcpName      - 引用MCP服务
```

**合并策略**:

| 策略 | 说明 |
|------|------|
| explicit-only | 仅使用显式引用 |
| inferred-only | 仅使用自动推断 |
| explicit-priority | 显式优先，补充推断 |
| union | 并集去重 |

**验收标准**:
- [ ] 显式引用可从用户输入解析
- [ ] 自动推断基于kernel manifest和task分析
- [ ] 执行结果统一格式，无论底层是skill还是mcp

---

### L6 运行时真相层 (Runtime Truth Layer)

**目标**: trace/decision/plan/capability/artifact串成证据链

**核心对象 - Trace**:

```typescript
interface Trace {
  traceId: string;
  runId: string;
  projectId: string;
  
  // 关联链
  linkages: {
    decisionId?: string;
    planId?: string;
    planStepIds: string[];
    capabilityIds: string[];
    artifactIds: string[];
    approvalIds: string[];
  };
  
  // 事件序列
  events: TraceEvent[];
  
  createdAt: Timestamp;
}

interface TraceEvent {
  eventId: string;
  eventType: TraceEventType;
  timestamp: Timestamp;
  payload: Record<string, unknown>;
}
```

**13种标准Trace事件类型**:

```typescript
enum TraceEventType {
  // Run生命周期
  RUN_STARTED = 'run_started',
  RUN_COMPLETED = 'run_completed',
  RUN_FAILED = 'run_failed',
  
  // Decision事件
  DECISION_REACHED = 'decision_reached',
  
  // Plan事件
  PLAN_CREATED = 'plan_created',
  PLAN_STEP_ADVANCED = 'plan_step_advanced',
  PLAN_STEP_BLOCKED = 'plan_step_blocked',
  PLAN_STEP_FAILED = 'plan_step_failed',
  
  // Capability事件
  CAPABILITY_RESOLVED = 'capability_resolved',
  CAPABILITY_EXECUTION_STARTED = 'capability_execution_started',
  CAPABILITY_EXECUTION_COMPLETED = 'capability_execution_completed',
  CAPABILITY_EXECUTION_FAILED = 'capability_execution_failed',
  
  // Artifact事件
  ARTIFACT_CREATED = 'artifact_created',
  
  // Approval事件
  APPROVAL_REQUESTED = 'approval_requested',
  APPROVAL_DECIDED = 'approval_decided',
  APPROVAL_EXPIRED = 'approval_expired'
}
```

**必备函数**:

```typescript
// 关联trace链
function linkTraceChain(params: {
  traceId: string;
  linkages: TraceLinkages;
}): void;

// 追加trace事件
function appendTraceEvent(
  traceId: string,
  event: TraceEvent
): void;
```

**SSE流签名**:

```typescript
interface SSEStreamSignature {
  status: RunStatus;
  eventsCount: number;
  artifactCount: number;
  lastEventAt: Timestamp;
  updatedAt: Timestamp;
  runtimeDecision: string;  // JSON序列化
  runtimePlan: string;      // JSON序列化
}

function buildStreamSignature(detail: RunDetail): string {
  return [
    detail.status,
    detail.eventsCount,
    detail.artifactCount,
    detail.lastEventAt,
    detail.updatedAt,
    JSON.stringify(detail.runtimeDecision),
    JSON.stringify(detail.runtimePlan)
  ].join('|');
}
```

**验收标准**:
- [ ] 每个run至少生成一个trace
- [ ] 13种标准事件类型全覆盖
- [ ] 能从artifact追溯到run/session/turn
- [ ] SSE流签名包含runtimeDecision和runtimePlan

---

### L7 产物沉淀层 (Artifact Lifecycle Layer)

**目标**: 产物支持版本化和生命周期管理

**核心对象 - Artifact**:

```typescript
interface Artifact {
  artifactId: string;
  artifactType: string;
  
  // 生命周期状态
  lifecycle: ArtifactLifecycle;
  version: Semver;
  
  // 版本链
  supersedes: string[];      // 替代的旧版本
  supersededBy?: string;     // 被谁替代
  
  // 元数据
  projectId: string;
  producedByRunId: string;
  createdAt: Timestamp;
  publishedAt?: Timestamp;
  archivedAt?: Timestamp;
  
  // 内容引用
  payloadRef: string;
}

type ArtifactLifecycle = 
  | 'created' 
  | 'validated' 
  | 'committed' 
  | 'published' 
  | 'archived' 
  | 'superseded';
```

**生命周期状态机**:

```
created ──▶ validated ──▶ committed ──▶ published
                                           │
                                           ▼
                                        archived
                                           │
                                           ▼
                                        superseded
```

**必备API**:

```typescript
// 发布artifact
POST /api/artifacts/:id/publish

// 标记被替代
POST /api/artifacts/:id/supersede
  Body: { newArtifactId: string }

// 归档
POST /api/artifacts/:id/archive
```

**验收标准**:
- [ ] published artifact不能被无审批覆盖
- [ ] superseded artifact仍能被旧trace追溯
- [ ] 版本历史可查询
- [ ] 生命周期状态转换有明确规则

---

## 实施优先级

### P0: 基础闭环 (必须首先完成)

1. **L2 业务内核**
   - Kernel Manifest定义
   - 内核加载器和校验

2. **L4 Runtime Decision**
   - buildRuntimeDecision()实现
   - 六维硬度评估逻辑
   - 接入主链路

3. **L3 Runtime Plan**
   - createRuntimePlan()实现
   - Plan对象持久化
   - advance/mark/resume函数

4. **L6 Trace基础**
   - 13种事件类型定义
   - linkTraceChain()实现
   - 事件写入逻辑

### P1: 执行层完善

5. **L5 Capability执行**
   - CapabilityResolver实现
   - 显式引用解析
   - 执行结果归一化

6. **L6 Trace完善**
   - SSE流签名更新
   - 完整事件覆盖

### P2: UI层

7. **L4 UI-2**: Decision卡片展示
8. **L3 UI-3**: Plan步骤列表展示
9. **L5 UI-4**: Capability执行账单
10. **L6 UI-6**: Trace证据链面板

### P3: L7产物管理

11. **L7 Artifact版本化**
    - 版本字段添加
    - supersede机制
    - 生命周期API

---

## 验收测试矩阵

### Runtime Decision测试

| 测试项 | 通过标准 |
|--------|----------|
| 决策生成 | run创建时自动产出decision |
| 六维完整 | 所有6个hardness维度有值 |
| runtime选择 | chat/agent判断符合规则 |
| 持久化 | decision写入run对象 |
| SSE检测 | 签名变化触发stream更新 |

### Runtime Plan测试

| 测试项 | 通过标准 |
|--------|----------|
| Plan创建 | createRuntimePlan()产出有效对象 |
| 步骤推进 | advanceRuntimePlan()正确移动currentStepIndex |
| 阻塞标记 | 审批时markPlanStepBlocked()设置blocked状态 |
| 恢复执行 | 审批通过后resumePlanFromBlocked()恢复running |
| 失败处理 | 错误时markPlanStepFailed()设置failed状态 |
| 持久化 | 每次状态变更保存到存储 |

### Trace测试

| 测试项 | 通过标准 |
|--------|----------|
| 事件类型 | 13种标准事件都能生成 |
| 关联链 | linkTraceChain()正确关联decision/plan/capability |
| 可追溯 | 从artifact能追溯到run/session/turn |
| SSE流 | stream推送包含完整事件 |

### Artifact测试

| 测试项 | 通过标准 |
|--------|----------|
| 生命周期 | created→validated→committed→published正常流转 |
| 版本化 | supersede操作正确建立版本链 |
| 不可覆盖 | published artifact需要审批才能更新 |

---

## 反模式清单

实施过程中必须避免：

- [ ] **从prompt开始**: 不要先写prompt再补数据模型
- [ ] **边跑边猜runtime**: 必须在run创建时就决定runtime kind
- [ ] **假agent**: UI显示agent但底层只有prompt routing
- [ ] **无状态plan**: plan只存在内存，不持久化
- [ ] **孤儿trace**: trace不能关联到run/session
- [ ] **无版本artifact**: published artifact可以被随意覆盖
- [ ] **UI文案即状态**: 不要把UI显示文本当作状态标识

---

## 相关文档

- `architecture/vertical-proma-canonical-data-model.md` - 完整数据模型定义
- `architecture/vertical-proma-event-api-contract.md` - 事件契约定义
- `architecture/vertical-proma-state-machine-specs.md` - 状态机规范
- `guides/vertical-proma-adoption-playbook.md` - 详细实施手册
- `guides/vertical-proma-quickstart-checklist.md` - 快速检查清单
