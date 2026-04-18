# Vertical PROMA Benchmark Suite Index Template

## Goal

这是一份测试套件总索引母版。

用途：

- 把功能测试、性能测试、兼容性测试、安全测试、易用性测试、界面测试统一挂起来
- 明确每类 benchmark 和 results 页的对应关系
- 让执行模型知道应该去填哪一份结果

建议复制成：

- `benchmarks/<project>-benchmark-suite-index.md`

## Template

```md
# <PROJECT> Benchmark Suite Index

- 项目：
- 更新时间：
- 负责人：
- 真实前端入口：
- 真实后端入口：
- 日志位置：
- 截图位置：

## 总规则

- 本项目测试遵循：
  - `benchmarks/vertical-proma-test-benchmark-suite-standard.md`
  - `benchmarks/vertical-proma-acceptance-test-matrix.md`

## Benchmark 对照表

| 测试类别 | Benchmark 文件 | Results 文件 | 是否已执行 | 当前结论 | 备注 |
|---|---|---|---|---|---|
| 功能测试 | `benchmarks/<project>-functional-benchmark.md` | `benchmarks/<project>-functional-benchmark-results.md` | 否 | 未开始 | |
| 性能测试 | `benchmarks/<project>-performance-benchmark.md` | `benchmarks/<project>-performance-benchmark-results.md` | 否 | 未开始 | |
| 兼容性测试 | `benchmarks/<project>-compatibility-benchmark.md` | `benchmarks/<project>-compatibility-benchmark-results.md` | 否 | 未开始 | |
| 安全测试 | `benchmarks/<project>-security-benchmark.md` | `benchmarks/<project>-security-benchmark-results.md` | 否 | 未开始 | |
| 易用性测试 | `benchmarks/<project>-usability-benchmark.md` | `benchmarks/<project>-usability-benchmark-results.md` | 否 | 未开始 | |
| 界面测试 | `benchmarks/<project>-ui-benchmark.md` | `benchmarks/<project>-ui-benchmark-results.md` | 否 | 未开始 | |
| 长问题专项（可选） | `benchmarks/<project>-long-question-benchmark.md` | `benchmarks/<project>-long-question-benchmark-results.md` | 否 | 未开始 | |

## 当前缺口

- 还没创建的 benchmark：
- 还没创建的 results 页：
- 还没执行的测试类别：

## 执行顺序建议

1. 先功能测试
2. 再易用性测试
3. 再界面测试
4. 再性能测试
5. 再兼容性测试
6. 再安全测试

如果项目强依赖 provider / model / MCP 差异，也可以把兼容性测试提前。
```
