# Vertical PROMA Unified Docs Pack

## 这个文件夹现在怎么读

这套文档不再用一个笼统的 `plans/` 承载所有东西。

现在按职责分层：

- `architecture/`
  定义运行时真相、核心对象、状态机、API 契约、shared shell 结构。
- `standards/`
  定义横切标准、边界规则、approval、truth test、artifact、trace 等稳定规则。
- `guides/`
  定义接入路径、桌面前端、信息架构、工作台渲染、Skill/MCP 使用与落地指南。
- `mappings/`
  定义生态映射、业务分类、参考实现映射、旧文档并入关系。
- `benchmarks/`
  定义验收矩阵、仿真测试模板、长问题 benchmark 标准与模板。
- `sync/`
  定义和上游 `PROMA` 的同步协议、模板、release 对齐清单。
- `records/`
  放日期化问题台账、调试记录、复盘材料，不把它们伪装成通用规范。
- `templates/`
  放可直接填充的结构化模板。
- `prompts/`
  放 prompt 编译规则，不把 prompt 本身当系统真相。
- `diagrams/`
  放图形草稿与核心图索引。
- `examples/`
  只放示例，不放规范真相。

## 推荐入口

- 总索引：
  `vertical-proma-docs-pack-index.md`

- 想先理解边界：
  `standards/vertical-proma-boundary-standard.md`

- 想先接一个新 vertical：
  `guides/vertical-proma-quickstart-checklist.md`

- 想先看桌面工作台怎么做：
  `guides/vertical-proma-desktop-frontend-guide.md`

- 想先看核心架构图：
  `diagrams/vertical-proma-core-diagrams.md`（合并版，含 mermaid 图）

- 想先看测试套件怎么分类、benchmark 和结果页怎么成对组织：
  `benchmarks/vertical-proma-test-benchmark-suite-standard.md`

- 想直接抄一份测试套件总索引：
  `benchmarks/vertical-proma-benchmark-suite-index-template.md`

- 想统一测试结果字段、方便后续汇总和审查：
  `benchmarks/vertical-proma-test-result-field-standard.md`

- 想直接抄六类测试 benchmark / results 模板：
  `benchmarks/vertical-proma-functional-benchmark-template.md`
  `benchmarks/vertical-proma-performance-benchmark-template.md`
  `benchmarks/vertical-proma-compatibility-benchmark-template.md`
  `benchmarks/vertical-proma-security-benchmark-template.md`
  `benchmarks/vertical-proma-usability-benchmark-template.md`
  `benchmarks/vertical-proma-ui-benchmark-template.md`

- 想先看它和 PROMA 生态怎么对齐：
  `mappings/vertical-proma-proma-ecosystem-alignment-matrix.md`
  `sync/vertical-proma-proma-upstream-sync-protocol.md`

## 目录原则

以后默认按下面规则放文档：

1. 如果它定义系统真相、状态机、正式对象和契约，放 `architecture/`
2. 如果它定义跨项目稳定成立的规则，放 `standards/`
3. 如果它回答“怎么做”，放 `guides/`
4. 如果它回答“对应关系是什么”，放 `mappings/`
5. 如果它回答“怎么测、怎么验收”，放 `benchmarks/`
6. 如果它回答“怎么跟上游同步”，放 `sync/`
7. 如果它是一次具体问题、调试过程、经验台账，放 `records/`

不要再把：

- 规范
- 指南
- 映射
- 模板
- 台账
- benchmark

全部混在一个 `plans/` 里。

## 当前调整

本轮已经完成：

- 把原 `plans/` 拆散归位
- 将边界总规范提升到 `standards/vertical-proma-boundary-standard.md`
- 把桌面前端、接入、快速开始等移动到 `guides/`
- 把分类、生态、参考实现等移动到 `mappings/`
- 把验收与 benchmark 移到 `benchmarks/`
- 把上游同步相关移到 `sync/`
- 把问题台账移到 `records/`

`plans/` 已移除，不再作为默认文档容器。
