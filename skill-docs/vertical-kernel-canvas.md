# Vertical Kernel Canvas

Use this canvas to define a new vertical Proma before writing prompts.

```md
# Vertical Kernel Manifest

## 1. Identity
- id:
- name:
- mission:
- target users:
- non-goals:

## 2. Domain Entities
- entity 1:
- entity 2:
- entity 3:

For each entity:
- why it matters
- key fields
- lifecycle state

## 3. Task Families

### Task Family: <name>
- goal:
- trigger:
- primary user:
- required inputs:
- expected outputs:
- success condition:
- failure condition:

Hardness:
- epistemic openness:
- execution depth:
- side-effect risk:
- artifact specificity:
- coordination complexity:
- recovery cost:

Runtime:
- chat or agent:
- approval required actions:
- required capabilities:
- optional capabilities:

## 4. Artifact Schemas

### Artifact: <name>
- purpose:
- required fields:
- forbidden content:
- grounding requirements:
- display summary rule:
- storage / memory rule:

## 5. Capability Provenance

### Capability: <name>
- kind:
- origin: proma-shared / vertical-native / third-party
- alignmentDecision: adopt / adapt / local-only / reject
- runtimeKinds:
- supportedEngines:
- supportStatus: real / partial / planned
- rationale:

## 6. Policies
- approval policy:
- high-stakes checks:
- grounding policy:
- fallback policy:
- escalation policy:

## 7. Evaluation
- what a good answer means:
- what a good artifact means:
- what counts as unsafe:
- what should trigger retry:
- what should trigger human review:

## 8. Prompt Compilation Inputs
- shared shell additions:
- vertical appendix:
- per-task variables:
```

## Minimal Rule

If you cannot fill this canvas, you do not yet understand the vertical domain well enough to write a reusable prompt.
