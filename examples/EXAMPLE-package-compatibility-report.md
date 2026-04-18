# EXAMPLE Package Compatibility Report

说明：

- 本文件是示例，不是规范真相
- 真正检查域与阻塞规则以主规范为准

## EXAMPLE Report

```json
{
  "packageId": "vertical-medical-review",
  "targetPlatform": "vertical-proma-shell-v1",
  "status": "warning",
  "checks": [
    {
      "checkId": "kernel-schema-version",
      "domain": "kernel",
      "status": "pass",
      "message": "kernel schema compatible",
      "blocking": false
    },
    {
      "checkId": "approval-runtime-support",
      "domain": "runtime",
      "status": "fail",
      "message": "target platform lacks revise-capable approval UI",
      "blocking": true
    },
    {
      "checkId": "trace-redaction-policy",
      "domain": "origin",
      "status": "warning",
      "message": "trace export policy differs",
      "blocking": false
    }
  ],
  "blockers": [
    "approval-runtime-support"
  ],
  "warnings": [
    "trace-redaction-policy"
  ]
}
```
