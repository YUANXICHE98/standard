# Vertical PROMA Adoption Guide

> **文档定位**：这是"概述版"（~120行），适合决策层快速理解接入流程。
>
> 详细实施手册见 `guides/vertical-proma-adoption-playbook.md`
>
> 执行检查清单见 `guides/vertical-proma-quickstart-checklist.md`

## Goal

这份文档是“怎么把任意业务接进来”的标准流程版，不再停在理念层。

适合用于：

- 接手一个已有平台并准备做 vertical 化
- 把 PROMA 基座移植到一个新业务
- 检查一个业务接入是否只做了 UI，没有做运行时闭环

## Standard Sequence

必须按下面顺序推进。

### 1. 定义 `kernel manifest`

- 用 `templates/vertical-proma-kernel-manifest-template.md`
- 明确 mission、entities、task families、artifacts、policies、evaluation

### 2. 定义 `session profiles`

- 为不同 task family 指定默认 runtime、policy、context、binding 可见范围

### 3. 定义 `capability types`

- 明确能力 archetype、validators、lifecycle、compatibility

### 4. 定义 `artifact lifecycle`

- 明确 created / validated / committed / published / superseded / archived

### 5. 定义 `approval rules`

- 明确哪些动作进入审批
- 明确 approve / reject / revise / expire 的后果

### 6. 定义 `canonical data model`

- 把 `VerticalKernelManifest`、`SessionManifest`、`TurnEnvelope`、`CapabilityDraft`、`CapabilityRegistryEntry`、`ArtifactState`、`PendingApprovalState`、`TraceEnvelope`、`VerticalPackageManifest` 落成正式对象

### 7. 定义 `event / api contract`

- 写清事件 envelope
- 写清 REST / IPC / SSE 映射
- 写清最小 payload

### 8. 定义 `state machines`

- session
- turn
- capability
- artifact
- approval

### 9. 定义 `security / isolation rules`

- workspace
- project
- session
- turn
- artifact
- capability

### 10. 定义 `packaging / export`

- package manifest
- compatibility checks
- import prerequisites

### 11. 接 `runtime mapping`

- 填现有平台模块映射表
- 指出 store、orchestrator、renderer、API 的真实落点

### 12. 接 `reference implementation`

- 把 schema、API、state machine 真正落到代码模块
- 不能只停在 README、PPT、prompt

### 13. 接 `prompt compilation`

- 从 kernel/session/binding/policy 结构化生成 prompt
- 禁止直接手糊 mega prompt

### 14. 跑 `acceptance tests`

- 至少跑完整的 session / turn / capability / artifact / approval / runtime truth 测试

### 15. 做 `runtime truth review`

- 确认 `real / partial / planned` 与实际代码一致
- 不允许 UI 超卖

## Exit Rule

只要下面任一项没完成，就不能说新业务已经真正接入基座：

- 没有正式 session / turn 对象
- 没有 capability registry
- 没有 artifact lifecycle
- 没有 approval state
- 没有 acceptance matrix
- 没有 runtime mapping

## Deliverables Checklist

接一个新业务后，最终至少要交付：

1. kernel manifest
2. session profiles
3. capability types
4. artifact lifecycle
5. approval rules
6. canonical data model
7. event / api contract
8. state machine specs
9. security / isolation rules
10. packaging / export spec
11. runtime mapping
12. acceptance test matrix
