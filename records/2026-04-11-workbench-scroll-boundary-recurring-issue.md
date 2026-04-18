# Workbench Scroll Boundary Recurring Issue

日期：2026-04-11
类型：通用前端工作台经验
适用范围：所有按 Vertical PROMA 形态实现的桌面/网页工作台

## 为什么要单独记这条

这不是某一个项目的偶发样式问题，而是已经反复出现的实现错误：

- 页面看起来“差不多能用”
- 但真实测试一进项目就会发现滚动边界错了
- 最后表现为整页在滚，或者上中下结构一起被挤坏

这类问题如果不作为通用经验写回 `VERTICAL`，后面做别的 vertical 时还会重复犯。

## 典型错误形态

### 错误 1

把“不要整页长滚”理解成：

- 只要 `body` 不滚就算修好

这不够。

真正需要的是：

- 工作台骨架稳定
- 只有指定容器滚
- 用户感知到的是“线程在滚”或“侧栏在滚”
- 而不是“整块工作台在被挤压”

### 错误 2

容器层级太多，但没有明确哪个容器负责滚动。

常见现象：

- `body` 不滚了
- 但中心卡片高度被上方摘要区吃掉
- 输入框和按钮溢出到卡片外
- 线程区虽然声明了 `overflow:auto`，但实际没有拿到高度

### 错误 3

把 inspect / runtime / capability 这类次级信息塞进主对话卡。

结果：

- 主卡本来应该只保留 `header / thread / composer`
- 却额外塞入 execution target、大块说明、运行信息
- 造成中心线程高度被持续压缩

### 错误 4

把“文件区不要太窄”和“文件区升成主工作区”混为一谈。

正确做法：

- 文件区可以更可读
- 但仍然应属于辅助面板或明确的次级阅读面

错误做法：

- 一发现右侧太窄，就把文件区直接提成主内容区

## 正确标准

对 Vertical PROMA 工作台，滚动边界至少要满足下面 4 条：

1. 页面级 viewport 固定，不出现网页式无限下滚
2. 中央工作台必须是明确的三段式：
   - 上：header / context header
   - 中：thread / result canvas
   - 下：composer / action bar
3. 中间 thread 自己滚，不允许靠整个主卡外溢来“假装可滚”
4. 右侧 panel 自己滚，不把主工作台一起带着滚

## 实现约束

任何 vertical workbench 都要优先检查这些点：

- 父容器是否真的有 `min-height: 0`
- 承担滚动的容器是否真的拿到了稳定高度
- 顶部 summary 区是否被限制为固定高度或内部滚动
- 主对话卡里是否混入了不该放在主路径里的 inspect 信息
- `body / html / main-content / workspace-shell / main-column / thread / side-panel` 六层里，到底谁负责滚动，必须唯一明确

## 验收方式

不能只看视觉。

至少要同时验证：

1. Playwright 真实进入项目页
2. 检查 `documentElement.scrollHeight === clientHeight` 或同级别 viewport 锁定证据
3. 检查 thread 容器自身 `overflowY=auto`
4. 检查 side panel 容器自身 `overflowY=auto`
5. 检查 composer 没有溢出到主卡外

## 对后续所有 vertical 的要求

以后凡是再做：

- ScienceForge
- QuantFlow
- Knowledge Graph
- 其他 vertical workspace

只要出现“页面不对劲，像网页在往下长”“对话区和输入区一起被挤动”这种症状，
优先按这份经验排查，不要再先做局部样式微调。

## 补充教训：只修滚动，不修输入心智，用户还是会觉得不像对话框

这次 ScienceForge 还暴露出一个经常被低估的问题：

- 即使滚动边界收住了
- 如果输入区没有清楚的发送范式
- 用户还是会直接判断“这不像真正可用的 chat / agent 工作台”

典型错误：

- 只有发送按钮，没有明显键盘手势
- 只有 `Cmd/Ctrl+Enter`，却没有告诉用户
- 为了补救又想再做一个独立悬浮聊天框，结果把主工作台拆成两套入口

更合理的做法：

1. 中央主工作台仍然是唯一正式输入面
2. 明确提示 `Enter / Shift+Enter / Cmd(Ctrl)+Enter` 的行为
3. 如果要加右下角浮层，只能是“回到主输入区 / 快捷切换 agent”的快捷条
4. 不要再做第二套真正独立的聊天框，否则会破坏 session-centric workbench

结论：

- 这类问题本质上是 `workbench layout contract` 错了
- 不是单个组件的 margin / padding 小问题
