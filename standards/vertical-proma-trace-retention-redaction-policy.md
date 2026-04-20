# Vertical PROMA Trace Retention And Redaction Policy

## Goal

这份标准解决：

- `TraceEnvelope` 定义了，但 trace 要保存多久、如何脱敏、哪些能导出还没定

## Trace Classes

最少分两类：

- `debug trace`
- `audit trace`

### Debug Trace

用途：

- 排错
- 性能定位
- 开发调试

特点：

- 保留时间较短
- 可包含较多技术细节

### Audit Trace

用途：

- 审批追溯
- 产物责任链
- 高风险操作记录

特点：

- 保留更久
- payload 必须更严格脱敏

## Redaction Rules

默认需要脱敏：

- token / api key / secret
- 本地绝对路径
- 私有用户标识
- 外部系统敏感 payload

## Retention Rules

建议至少定义：

- debug trace retention
- audit trace retention
- archived trace retention
- export trace retention

具体保留天数可以平台自定，但必须是结构化策略，不允许“永久保留”默认裸奔。

## Export Rules

导出 trace 前必须：

- redaction
- scope check
- artifact / approval / user info 清理

## Linkage Rules

裁剪 trace 时不得破坏最小关联链：

- run -> trace
- trace -> artifact
- trace -> approval

## Acceptance

trace policy 只有满足下面条件才算合格：

1. 有 trace class
2. 有 redaction rules
3. 有 retention rules
4. 有 export rules

## Common Failure Modes

- debug trace 与 audit trace 未区分，导致审计链断裂或敏感信息泄露
- token/secret 未脱敏，导出时暴露安全凭证
- 保留时间未定义，trace 永久裸奔或被意外清理
- 导出前未做 scope check，泄露跨 workspace 信息
-裁剪 trace 时破坏 run/artifact/approval 关联链，无法追溯
- 本地绝对路径未脱敏，暴露用户系统信息
