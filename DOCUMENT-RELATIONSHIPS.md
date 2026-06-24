# Vertical PROMA 文档关系说明

## 文档分层架构

```
┌─────────────────────────────────────────────────────────────────┐
│                      第一层：架构定义 (Architecture)                │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  canonical-data-model.md ─────── 数据对象真相源            │  │
│  │         ↓                                                 │  │
│  │  event-api-contract.md ──────── 事件契约与API              │  │
│  │         ↓                                                 │  │
│  │  state-machine-specs.md ─────── 状态机规范                │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                      第二层：标准规则 (Standards)                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  boundary-standard.md ───────── 边界判定标准               │  │
│  │         ↓                                                 │  │
│  │  hardness-runtime-standard.md ─ 硬度与运行时选择           │  │
│  │         ↓                                                 │  │
│  │  *-standard.md (其他规则)                                 │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                      第三层：实施指南 (Guides)                      │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  software-construction-standard.md ─── 通用构建规范 ⭐NEW   │  │
│  │         ↓                                                 │  │
│  │  adoption-guide.md ──────────── 概述版 (~120行)            │  │
│  │         ↓                                                 │  │
│  │  adoption-playbook.md ───────── 详细版 (~320行)            │  │
│  │         ↓                                                 │  │
│  │  quickstart-checklist.md ────── 清单版 (~400行)            │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                      第四层：平台映射 (Mappings)                    │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  reference-implementation-mapping-*.md ─── 具体平台映射     │  │
│  │  (如 ScienceForge, 其他平台)                              │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                      第五层：验收基准 (Benchmarks)                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  acceptance-test-matrix.md ──── 验收测试矩阵               │  │
│  │  *-benchmark-template.md ────── 各类基准模板               │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## 核心文档关系详解

### 1. 通用规范 vs 平台特定

| 类型 | 文档 | 说明 |
|------|------|------|
| **通用规范** | `software-construction-standard.md` | 跨平台适用，定义L2-L7分层和核心对象 |
| **平台特定** | `reference-implementation-mapping-scienceforge.md` | 仅针对ScienceForge平台的映射 |

**关系**: 通用规范是"应该怎么做"，平台映射是"在这个平台已经做到哪"。

### 2. 三层指南的关系

```
adoption-guide.md (概述版)
        ↓
"需要理解核心概念"
        ↓
adoption-playbook.md (详细版)
        ↓
"需要按步骤执行"
        ↓
quickstart-checklist.md (清单版)
        ↓
"需要边做边勾选"
        ↓
acceptance-test-matrix.md (验收)
```

### 3. Architecture层的依赖关系

```
canonical-data-model.md
    ├── RuntimeDecision (L4)
    ├── RuntimePlan (L3)
    ├── CapabilityBundle (L5)
    ├── TraceEventTypes (L6)
    └── Artifact (L7)
            ↓
event-api-contract.md (引用上述对象)
            ↓
state-machine-specs.md (定义Plan状态机)
```

### 4. Standards与Architecture的关系

```
boundary-standard.md ────────► canonical-data-model.md
      (定义边界)                     (定义对象)
                                    
hardness-runtime-standard.md ──► RuntimeDecision.taskHardness
      (六维硬度定义)                   (六字段之一)
```

## 按使用场景的文档组合

### 场景1：从零开始构建平台

**阅读顺序**:
1. `software-construction-standard.md` - 理解整体架构
2. `canonical-data-model.md` - 定义核心对象
3. `state-machine-specs.md` - 理解状态流转
4. `adoption-playbook.md` - 按步骤实施
5. `acceptance-test-matrix.md` - 验证完成度

### 场景2：评估现有平台完整性

**阅读顺序**:
1. `software-construction-standard.md` - 获取评估标准
2. `hardness-runtime-standard.md` - 评估runtime选择
3. 创建`reference-implementation-mapping-[yourplatform].md` - 映射现状
4. `acceptance-test-matrix.md` - 逐项验收

### 场景3：改造现有产品为Vertical PROMA

**阅读顺序**:
1. `boundary-standard.md` - 区分shared shell和vertical kernel
2. `adoption-guide.md` - 快速理解改造范围
3. `software-construction-standard.md` - 获取实施规范
4. 按P0-P3优先级逐步实施

### 场景4：对接新业务需求

**阅读顺序**:
1. `boundary-standard.md` - 判定需求归属
2. `hardness-runtime-standard.md` - 评估任务硬度
3. `canonical-data-model.md` - 定义新对象
4. `adoption-playbook.md` WP1-WP2 - 实施边界和数据模型

## 文档更新规则

### 什么情况下需要更新通用规范

更新`software-construction-standard.md`当：
- 发现新的跨平台通用模式
- 多个平台实施后出现共性问题
- 架构定义需要澄清

### 什么情况下需要更新平台映射

更新`reference-implementation-mapping-*.md`当：
- 该平台新增了实现
- 发现之前映射不准确
- 该平台完成了新的P阶段

### 什么情况下需要更新架构定义

更新`canonical-data-model.md`当：
- 新增了核心对象字段
- 发现了对象间新的关联关系
- 需要调整对象定义

## 文档引用规范

### 正向引用（上层引用下层）

```
architecture/canonical-data-model.md
    → 引用 standards/hardness-runtime-standard.md 中的六维硬度定义
    → 定义 RuntimeDecision.taskHardness 的具体结构
```

### 反向引用（下层实现上层）

```
guides/software-construction-standard.md
    → 实现 architecture/canonical-data-model.md 中的对象定义
    → 应用 standards/hardness-runtime-standard.md 中的规则
```

## 关键术语一致性

确保以下术语在所有文档中一致使用：

| 术语 | 定义来源 | 使用位置 |
|------|----------|----------|
| RuntimeDecision | canonical-data-model.md | 所有L4相关文档 |
| RuntimePlan | canonical-data-model.md | 所有L3相关文档 |
| taskHardness (六维) | hardness-runtime-standard.md | canonical-data-model.md, software-construction-standard.md |
| TraceEventTypes (13种) | canonical-data-model.md | event-api-contract.md, software-construction-standard.md |
| CapabilityBundle | canonical-data-model.md | L5相关文档 |

## 版本兼容性说明

- **Architecture层**变更影响所有上层文档
- **Standards层**变更影响实施指南
- **Guides层**变更不影响架构定义
- **Mappings层**变更不影响通用规范

## 新增文档说明

### software-construction-standard.md (NEW)

**定位**: 跨平台通用软件构建规范

**内容来源**: 从ScienceForge等平台实施经验提炼

**与其他文档的关系**:
- 是`adoption-playbook.md`的技术细节补充
- 是`canonical-data-model.md`的实施指南
- 是`reference-implementation-mapping-*.md`的通用抽象

**适用场景**:
- 从零开始构建平台
- 评估平台架构完整性
- 制定跨团队实施标准

---

**最后更新**: 2026-04-21
**新增文档**: guides/vertical-proma-software-construction-standard.md
