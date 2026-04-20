# Vertical PROMA Agent Scheduling Policy Standard

## Goal

这份文档把 `agent orchestration` 再往下推进到调度策略层。

## Policy Dimensions

最少定义：

- priority
- fairness
- concurrency limit
- retry budget
- starvation prevention
- blocked-run handling

## Priority

建议至少支持：

- `system-critical`
- `user-blocking`
- `background`

## Fairness

默认策略不应让单一 workspace 或单一 session 长期占满队列。

## Concurrency

至少限制：

- per workspace
- per project
- per user
- global

## Retry Budget

每个 run 应有明确：

- max retries
- retry cooldown
- retry safety class

## Starvation Prevention

调度器应支持：

- aging
- queue rotation
- blocked-run separation

## Blocked Run Handling

- blocked run 不应继续占用 active execution slot
- approval 后恢复时应重新入调度器

## Acceptance

若没有这些策略，orchestrator 只能算概念性存在，不算成熟 agent runtime。

## Common Failure Modes

- 单一 workspace/session 长期占满队列，导致其他任务饥饿
- blocked run 持续占用 active slot，阻塞新任务启动
- 无限 retry 导致资源耗尽或外部系统被频繁调用
- priority 设置不当，用户阻塞任务被后台任务挤压
- concurrency 限制过松导致系统资源不足
- approval 后恢复未重新入调度器，任务丢失
