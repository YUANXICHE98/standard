# Vertical PROMA Compatibility Benchmark Template

## Goal

这是兼容性测试的通用母版。

建议复制成：

- `benchmarks/<project>-compatibility-benchmark.md`

## Scope

兼容性测试默认验证：

- 不同运行环境
- 不同 provider / model / MCP 组合
- 不同对象类型
- 不同版本或 package 条件

## Header Template

```md
# <PROJECT> 兼容性测试 Benchmark

- 项目：
- 更新时间：
- 对应 results 文件：
- 对应总套件索引：
- 测试环境列表：
- provider / model 组合列表：
- MCP 组合列表：
- 截图位置：
```

## Construction Rule

- 每条场景都要明确”变的是哪一层”
- 要区分可接受差异和不可接受不兼容

## Suggested Scenario Set

```md
## C1. 浏览器 / 渲染环境差异
- 变量：
- 预期：

## C2. provider / model 差异
- 变量：
- 预期：

## C3. MCP 可用性组合差异
- 变量：
- 预期：

## C4. 对象类型 / 市场类型差异
- 变量：
- 预期：

## C5. package / manifest / capability version 差异
- 变量：
- 预期：
```

## Pass Rule

- 每个测试环境组合都能正常运行核心功能链路
- 不同 provider/model 组合下，功能行为一致或差异可解释
- MCP 可用性变化时，系统能正确降级或提示用户
- 版本差异不导致数据丢失或状态异常

