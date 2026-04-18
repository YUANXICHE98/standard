# Vertical PROMA Functional Benchmark Template

## Goal

这是功能测试的通用母版。

建议复制成：

- `benchmarks/<project>-functional-benchmark.md`

## Scope

功能测试默认验证：

- 真实功能链路是否存在
- 对象生命周期是否闭环
- agent / runtime / tool / artifact / approval 是否真实工作

## Header Template

```md
# <PROJECT> 功能测试 Benchmark

- 项目：
- 更新时间：
- 对应 results 文件：
- 对应总套件索引：
- 前端入口：
- 后端入口：
- 日志位置：
- 截图位置：
```

## Construction Rule

- 测试题或测试场景必须从真实任务目标出发
- 不得只按页面菜单或按钮枚举
- 每题至少写清目标、动作、失败条件、后续动作
- 只要涉及 UI，默认要求 Playwright + 日志联合验证

## Suggested Scenario Set

```md
## F1. 新建工作对象
- 目标：
- 前置条件：
- 执行动作：
- 预期对象变化：
- 预期界面变化：
- 预期日志变化：

## F2. 发起真实任务
- 目标：
- 用户画像：
- 实际输入：
- 失败条件：
- 后续动作：

## F3. 多阶段执行闭环
- 目标：
- 实际输入：
- 需要经过的阶段：
- 成功标志：
- 失败标志：

## F4. 产物生成与查看
- 目标：
- 关键产物：
- 产物应如何留痕：

## F5. 审批 / 中断 / 恢复
- 目标：
- 中断触发方式：
- 恢复方式：
- 预期留痕：

## F6. 发布 / 注册 / 回滚
- 目标：
- 前置条件：
- 预期对象 ID / artifact ID / trace：
```

## Pass Rule

- 每条核心功能链路都能回指真实对象、真实状态和真实证据
- 不出现“只看起来像成功”
- 失败时能明确暴露断点，而不是静默降级成假结果
