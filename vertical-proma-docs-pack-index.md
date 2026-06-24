# Vertical PROMA Docs Pack Index

## Goal

这份索引现在只做一件事：

把 `Vertical PROMA` 文档包按职责分清楚，避免再把所有东西都塞进 `plans/`。

## Document Classes

本包现在分成 8 类：

1. `architecture`
2. `standards`
3. `guides`
4. `mappings`
5. `benchmarks`
6. `sync`
7. `templates / prompts`
8. `records / diagrams / examples`

## 1. Architecture

这些文档定义运行时真相与核心契约。

关键入口：

- `architecture/proma-shared-shell-runtime.md`
- `architecture/vertical-proma-canonical-data-model.md`
- `architecture/vertical-proma-event-api-contract.md`
- `architecture/vertical-proma-state-machine-specs.md`
- `architecture/vertical-proma-renderer-view-model-contract.md`

## 2. Standards

这些文档定义跨 vertical 稳定成立的规则。

关键入口：

- `standards/vertical-proma-boundary-standard.md`
- `standards/vertical-proma-hardness-runtime-standard.md`
- `standards/vertical-proma-capability-provenance-standard.md`
- `standards/vertical-proma-approval-ui-protocol.md`
- `standards/vertical-proma-runtime-truth-test-standard.md`

## 3. Guides

这些文档回答“怎么做”。

关键入口：

- `guides/vertical-proma-quickstart-checklist.md`
- `guides/vertical-proma-adoption-guide.md`
- `guides/vertical-proma-adoption-playbook.md`
- `guides/vertical-proma-desktop-frontend-guide.md`
- `guides/vertical-proma-desktop-information-architecture.md`
- `guides/vertical-proma-key-screen-flows.md`

## 4. Mappings

这些文档回答“它和谁对应、怎么对齐、从哪继承而来”。

关键入口：

- `mappings/vertical-proma-business-family-classification.md`
- `mappings/vertical-proma-business-family-proma-mapping-matrix.md`
- `mappings/vertical-proma-proma-ecosystem-alignment-matrix.md`
- `mappings/vertical-proma-reference-implementation-mapping-scienceforge.md`
- `mappings/vertical-proma-legacy-docs-integration-map.md`

## 5. Benchmarks

这些文档回答“怎么测、怎么验收、怎么留证据”。

关键入口：

- `benchmarks/vertical-proma-acceptance-test-matrix.md`
- `benchmarks/vertical-proma-simulation-test-template.md`
- `benchmarks/vertical-proma-long-question-benchmark-standard.md`
- `benchmarks/vertical-proma-long-question-benchmark-template.md`
- `benchmarks/vertical-proma-long-question-benchmark-results-template.md`

## 6. Sync

这些文档回答“怎么和上游 PROMA 对齐与同步”。

关键入口：

- `sync/vertical-proma-proma-upstream-sync-protocol.md`
- `sync/vertical-proma-upstream-sync-templates.md`
- `sync/vertical-proma-proma-release-alignment-checklist.md`

## 7. Templates And Prompts

这些文档提供可填充模板和 prompt 编译规则。

- `templates/vertical-proma-kernel-manifest-template.md`
- `prompts/vertical-proma-prompt-compilation-standard.md`

## 8. Records, Diagrams, Examples

这三类不是主规范真相，但保留很有价值。

- `records/`
  日期化问题台账、复盘和 recurring issue
- `diagrams/`
  图形草稿和图目录
- `examples/`
  示例对象和示例报告

## Recommended Reading Paths

### 想先建立总边界

1. `standards/vertical-proma-boundary-standard.md`
2. `architecture/proma-shared-shell-runtime.md`
3. `architecture/vertical-proma-canonical-data-model.md`
4. `architecture/vertical-proma-event-api-contract.md`

### 想先接一个新业务

1. `guides/vertical-proma-quickstart-checklist.md`
2. `guides/vertical-proma-adoption-guide.md`
3. `guides/vertical-proma-adoption-playbook.md`
4. `benchmarks/vertical-proma-acceptance-test-matrix.md`

### 跨平台通用规范

不限定于特定平台的软件构建标准：

- `guides/vertical-proma-software-construction-standard.md` - 通用软件构建规范
  - L2-L7分层架构定义
  - 核心对象结构（RuntimeDecision/RuntimePlan/Trace等）
  - 实施优先级（P0-P3）
  - 验收测试矩阵
  - 反模式清单

### 想先做桌面工作台

1. `guides/vertical-proma-desktop-frontend-guide.md`
2. `guides/vertical-proma-desktop-information-architecture.md`
3. `guides/vertical-proma-key-screen-flows.md`
4. `architecture/vertical-proma-renderer-view-model-contract.md`
5. `standards/vertical-proma-approval-ui-protocol.md`

### 想先做真实验收

1. `benchmarks/vertical-proma-acceptance-test-matrix.md`
2. `benchmarks/vertical-proma-simulation-test-template.md`
3. `benchmarks/vertical-proma-long-question-benchmark-standard.md`

### 想先和 PROMA 对齐

1. `mappings/vertical-proma-proma-ecosystem-alignment-matrix.md`
2. `sync/vertical-proma-proma-upstream-sync-protocol.md`
3. `sync/vertical-proma-upstream-sync-templates.md`
4. `sync/vertical-proma-proma-release-alignment-checklist.md`

## Interpretation Rule

阅读优先级现在应为：

1. `architecture`
2. `standards`
3. `guides`
4. `mappings`
5. `benchmarks`
6. `sync`
7. `templates / prompts`
8. `records / diagrams / examples`

也就是说：

- `records` 不能冒充规范
- `examples` 不能覆盖 architecture
- `guides` 不能反向定义 runtime truth
- `benchmarks` 不能替代系统设计

## Current Decision

这套包已经明确不再使用 `plans/` 作为总垃圾桶目录。

以后如果一份文档还被命名成 `plan`，必须先问清楚：

- 它到底是规范？
- 还是指南？
- 还是映射？
- 还是 benchmark？
- 还是具体问题记录？

先分清职责，再落目录。
