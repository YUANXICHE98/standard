# Vertical PROMA Artifact Immutability And Supersede Standard

## Goal

这份标准解决：

- artifact lifecycle 有了，但 published 后到底还能不能改、怎么 supersede 还不够硬

## Core Rule

- `committed artifact` 可以受控补充元数据
- `published artifact` 默认不可原地改写业务内容
- 业务内容更新必须创建新 artifact，并建立 supersede 链

## Artifact Classes

至少区分：

- `working artifact`
- `committed artifact`
- `published artifact`
- `archived artifact`

## Immutability Rules

### Working Artifact

- 可编辑
- 可被覆盖

### Committed Artifact

- 内容默认冻结
- 允许追加非业务关键元数据

### Published Artifact

- 不允许原地修改核心 payload
- 只能通过 `supersede` 生成新版本

## Supersede Contract

```js
const SupersedeRelation = {
  relationId: '<relation-id>',
  oldArtifactId: '<artifact-id>',
  newArtifactId: '<artifact-id>',
  reason: '<reason>',
  createdAt: '<timestamp>'
}
```

## Archive Vs Supersede

- `archive`
  表示下线保留，不代表被新版本替代
- `supersede`
  表示逻辑位置被新版本替代

## Rollback Rule

如果外部系统已消费 published artifact：

- rollback 不应通过修改旧 artifact 实现
- 应创建新的修正 artifact 或回滚 artifact

## Acceptance

一个平台只有满足下面条件，artifact immutability 才算接通：

1. published artifact 不可原地覆盖
2. supersede 有正式关系对象
3. archive 与 supersede 语义分离
4. rollback 不依赖篡改历史 artifact

## Common Failure Modes

- published artifact 被原地修改，破坏历史一致性
- supersede 关系未建立，旧引用无法追溯新版本
- archive 与 supersede 混用，下线与替代语义混淆
- rollback 直接修改历史 artifact，破坏不可变性
- working artifact 未正确升级到 committed/published，导致产物丢失
- supersede 链断裂，无法完整追溯版本历史
