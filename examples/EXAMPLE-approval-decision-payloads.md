# EXAMPLE Approval Decision Payloads

说明：

- 本文件是示例，不是规范真相
- 审批字段和状态以主规范为准

## EXAMPLE Approval Request

```json
{
  "approvalId": "approval-publish-001",
  "decisionObjectRef": "artifact:paper-draft-v3",
  "requestedAction": "publish_artifact",
  "status": "requested",
  "expiresAt": "2026-04-09T12:00:00Z"
}
```

## EXAMPLE Approve Payload

```json
{
  "decision": "approve",
  "actorId": "reviewer-01",
  "rationale": "内容已复核，可进入发布态。",
  "revisionPatch": null
}
```

## EXAMPLE Reject Payload

```json
{
  "decision": "reject",
  "actorId": "reviewer-01",
  "rationale": "存在未引用结论，不能发布。",
  "revisionPatch": null
}
```

## EXAMPLE Revise Payload

```json
{
  "decision": "revise",
  "actorId": "reviewer-01",
  "rationale": "补充 grounding，并重写结论段。",
  "revisionPatch": {
    "patchId": "patch-approval-publish-001",
    "approvalId": "approval-publish-001",
    "targetRef": "artifact:paper-draft-v3",
    "fields": [
      {
        "path": "$.sections.conclusion",
        "op": "replace",
        "value": "仅保留有证据支持的结论。"
      }
    ],
    "note": "重写结论后再提交。"
  }
}
```
