# Vertical PROMA Source Material Integration

## Goal

这份文档说明旧 `project-docs/`、`skill-docs/` 与当前通用实施包之间的关系。

原则不是“旧材料作废”，而是：

- 旧 `project-docs/` 提供了从实际平台抽象通用层的落地经验
- 旧 `skill-docs/` 提供了从方法论角度定义 vertical Proma 的最小输出格式
- 新 `architecture/`、`standards/`、`guides/`、`mappings/`、`benchmarks/`、`sync/`、`templates/` 则把两者合并成正式可复用包

## Integration Rule

旧材料继续保留，承担两个角色：

1. `source material`
   作为这套包的来源依据与设计动机。
2. `migration examples`
   作为“如何从已有项目抽象出通用规范”的示例。

因此，后续阅读时不再把旧材料当成核心规范入口，而是当成：

- 设计来源
- 迁移样例
- 解释为什么这套通用规范会长成现在这样

## Mapping Table

| Legacy File | Legacy Role | Integrated Into | How It Was Absorbed |
|---|---|---|---|
| `project-docs/2026-04-05-proma-alignment-design.md` | 从具体项目抽象壳层/内核边界 | `standards/vertical-proma-boundary-standard.md` | 强化了 shell/kernel/presentation/integration 的边界判断与非目标 |
| `project-docs/2026-04-05-proma-alignment-layering.md` | 从项目实施角度拆分模块与验收路径 | `guides/vertical-proma-adoption-playbook.md` | 变成工作包、模块映射模板、验收矩阵、退出条件 |
| `project-docs/2026-04-07-vertical-proma-boundary-standard.md` | 早期边界标准沉淀 | `standards/vertical-proma-boundary-standard.md` | 已被提升为主规范的一部分 |
| `skill-docs/boundary-standard.md` | skill 级边界速查 | `standards/vertical-proma-boundary-standard.md` | 保留核心判断规则，并扩展为正式标准 |
| `skill-docs/vertical-kernel-canvas.md` | kernel 最小模板 | `templates/vertical-proma-kernel-manifest-template.md` | 扩展为完整 kernel manifest 写法 |
| `skill-docs/SKILL.md` | vertical-proma-design 方法论 | `README.md` + `standards/*` + `prompts/*` | 其 6 项输出物已对应到新包目录结构 |

## The Six Deliverables Mapping

旧 skill 里要求每个 vertical 交付 6 个输出物。现在它们分别落在下面位置：

1. `boundary map`
   - `standards/vertical-proma-boundary-standard.md`
2. `hardness profile`
   - `standards/vertical-proma-hardness-runtime-standard.md`
3. `vertical kernel manifest`
   - `templates/vertical-proma-kernel-manifest-template.md`
4. `capability provenance map`
   - `standards/vertical-proma-capability-provenance-standard.md`
5. `runtime support matrix`
   - `standards/vertical-proma-hardness-runtime-standard.md`
   - `standards/vertical-proma-capability-provenance-standard.md`
6. `compiled prompt inputs`
   - `prompts/vertical-proma-prompt-compilation-standard.md`

## Recommended Usage

第一次接手一个平台时：

1. 先读 `README.md`
2. 再读 `standards/vertical-proma-boundary-standard.md`
3. 再读 `architecture/`
4. 再读 `standards/`
5. 再拿 `templates/vertical-proma-kernel-manifest-template.md` 填自己的 vertical
6. 最后用 `guides/vertical-proma-adoption-playbook.md` 排实施路径

只有在下面场景，才建议再回头看旧材料：

- 想知道这些规范最初是从哪个项目抽出来的
- 想看“从一个具体平台迁移到通用规范”的思路
- 想补充来源案例或做对照复核

## Maintenance Rule

后续更新时：

- 新规范优先写入 `architecture/`、`standards/`、`guides/`、`mappings/`、`benchmarks/`、`sync/`、`templates/`、`prompts/`
- 旧 `project-docs/`、`skill-docs/` 不再承担主规范职责
- 如果旧材料里出现新的有效经验，应抽象后回写到主规范，而不是继续把新知识堆在 legacy 目录
