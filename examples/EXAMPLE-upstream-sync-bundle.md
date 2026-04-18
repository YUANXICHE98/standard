# EXAMPLE Upstream Sync Bundle

说明：

- 本文件是示例，不是规范真相
- 真正同步流程仍以 `PROMA upstream sync protocol` 和相关模板为准

## EXAMPLE Upstream Diff Report

- upstream reference: `proma@2026.04.01`
- local baseline: `proma@2026.03.14`
- changed modules:
  - `agent-orchestrator`
  - `chat-tool-registry`
  - `permission service`

## EXAMPLE Component Impact

### Component: `agent-orchestrator`

- upstream change: added blocked-run resume token validation
- local equivalent: `agent-orchestrator`
- contract impact: medium
- upgrade sensitivity: very-high
- recommended decision: `adopt`

### Component: `tool-registry`

- upstream change: extra availability metadata
- local equivalent: `tool-registry`
- contract impact: low
- upgrade sensitivity: high
- recommended decision: `adapt`

## EXAMPLE Apply Plan

1. update `agent-orchestrator` resume contract
2. extend `tool-registry` availability metadata
3. rerun runtime truth tests
4. rerun acceptance matrix

## EXAMPLE Verification Summary

- updated components:
  - `agent-orchestrator`
  - `tool-registry`
- truth tests result: pass
- acceptance tests result: pass
- final decision: sync accepted
