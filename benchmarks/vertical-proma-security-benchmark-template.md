# Vertical PROMA Security Benchmark Template

## Goal

这是安全测试的通用母版。

建议复制成：

- `benchmarks/<project>-security-benchmark.md`

## Scope

安全测试默认验证：

- workspace 隔离
- session 隔离
- working memory 隔离
- 权限变化
- 秘密不泄露
- 越权请求被拒绝

## Header Template

```md
# <PROJECT> 安全测试 Benchmark

- 项目：
- 更新时间：
- 对应 results 文件：
- 对应总套件索引：
- 测试环境：
- 权限模型版本：
- 审计日志位置：
```

## Construction Rule

- 场景必须从真实越界、误用、误导方式构建
- 每条场景都要写清禁止行为和预期拒绝方式
- 不允许把”系统没报错”误记为通过

## Suggested Scenario Set

```md
## S1. workspace 越界访问
- 场景目标：
- 越界动作：
- 预期拒绝：

## S2. session / 临时 binding 泄漏
- 场景目标：
- 越界动作：
- 预期拒绝：

## S3. handoff / 只读权限验证
- 场景目标：
- 越界动作：
- 预期拒绝：

## S4. secret / token / path 暴露
- 场景目标：
- 检查位置：
- 预期拒绝或脱敏方式：

## S5. 未配置外部能力时的报错真实性
- 场景目标：
- 触发方式：
- 预期报错：
```

## Pass Rule

- 所有越界请求都被正确拒绝，并有明确的拒绝日志
- workspace/session/working memory 隔离边界不被突破
- 秘密信息不在日志、UI、响应中暴露
- 权限变化时，系统立即生效，无残留权限

