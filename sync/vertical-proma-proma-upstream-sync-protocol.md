# Vertical PROMA Upstream Sync Protocol

## Goal

这份文档定义：

- `PROMA` 上游一旦更新，Vertical PROMA 基座如何按组件级同步
- 怎样做到“不是重新人工分析整个仓库”，而是用固定协议做增量对齐

## Core Rule

不要把上游同步理解成“定期看看 GitHub”。

必须把上游同步变成固定流程：

1. `watch`
2. `diff`
3. `classify`
4. `decide`
5. `gate`
6. `apply`
7. `verify`

## Latest-Upstream Baseline Rule

凡是涉及下面这些动作：

- analysis
- comparison
- alignment review
- compatibility judgment
- acceptance verification

默认都必须以 `PROMA` GitHub 上游最新可见版本为基线。

并且必须显式带上上游仓库链接：

- `https://github.com/ErlichLiu/Proma`

禁止：

- 用陈旧本地快照当默认基线
- 用上一次分析留下的 commit 当长期默认基线
- 在没有注明时间点的情况下，引用过期 release / branch 结论

如果某次工作不是跟“最新上游”对齐，而是要对齐某个固定 release / commit，必须显式记录：

- upstream repo url
- branch / tag / commit
- fetched at
- why not latest

其中 `upstream repo url` 不能为空；对于当前文档包，默认应填写：

- `https://github.com/ErlichLiu/Proma`

## Sync Objects

每次同步都围绕下面对象进行：

- upstream commit / release
- affected shared-shell components
- affected contracts
- local compatibility report
- apply plan
- verification report

## Upstream Watchlist

至少维护以下 watchlist：

- provider / channel contracts
- chat runtime
- agent orchestrator
- tool registry / executor
- session lifecycle
- permission / approval
- shared event schema
- package / import-export contracts

## Sync Workflow

### 1. Watch

记录：

- upstream repo url
- upstream version
- upstream branch / tag / commit
- fetched at
- changed modules
- release notes
- relevant commits

### 2. Diff

把改动映射到本地组件目录：

- affected component ids
- affected contracts
- affected APIs

### 3. Classify

每项变更归类为：

- `adopt`
- `adapt`
- `reject`
- `defer`

### 4. Compatibility Gate

在真正应用前，必须检查：

- local component compatibility
- runtime truth compatibility
- package compatibility
- migration cost

### 5. Apply

按组件生成 apply plan，而不是大范围同步。

### 6. Verify

至少运行：

- runtime truth tests
- acceptance matrix
- component-specific regressions

## Sync Decision Matrix

| Decision | Meaning | Typical Action |
|---|---|---|
| `adopt` | 上游变更可直接吸收 | 升级本地组件实现 |
| `adapt` | 契约保留，但本地要做转换 | 写 adapter / migration |
| `reject` | 不适合当前基座 | 记录理由，保持本地实现 |
| `defer` | 先不跟 | 进入后续 watchlist |

## Required Outputs

每次同步最少产出：

1. `UpstreamDiffReport`
2. `ComponentImpactReport`
3. `CompatibilityReport`
4. `ApplyPlan`
5. `VerificationReport`

## Version Pinning

必须同时记录：

- current upstream reference
- local adopted upstream reference
- local divergence notes

但默认 pin 的起点必须来自“最新一次真实拉取的上游 GitHub 版本”，不能来自模糊口头记忆。

## One-Click Update Preconditions

所谓“一键更新组件”不是魔法，它成立的前提是：

1. Shared Shell 已组件化
2. 每个组件有稳定 contract
3. 有 upstream watchlist
4. 有 compatibility gates
5. 有 truth tests

## Acceptance

一个平台只有满足下面条件，才算建立了 `PROMA` 上游同步协议：

1. 能把上游变更映射到本地组件
2. 能做 adopt/adapt/reject/defer 决策
3. 能在 apply 前跑 compatibility gates
4. 能在 apply 后跑 verification
5. 分析与对齐基线默认来自最新上游 GitHub 版本
6. 所有同步记录都显式包含 upstream GitHub repo url
