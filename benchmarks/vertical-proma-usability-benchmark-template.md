# Vertical PROMA Usability Benchmark Template

## Goal

这是易用性测试的通用母版。

建议复制成：

- `benchmarks/<project>-usability-benchmark.md`

## Scope

易用性测试默认验证：

- 用户是否知道下一步做什么
- 澄清、报错、恢复是否讲人话
- 完成一步后是否容易继续下一步

## Construction Rule

- 必须先写用户画像
- 问题按用户任务族构建
- 每条场景都要判断“用户能不能继续”

## Suggested Scenario Set

```md
## 用户画像
- Persona A:
- Persona B:
- Persona C:

## U1. 首次进入
- 用户画像：
- 当前任务：
- 预期下一步：

## U2. 澄清流程
- 用户画像：
- 当前任务：
- 预期系统帮助：

## U3. 错误恢复
- 用户画像：
- 当前任务：
- 失败条件：
- 预期系统帮助：

## U4. 完成一步后的继续动作
- 用户画像：
- 当前任务：
- 预期系统帮助：
```

