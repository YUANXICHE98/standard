# Boundary Standard

Use this reference to decide what belongs to the reusable Proma shell and what belongs to the vertical business kernel.

## The Split

Ask two questions for every requirement:

1. Is this defining how the system runs, or how the business defines correctness?
2. If we changed industries, should this still exist?

If the answer is about runtime mechanics and cross-domain stability, it belongs to `shared shell`.

If the answer is about domain semantics and business correctness, it belongs to `vertical kernel`.

## Shared Shell

Usually includes:

- provider/channel contract
- chat runtime
- agent runtime
- shared event schema
- session/workspace lifecycle
- permission / retry / stop / queue
- tool loop mechanics
- capability provenance contract

These should be stable across vertical domains.

## Vertical Kernel

Usually includes:

- domain entities
- task families
- artifact schemas
- workflow graph
- memory structure
- risk policy
- evaluation rubric
- default capability mix

These should change with the business.

## Prompt Rule

Prompt is derived, not primary.

The source of truth should be a structured kernel manifest. From that manifest, compile:

- shell prompt additions
- domain appendix
- task-specific prompt

If the domain logic only exists inside a giant prompt, the design is wrong.

## Hardness Rule

Do not treat domain as hardness.

Measure task hardness separately on:

- epistemic openness
- execution depth
- side-effect risk
- artifact specificity
- coordination complexity
- recovery cost

Runtime upgrades are driven by hardness, not just by business name.

## Capability Rule

Every capability should carry:

- `origin`
- `alignmentDecision`
- `runtimeKinds`
- `supportedEngines`
- `supportStatus`

If a capability does not declare these, it is not ready for reusable verticalization.

## Anti-Patterns

- giant prompt as business architecture
- fake engine parity in UI
- provider label used as runtime definition
- task hardness hidden inside business wording
- vertical semantics spread across random UI copy
- artifact rules not represented structurally

## Acceptance

A vertical design is acceptable only when it can produce:

1. boundary map
2. hardness profile
3. kernel manifest
4. capability provenance map
5. runtime support matrix
6. compiled prompt inputs
