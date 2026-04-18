---
name: vertical-proma-design
description: Design a reusable vertical Proma from any business domain by separating shared shell from vertical kernel, classifying task hardness, and producing a structured kernel manifest, capability provenance map, runtime support matrix, and compiled prompt inputs. Use when the user wants to adapt Proma logic to a new domain, define reuse boundaries, avoid rewriting giant prompts for each business, or quickly turn domain context into a vertical agent product spec.
---

# Vertical Proma Design

Use this skill when the goal is not to answer one business task, but to define a reusable vertical Proma for that business.

Do not start from prompt writing. Start from boundary definition.

## What To Produce

For any new domain, produce these outputs:

1. `boundary map`
2. `hardness profile`
3. `vertical kernel manifest`
4. `capability provenance map`
5. `runtime support matrix`
6. `compiled prompt inputs`

If the user asks for only one of them, still reason through the full set internally.

## Core Rule

Separate the system into:

- `shared shell`
- `vertical kernel`
- `prompt layer`
- `presentation layer`
- `operational integrations`

Prompt is never the source of truth. Prompt is compiled from the kernel.

## Workflow

### 1. Classify The Request

First decide whether each requested change belongs to:

- `shared shell`: provider/channel, chat runtime, agent runtime, event schema, permission, queue, retry, stop, tool loop
- `vertical kernel`: entities, task families, artifact schema, workflow graph, evaluation rubric, domain memory, risk policy
- `presentation`: UI copy, artifact visualization, navigation
- `integration`: external systems and business-specific tool bindings

Read `references/boundary-standard.md` for the exact decision rules.

### 2. Measure Hardness

Score each task family on:

- epistemic openness
- execution depth
- side-effect risk
- artifact specificity
- coordination complexity
- recovery cost

Do not confuse business domain with task hardness. A single domain can contain both low-hardness chat work and high-hardness agent work.

### 3. Build The Kernel

Create a structured `vertical kernel manifest` with:

- mission
- users
- entities
- task families
- artifacts
- capabilities
- policies
- evaluation

Use `references/vertical-kernel-canvas.md` as the template.

### 4. Compile Runtime Decisions

From the kernel, derive:

- which tasks are `chat`
- which tasks are `agent`
- which capabilities are `real`, `partial`, or `planned`
- which engines support which task families
- which actions require approval

Do not claim engine parity unless the runtime is real.

### 5. Compile Prompt Inputs

Generate three layers only:

- `shared shell prompt`
- `vertical kernel appendix`
- `task prompt`

Never write one giant blended prompt unless the user explicitly asks for a temporary stopgap.

## Output Format

When writing the design, use these section names:

1. `Shared Shell`
2. `Vertical Kernel`
3. `Task Hardness`
4. `Capability Provenance`
5. `Runtime Matrix`
6. `Prompt Compilation`
7. `Risks And Non-Goals`

## Important Constraints

- Do not let UI drive runtime claims.
- Do not let model/provider labels stand in for execution targets.
- Do not store business logic only inside prompt text.
- Do not treat all domain differences as runtime differences.
- Do not treat all hard tasks as domain-specific.

## When You Need More Detail

- For exact boundary rules and anti-patterns, read `references/boundary-standard.md`.
- For the reusable manifest template, read `references/vertical-kernel-canvas.md`.

## Default Recommendation

Recommend this path unless the user explicitly wants a throwaway prototype:

1. define boundary
2. define kernel
3. define capability provenance
4. define runtime matrix
5. compile prompt inputs
6. only then discuss UI and implementation
