# Vertical PROMA Skill MCP Product Usage Guide

## Goal

这份文档只回答“产品怎么用 `Skill + MCP`”。

它不负责测试规范，不负责 bug 台账，也不负责项目排障。

如果要看测试防呆，请去：

- `/Users/cheyuanxi/Desktop/vertical-proma-docs-2026-04-07/benchmarks/vertical-proma-acceptance-test-matrix.md`
- `/Users/cheyuanxi/Desktop/vertical-proma-docs-2026-04-07/guides/vertical-proma-quickstart-checklist.md`

## Product-Side Interpretation

你说的 `Skill + MCP`，放在产品使用上，应该理解成：

- `Skill` 是用户要发起的业务动作模板
- `MCP` 是这个动作背后可能会用到的执行和连接能力

但产品默认不应该让终端用户自己去拼这些技术对象。

正确形态是：

- 用户选业务目标
- 系统根据业务目标自动装配合适的 `Skill`
- 系统再根据 `Skill` 和当前环境绑定合适的 `MCP`
- 页面展示给用户的是“我现在能做什么”和“我当前连了什么业务能力”

不是：

- 让用户先看一堆 MCP 名字
- 让用户自己猜哪个 Skill 能干这件事

## End User View

终端用户应该感受到的是：

- 我现在能提什么问题
- 系统会调用什么类型的能力
- 如果失败，失败在哪一步
- 下一步我还能做什么

终端用户不应该先理解：

- SSE 是不是真的
- 这个 MCP server 名字叫什么
- session transport 是不是重连了

这些属于调试视角，不是默认产品视角。

## Three Product Modes

### 1. Normal Use

- 只显示业务动作和业务对象
- `MCP` 隐藏在背后
- Skill 也不一定显式叫 Skill，可以表现成“分析”“回测”“入库”“检索”“生成方案”

### 2. Advanced Use

- 可以展开看这次动作调用了哪些能力
- 可以看到模型、数据源、检索、执行通道
- 适合高级用户和平台运营者

### 3. Builder Use

- 可以显式组合 `Skill + MCP + 资源`
- 但这是搭平台，不是日常使用产品

## UI Translation Rule

`Skill + MCP` 在产品里必须被翻译成人话。

例如不要直接说：

- `已连接 Session`
- `MCP 已绑定`
- `registry ready`

而应该说：

- 已连接模型
- 已连接行情数据
- 已连接知识检索
- 已连接策略执行
- 当前结果来自本次真实分析

## Product Constraint

只要产品声称“这个动作能做”，就必须真的能通过背后的 `Skill + MCP + runtime` 路径做出来。

否则产品应该：

- 明确报错
- 明确说未接通
- 明确说当前只支持部分能力

不能用一个像答案的壳去顶。
