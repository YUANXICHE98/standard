# Vertical PROMA Ecosystem Alignment Matrix

## Goal

这份文档是 `PROMA` 生态对齐总表。

它的作用是把 `PROMA` 生态拆成稳定对齐域，然后明确：

- 哪些应视为上游 canonical contract
- 哪些是本地 shared-shell equivalent
- 哪些是 vertical extension point
- 哪些更新最敏感

## Baseline Rule

这张矩阵里的 `Upstream Canonical Meaning` 默认指向：

- `PROMA` GitHub 上游最新可见版本
- upstream repo url: `https://github.com/ErlichLiu/Proma`

而不是：

- 旧分析快照
- 本地残留副本
- 未注明时间点的历史理解

如果某一轮矩阵评审采用固定 tag / commit，而不是最新版本，必须在评审记录里单独注明原因。

评审记录不得只写 `Proma` 或只写版本号，必须带完整 GitHub 链接。

## Alignment Domains

| Domain | Upstream Canonical Meaning | Local Shared-Shell Equivalent | Vertical Extension Point | Upgrade Sensitivity | Sync Mode |
|---|---|---|---|---|---|
| provider layer | provider registry / model contract | provider-registry | provider metadata | high | direct-align |
| channel layer | request/response transport | channel-router | provider-specific auth extras | high | direct-align |
| chat runtime | chat service / continuation loop | chat-service | task formatting | high | contract-align |
| agent runtime | orchestrator / queue / resume | agent-orchestrator | domain checkpoints | very-high | direct-align |
| tool loop | tool registry + executor + return path | tool-execution pipeline | domain tool hints | high | contract-align |
| session lifecycle | session creation / hydrate / switch / resume | session-management subsystem | session profiles | very-high | direct-align |
| permission / approval | permission mode / approval chain | permission-policy-engine + approval-service | vertical approval policy | very-high | contract-align |
| event bus | shared event schema | event-envelope layer | extra domain events | high | direct-align |
| capability management | draft / validate / register / version | capability-registry + compiler | capability types | high | contract-align |
| artifact system | artifact lifecycle | artifact-service | artifact schemas | medium-high | contract-align |
| trace system | trace chain / debugging | trace-service | domain trace summaries | medium-high | contract-align |
| package system | package import / export | package-service | vertical package payload | high | watch-and-diff |
| mention / autocomplete | structured references | mention-parser + autocomplete source | domain capability entries | medium | adapt |

## Domain Interpretation Rule

对于每个对齐域，都必须先回答 4 个问题：

1. 上游的 canonical contract 是什么
2. 本地 shared shell 的等价模块是什么
3. 哪部分属于 vertical extension point
4. 上游更新后是 `direct-align`、`contract-align`、`adapt` 还是 `watch-only`

## Sync Mode Semantics

### `direct-align`

- 尽量保持上游契约原样
- 只允许最薄适配层

### `contract-align`

- 可以本地实现
- 但 contract surface 要跟上游对齐

### `adapt`

- 上游思路复用
- 本地语义允许不同

### `watch-only`

- 记录上游变化
- 不承诺自动同步

## High-Sensitivity Domains

优先级最高的对齐域：

- agent runtime
- session lifecycle
- permission / approval
- provider/channel

因为这些一旦偏离，上游更新就无法组件级同步。

## Acceptance

一个平台只有满足下面条件，才算具备生态对齐矩阵：

1. 所有关键域都有 alignment row
2. 每行都定义 upstream canonical meaning
3. 每行都定义 local equivalent 与 extension point
4. 每行都定义 upgrade sensitivity 与 sync mode
5. 矩阵所依据的 upstream canonical meaning 来自最新 GitHub 基线或显式记录的固定版本
