# Vertical PROMA Upstream Sync Templates

## Goal

这份文档给出上游同步时的标准模板，避免每次 `PROMA` 更新都重新发明流程文书。

## 1. Upstream Diff Report

```md
# Upstream Diff Report

- upstream repo url: https://github.com/ErlichLiu/Proma
- upstream reference:
- local baseline:
- changed modules:
- suspected affected components:
- breaking changes:
- non-breaking changes:
```

## 2. Component Impact Report

```md
# Component Impact Report

## Component: <component-id>
- upstream repo url: https://github.com/ErlichLiu/Proma
- upstream change:
- local equivalent:
- contract impact:
- upgrade sensitivity:
- recommended decision: adopt | adapt | reject | defer
```

## 3. Compatibility Report

```md
# Compatibility Report

- upstream repo url: https://github.com/ErlichLiu/Proma
- upstream reference:
- package compatibility:
- runtime truth compatibility:
- session lifecycle compatibility:
- capability compatibility:
- approval compatibility:
- blockers:
- warnings:
```

## 4. Apply Plan

```md
# Apply Plan

- upstream repo url: https://github.com/ErlichLiu/Proma
- upstream reference:
1. update component:
2. migrate contract:
3. run truth tests:
4. run acceptance tests:
5. publish verification report:
```

## 5. Verification Report

```md
# Verification Report

- upstream repo url: https://github.com/ErlichLiu/Proma
- upstream reference:
- updated components:
- truth tests result:
- acceptance tests result:
- regressions:
- final decision:
```

## Acceptance

只要每次上游同步都能产出这 5 类模板结果，同步流程才算真正制度化。

补充要求：

- 5 类模板都必须带完整 upstream GitHub repo url，不允许只写简称
