# Vertical PROMA Kernel Manifest Template

## Goal

这份模板是 `vertical kernel` 的标准写法。

用途不是写产品介绍，而是为下面这些对象提供统一真相源：

- prompt compilation
- capability exposure
- session profile
- artifact schema
- evaluation
- package export/import

如果一个新业务无法按这份模板写出 kernel manifest，说明当前仍处在“想法阶段”，还没有进入可迁移的 Vertical PROMA 设计阶段。

## Writing Rules

- 先写结构化字段，再写解释
- 先定义业务正确性，再讨论 UI
- 先定义 task family 与 artifact，再写 prompt
- 任何字段都尽量避免“看情况”“自由发挥”式表述

## Manifest Template

```md
# Vertical Kernel Manifest

## 1. Identity
- vertical id:
- vertical name:
- mission:
- target users:
- primary operators:
- non-goals:

## 2. Domain Boundaries
- in-scope business objects:
- out-of-scope business objects:
- high-risk areas:
- compliance / governance constraints:

## 3. Domain Entities

### Entity: <entity-name>
- why it exists:
- key fields:
- lifecycle states:
- immutable fields:
- relations:
- validation rules:

## 4. Task Families

### Task Family: <task-family-name>
- business goal:
- trigger:
- primary user:
- required inputs:
- optional inputs:
- expected outputs:
- success condition:
- failure condition:
- upstream dependencies:
- downstream effects:

#### Hardness
- epistemic openness:
- execution depth:
- side-effect risk:
- artifact specificity:
- coordination complexity:
- recovery cost:

#### Runtime Decision
- runtime kind:
- support status:
- approval checkpoints:
- required shell features:
- fallback strategy:

#### Evaluation
- pass signals:
- fail signals:
- human review triggers:

## 5. Session Profiles

### Session Profile: <profile-name>
- applies to task families:
- default runtime:
- default permission policy:
- default thinking policy:
- default effort:
- visible context sources:
- visible capability sets:
- carry-forward rules:
- resume strategy:

## 6. Artifact Types

### Artifact Type: <artifact-name>
- purpose:
- producer task families:
- consumer task families:
- required fields:
- forbidden content:
- grounding requirements:
- lifecycle states:
- publish rule:
- supersede rule:
- retention rule:

## 7. Capability Types

### Capability Type: <capability-type-name>
- archetype:
- objective:
- required fields:
- validators:
- compose-from:
- lifecycle:
- compatibility policy:

## 8. Capability Provenance

### Capability: <capability-id>
- title:
- type:
- origin:
- alignment decision:
- runtime kinds:
- supported engines:
- support status:
- visible scopes:
- dependencies:
- conflicts:
- approval policy:
- artifact effects:
- rationale:

## 9. Policies
- grounding policy:
- approval policy:
- failure / recovery policy:
- escalation policy:
- privacy / redaction policy:
- publication policy:
- deprecation policy:

## 10. Evaluation Rules
- answer quality rubric:
- artifact quality rubric:
- unsafe output definition:
- retry conditions:
- stop conditions:
- human takeover conditions:

## 11. Prompt Compilation Inputs
- shared shell additions:
- vertical appendix:
- task prompt variables:
- forbidden prompt shortcuts:

## 12. Packaging
- package id:
- package version:
- compatibility checks:
- import prerequisites:
- export exclusions:
```

## Minimal Completion Standard

一份 kernel manifest 至少应满足：

1. 有明确 `mission` 和 `non-goals`
2. 至少定义 3 类 domain entities
3. 至少定义 3 个 task families
4. 每个 task family 都有 hardness 与 runtime decision
5. 至少定义 2 个 artifact types
6. 至少定义 capability provenance
7. 有 approval / recovery / evaluation 规则

## Review Checklist

写完后，至少逐条检查：

- 这些 task family 是业务语义，而不是 UI 功能点
- 这些 artifact 是平台长期对象，而不是聊天消息别名
- runtime decision 是由 hardness 推出来的，不是凭感觉选
- capability provenance 写清了 origin 与真实性状态
- prompt inputs 只是编译输入，不是替代 kernel 本身

## Anti-Patterns

- 把所有业务逻辑塞进“system prompt”
- 用 capability 列表代替业务对象模型
- 用页面流程代替 task family
- 只写“需要 AI 帮助”而不写 artifact 与成功条件
- 只写 happy path，不写 approval / fallback / recovery
