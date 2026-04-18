# Vertical PROMA PROMA Release Alignment Checklist

## Goal

这是一份每次跟进上游 `PROMA` release 时可直接使用的检查清单。

## Checklist

1. 记录 upstream version / commit
2. 更新 upstream diff report
3. 标记受影响 shared shell components
4. 更新 ecosystem alignment matrix
5. 对每个受影响组件做 adopt / adapt / reject / defer 决策
6. 运行 compatibility gates
7. 更新 apply plan
8. 执行组件级更新
9. 运行 runtime truth tests
10. 运行 acceptance matrix
11. 产出 verification report
12. 更新 local divergence notes

## Exit Rule

没有完成这 12 步，就不算完成一次正规的上游 release 对齐。
