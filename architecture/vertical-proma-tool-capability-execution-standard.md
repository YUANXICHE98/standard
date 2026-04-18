# Vertical PROMA Tool And Capability Execution Standard

## Goal

这份文档定义通用的工具与 capability 执行子系统。

它回答：

- 工具怎么注册
- capability 怎么暴露
- resolver / dispatcher / executor / return path 怎样统一
- approval / side effect / timeout / retry 在哪里拦截

## Core Rule

一个 capability 只有同时具备：

- registry entry
- resolver
- dispatcher
- executor
- result normalization
- state writeback

才算真正进入执行层。

## Execution Pipeline

标准流水线：

1. resolve
2. availability check
3. permission / approval check
4. dispatch
5. execute
6. normalize result
7. write back events / trace / artifacts / state

## Tool Registry

每个 tool 至少定义：

- id
- title
- description
- input schema
- availability rule
- permission class
- executor binding

## Resolver

负责：

- 从 turn / prompt / binding 中识别能力引用
- 解析 capability id / version
- 校验 support status

## Dispatcher

负责：

- 把已解析能力分发到正确 executor
- 附加 timeout / retry / cancellation token

## Executor

负责：

- 真正执行工具或能力
- 返回 raw result
- 抛出结构化错误

## Result Normalization

执行完成后至少要产出：

- normalized result
- events
- trace refs
- artifact candidates
- failure envelope if needed

## Side-Effect Classes

至少分：

- `none`
- `reversible`
- `approval-required`
- `high-stakes`

side effect class 决定是否进入 approval intercept。

## Timeout / Retry

每个 capability 应声明：

- default timeout
- retry policy
- retry safety

## Capability Load / Unload

必须支持：

- load into visible scope
- unload from visible scope
- deprecate without breaking old sessions

## Migration

版本升级时至少支持：

- version resolution
- compatibility check
- migration strategy binding

## Acceptance

一个平台只有满足下面条件，tool/capability execution 才算接通：

1. 有 registry / resolver / dispatcher / executor 全链路
2. side-effect 与 approval 有明确拦截点
3. 结果会回流到 events / trace / artifacts / state
4. version migration 可管理
