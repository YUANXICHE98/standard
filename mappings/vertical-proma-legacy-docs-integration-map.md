# Vertical PROMA Legacy Docs Integration Map

## Goal

这份文档用于把旧 `project-docs/` 与 `skill-docs/` 的有效内容并入当前通用实施包，形成统一参考面。

原则：

- 不删除旧文档
- 不把旧文档标成“废弃”
- 通过“映射 + 吸收 + 复用”进入新结构

## Integration Strategy

并入方式分三类：

1. `source-of-truth now`: 已被新标准件吸收并升级为现行规范
2. `implementation playbook`: 保留为落地经验与工程路径参考
3. `reference archive`: 作为背景材料，供回溯设计判断

## Mapping Table

| Legacy Document | Legacy Value | Integrated Into | Current Role |
|---|---|---|---|
| `skill-docs/boundary-standard.md` | shell/kernel 边界判定规则 | `standards/vertical-proma-boundary-standard.md` | source-of-truth now |
| `skill-docs/vertical-kernel-canvas.md` | kernel 结构化填充框架 | `templates/vertical-proma-kernel-manifest-template.md` | source-of-truth now |
| `skill-docs/SKILL.md` | vertical design 流程与产物清单 | `README` 推荐阅读 + 新增 `standards/*`、`prompts/*` | implementation playbook |
| `project-docs/2026-04-07-vertical-proma-boundary-standard.md` | 边界与层次扩展版 | `standards/vertical-proma-boundary-standard.md` | source-of-truth now |
| `project-docs/2026-04-05-proma-alignment-design.md` | 对齐策略、phase 抽象、finalize 经验 | `architecture/*` + `guides/vertical-proma-adoption-playbook.md` + `standards/*` | implementation playbook |
| `project-docs/2026-04-05-proma-alignment-layering.md` | 模块化实施路径与回归思路 | `guides/vertical-proma-adoption-playbook.md` | implementation playbook |

## New Standard Coverage Added In This Round

为补齐旧材料与新核心包之间的缺口，本轮新增：

- `standards/vertical-proma-hardness-runtime-standard.md`
- `standards/vertical-proma-capability-provenance-standard.md`
- `templates/vertical-proma-kernel-manifest-template.md`
- `prompts/vertical-proma-prompt-compilation-standard.md`

这四份文档承接了旧 `skill-docs` 中“应产出清单”的空缺项，并与 `architecture/`、`standards/`、`guides/`、`mappings/`、`benchmarks/` 打通为可执行规范链。

## Operational Rule

后续任何新增文档都应先回答：

1. 它属于 `architecture / standards / templates / prompts / plans` 哪一层
2. 它是否复用了旧文档中的既有结论
3. 它是否更新了 README 的阅读顺序与映射说明

若无法回答以上三点，默认不进入主阅读链。

## Next Consolidation Targets

仍建议继续补齐以下统一标准件：

1. `vertical-proma-approval-ui-protocol.md`
2. `vertical-proma-state-machine-diagrams.md`
3. `vertical-proma-merge-conflict-resolution.md`
4. `vertical-proma-package-compatibility-checker.md`
5. `vertical-proma-trace-retention-policy.md`

## Links

- `README.md`
- `guides/vertical-proma-adoption-playbook.md`
- `skill-docs/`
- `project-docs/`
