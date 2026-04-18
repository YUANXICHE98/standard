# EXAMPLE Session Manifest And Turn Envelope

说明：

- 本文件是示例，不是规范真相
- 字段定义仍以 `architecture/vertical-proma-canonical-data-model.md` 为准

## EXAMPLE `SessionManifest`

```json
{
  "sessionId": "sess-research-default-001",
  "projectId": "proj-drug-discovery",
  "profileId": "research-default",
  "runtimeKind": "agent",
  "policy": {
    "permission": "approval-gated",
    "thinking": "enabled",
    "effort": "high",
    "budget": "standard"
  },
  "context": {
    "sources": ["working-memory", "published-artifacts", "kernel-appendix"],
    "memoryScopes": ["project"],
    "artifactScopes": ["project", "session"],
    "workspaceScopes": ["workspace-default"]
  },
  "capabilityBindingRef": "binding-research-default-001",
  "lifecycle": {
    "resumable": true,
    "branchable": true,
    "mergeable": true
  }
}
```

## EXAMPLE `TurnEnvelope`

```json
{
  "turnId": "turn-2026-04-08-001",
  "sessionId": "sess-research-default-001",
  "input": "整理 2024-2026 的候选文献并给出实验假设。",
  "temporaryPolicy": {
    "permission": "approval-gated",
    "thinking": "enabled",
    "effort": "high"
  },
  "temporaryBinding": {
    "pinned": ["sibyl-literature", "tavily"],
    "temporary": ["pdf"]
  },
  "carryback": {
    "persistToSession": ["latestLiteratureSummary", "activeHypothesisSet"],
    "volatileOnly": ["rawSearchScratchpad"]
  }
}
```
