# Vertical PROMA Runtime Truth Test Standard

## Goal

这份标准解决：

- 已经有 `real / partial / planned`
- 但怎样证明它是真的，不是 UI 文案

## Core Rule

任何被标成 `real` 的对象，都必须通过 truth test。

truth test 不是单元测试替代品，而是“能力声明是否属实”的专门验证。

## Truth Test Domains

最少分 4 类：

1. `runtime truth`
2. `capability truth`
3. `event truth`
4. `artifact truth`

## Runtime Truth

要验证：

- runtime kind 是否真实存在
- queue / stop / resume / approval / recovery 是否真可用
- UI 上的 runtime label 是否和实现一致

## Capability Truth

要验证：

- registry 中存在
- resolver 可识别
- executor 可执行
- 执行结果回到 event / trace / artifact

如果只做到前两步，只能标 `partial`。

## Event Truth

要验证：

- 声称存在的 lifecycle 事件是否真会发出
- payload 是否带齐 scope / refs
- blocked -> resumed / failed -> recovered 是否真实可回放

## Artifact Truth

要验证：

- 产物是否真的写入 artifact store
- lifecycle 是否真更新
- published / superseded 是否真实存在，而不是只改前端标签

## Truth Test Report

```js
const RuntimeTruthReport = {
  subjectId: '<runtime-or-capability-id>',
  declaredStatus: 'real',
  verifiedStatus: 'partial',
  checks: [
    {
      checkId: '<check-id>',
      status: 'pass',
      evidence: '<event-or-artifact-ref>'
    }
  ]
}
```

## Demotion Rule

如果验证结果低于声明：

- `real -> partial`
- `partial -> planned`

不得维持原 UI 标注。

## Acceptance

一个平台只有满足下面条件，truth test 才算接通：

1. 有独立 truth test 报告
2. 有证据链，不靠人工口头确认
3. 验证失败会触发状态降级

## Common Failure Modes

- UI 显示 `real`，但运行时实际只有 prompt routing
- capability 在 registry 存在，但 executor 未绑定或无法执行
- 事件声称发出，但 payload 缺失关键 refs 无法关联
- artifact 标记为 published，但实际只改了前端标签，未写入 artifact store
- truth test 失败后仍维持原 UI 标注，未触发降级
- 验证报告依赖人工口头确认，无自动化证据链
