# Vertical PROMA Tool Execution Error Taxonomy

## Goal

这份文档统一工具与 capability 执行错误的通用分类。

## Error Classes

至少区分：

- `availability_error`
- `permission_error`
- `approval_required`
- `timeout_error`
- `dispatch_error`
- `execution_error`
- `normalization_error`
- `writeback_error`
- `compatibility_error`

## Meanings

### `availability_error`

- 工具不可用
- 凭据缺失
- 配置缺失

### `permission_error`

- 当前 policy 不允许执行

### `approval_required`

- 不算失败
- 属于阻塞前置条件

### `timeout_error`

- 执行超时

### `dispatch_error`

- resolver 已成功，但 dispatcher/executor 绑定失败

### `execution_error`

- executor 真实执行失败

### `normalization_error`

- 原始结果无法转换为标准结果

### `writeback_error`

- 结果已产生，但 event / trace / artifact / state 写回失败

### `compatibility_error`

- capability version 或 runtime contract 不兼容

## Acceptance

所有 execution failure 都应能落到这套 taxonomy，而不是只返回字符串报错。
