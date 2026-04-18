# EXAMPLE Runtime Truth Report

说明：

- 本文件是示例，不是规范真相
- `real / partial / planned` 的定义以主规范为准

## EXAMPLE Report

```json
{
  "subjectId": "codex-agent",
  "declaredStatus": "real",
  "verifiedStatus": "partial",
  "checks": [
    {
      "checkId": "queue-supported",
      "status": "pass",
      "evidence": "run.created -> run.started -> queue slot allocated"
    },
    {
      "checkId": "approval-resume",
      "status": "pass",
      "evidence": "run.blocked -> approval.decided -> run.resumed"
    },
    {
      "checkId": "subagents-supported",
      "status": "fail",
      "evidence": "no subagent orchestration events observed"
    }
  ]
}
```

## Interpretation

这个例子表达的是：

- 声明值是 `real`
- 但验证后只能算 `partial`
- 因为仍有关键能力没有闭环证据
