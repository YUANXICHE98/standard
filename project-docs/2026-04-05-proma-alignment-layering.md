# Proma Alignment Layering Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Turn the current "参考 Proma" direction into a maintainable engineering path so ScienceForge can keep reusing upstream interaction strengths without blurring its own research-specific workflow.

**Architecture:** Add an explicit alignment contract first, then route capability metadata and run-process presentation through small reusable modules instead of hard-coded strings spread across `server.js` and `src/renderer/app.js`. Close the loop with a lightweight upstream-review workflow and regression tests so Proma-inspired improvements can be absorbed deliberately rather than copied ad hoc.

**Tech Stack:** Node.js, Express, vanilla renderer JavaScript, Playwright, JSON/Markdown repo docs

---

### Task 1: Lock The Alignment Boundary

**Files:**
- Create: `docs/architecture/proma-alignment-scope.md`
- Create: `src/lib/proma-alignment.js`
- Test: `test-proma-alignment-smoke.js`

**Step 1: Write the failing test**

Create `test-proma-alignment-smoke.js` with assertions that the alignment module exports:

```js
import assert from 'assert';
import {
  PROMA_ALIGNMENT_AREAS,
  getAlignmentArea,
  listAdoptedPromaPatterns
} from './src/lib/proma-alignment.js';

assert.ok(Array.isArray(PROMA_ALIGNMENT_AREAS));
assert.ok(PROMA_ALIGNMENT_AREAS.length >= 4);
assert.equal(getAlignmentArea('process-visibility').decision, 'adopt');
assert.equal(getAlignmentArea('research-workflow-depth').decision, 'local-only');
assert.ok(listAdoptedPromaPatterns().some(item => item.id === 'capability-layering'));
console.log('PROMA_ALIGNMENT_SMOKE_OK');
```

**Step 2: Run test to verify it fails**

Run: `node test-proma-alignment-smoke.js`
Expected: FAIL with "Cannot find module './src/lib/proma-alignment.js'" or missing export errors

**Step 3: Write minimal implementation**

Create `src/lib/proma-alignment.js` exporting one repo-level source of truth:

```js
export const PROMA_ALIGNMENT_AREAS = [
  {
    id: 'process-visibility',
    decision: 'adopt',
    appliesTo: ['timeline-copy', 'run-phase-ux'],
    reason: 'Proma has a stronger visible execution narrative that ScienceForge also needs.'
  },
  {
    id: 'capability-layering',
    decision: 'adapt',
    appliesTo: ['capability-registry', 'project-capability-ui'],
    reason: 'The layering idea is reusable, but labels and grouping stay research-specific.'
  },
  {
    id: 'research-workflow-depth',
    decision: 'local-only',
    appliesTo: ['sibyl-skills', 'project-memory', 'experiment-runs'],
    reason: 'ScienceForge keeps its own research orchestration semantics.'
  },
  {
    id: 'raw-tool-debug-exposure',
    decision: 'reject',
    appliesTo: ['user-facing-timeline'],
    reason: 'Internal routing/debug summaries should not leak directly into the user timeline.'
  }
];

export function getAlignmentArea(id) {
  return PROMA_ALIGNMENT_AREAS.find(item => item.id === id) || null;
}

export function listAdoptedPromaPatterns() {
  return PROMA_ALIGNMENT_AREAS.filter(item => item.decision === 'adopt' || item.decision === 'adapt');
}
```

Create `docs/architecture/proma-alignment-scope.md` with four explicit buckets:
- `直接复用`
- `需要适配后复用`
- `明确不复用`
- `ScienceForge 本地特化`

**Step 4: Run test to verify it passes**

Run: `node test-proma-alignment-smoke.js`
Expected: PASS with `PROMA_ALIGNMENT_SMOKE_OK`

**Step 5: Commit**

```bash
git add docs/architecture/proma-alignment-scope.md src/lib/proma-alignment.js test-proma-alignment-smoke.js
git commit -m "docs: define proma alignment boundary"
```

### Task 2: Move Capability Metadata Behind The Alignment Contract

**Files:**
- Modify: `src/renderer/capability-registry.js`
- Modify: `src/renderer/app.js`
- Modify: `src/lib/proma-alignment.js`
- Test: `test-project-new-user-flow.js`

**Step 1: Write the failing test**

Extend `test-project-new-user-flow.js` so the project capability picker must show:

```js
await page.locator('[data-testid="project-capability-add-mcp-codex"]').click();
await page.locator('[data-testid="capability-picker-search"]').fill('ssh');
await page.locator('text=远程接入').waitFor({ state: 'visible' });
await page.locator('text=Proma 对齐').waitFor({ state: 'visible' });
```

Also assert the project capability area still shows `ssh-server` as a remote layer rather than mixing it into research tooling.

**Step 2: Run test to verify it fails**

Run: `npm run test:project-flow`
Expected: FAIL because the picker does not yet expose alignment/provenance copy in a stable way

**Step 3: Write minimal implementation**

Update `src/renderer/capability-registry.js` so every capability entry includes:

```js
{
  origin: 'proma-inspired' | 'scienceforge-native' | 'shared-system',
  alignmentDecision: 'adopt' | 'adapt' | 'local-only' | 'reject',
  rationale: '...'
}
```

Update `src/renderer/app.js` to render:
- a compact provenance badge such as `Proma 对齐` or `本地特化`
- a short explanation line in the capability picker
- stable `data-testid` hooks for the new badge and hint copy

Do not merge research Skills and remote-access MCPs into one flat bucket.

**Step 4: Run test to verify it passes**

Run: `npm run test:project-flow`
Expected: PASS and screenshots still land in `test-results/project-new-user-flow/`

**Step 5: Commit**

```bash
git add src/renderer/capability-registry.js src/renderer/app.js src/lib/proma-alignment.js test-project-new-user-flow.js
git commit -m "feat: expose capability alignment provenance"
```

### Task 3: Separate Canonical Run Phases From User-Facing Process Copy

**Files:**
- Create: `src/lib/project-run-phases.js`
- Modify: `server.js`
- Modify: `src/renderer/app.js`
- Test: `test-project-run-phases.js`

**Step 1: Write the failing test**

Create `test-project-run-phases.js` that asserts backend events can be normalized into stable phases:

```js
import assert from 'assert';
import { normalizeProjectRunPhase, formatUserFacingPhaseCopy } from './src/lib/project-run-phases.js';

assert.equal(normalizeProjectRunPhase({ type: 'skill_started', skill: 'sibyl-literature' }), 'skill_prepare');
assert.equal(normalizeProjectRunPhase({ type: 'mcp_started', server: 'tavily' }), 'external_lookup');
assert.equal(normalizeProjectRunPhase({ type: 'skill_failed', message: '@sibyl-literature 执行超时' }), 'fallback_finalize');
assert.match(formatUserFacingPhaseCopy('fallback_finalize'), /先基于已拿到的信息继续/);
console.log('PROJECT_RUN_PHASES_OK');
```

**Step 2: Run test to verify it fails**

Run: `node test-project-run-phases.js`
Expected: FAIL because `src/lib/project-run-phases.js` does not exist yet

**Step 3: Write minimal implementation**

Create `src/lib/project-run-phases.js` with:
- `normalizeProjectRunPhase(event)`
- `formatUserFacingPhaseCopy(phase, event)`
- a small phase map for `context_build`, `skill_prepare`, `external_lookup`, `result_merge`, `fallback_finalize`, `completed`

Update `server.js` so appended run events include `phase`.

Update `src/renderer/app.js` so the timeline displays:
- stable human-facing phase copy from `phase`
- raw debug/tool details only in secondary metadata, not as the primary sentence

**Step 4: Run test to verify it passes**

Run: `node test-project-run-phases.js`
Expected: PASS with `PROJECT_RUN_PHASES_OK`

**Step 5: Commit**

```bash
git add src/lib/project-run-phases.js server.js src/renderer/app.js test-project-run-phases.js
git commit -m "refactor: separate project run phases from display copy"
```

### Task 4: Guarantee Run Finalization After Skill Timeout Or Failure

**Files:**
- Modify: `server.js`
- Modify: `scienceforge-store.js`
- Test: `test-skill-timeout-finalization.js`

**Step 1: Write the failing test**

Create `test-skill-timeout-finalization.js` that exercises the fallback path and asserts:

```js
import assert from 'assert';
import { ScienceForgeStore } from './scienceforge-store.js';

// create a temp store, simulate a running project chat run,
// append a skill_failed event, then call the new finalization helper
// and assert the run status is no longer "running"
// and the last event type is "run_finished".
```

The assertion target is:
- final run status is `completed` or `failed`, never lingering as `running`
- `run_finished` is appended exactly once
- fallback chat artifact metadata records `usedGroundedFallback: true`

**Step 2: Run test to verify it fails**

Run: `node test-skill-timeout-finalization.js`
Expected: FAIL because the finalization helper/path does not yet exist

**Step 3: Write minimal implementation**

In `server.js`, extract the project-chat finish path into a helper such as:

```js
async function finalizeProjectChatRun({ projectId, runId, status, replyText, artifactMeta }) {
  // save artifact
  // append step_completed
  // append run_finished once
  // finish run
}
```

In `scienceforge-store.js`, add a guard so duplicate finish attempts cannot leave contradictory terminal states.

Make every timeout/failure branch call the same helper instead of open-coding success and fallback endings separately.

**Step 4: Run test to verify it passes**

Run:
- `node test-skill-timeout-finalization.js`
- `node --check server.js`
- `node --check scienceforge-store.js`

Expected:
- PASS with a success marker from the new test
- no syntax errors from either `node --check` command

**Step 5: Commit**

```bash
git add server.js scienceforge-store.js test-skill-timeout-finalization.js
git commit -m "fix: guarantee project chat run finalization"
```

### Task 5: Add An Upstream Review Workflow Instead Of Ad Hoc Comparison

**Files:**
- Create: `docs/operations/proma-upstream-review.md`
- Create: `docs/upstream/proma-watchlist.json`
- Create: `scripts/proma-upstream-report.js`
- Test: `test-proma-upstream-report.js`

**Step 1: Write the failing test**

Create `test-proma-upstream-report.js` that feeds a tiny fixture into the new script and asserts the report prints three buckets:

```js
import assert from 'assert';
import { spawnSync } from 'child_process';

const result = spawnSync('node', ['scripts/proma-upstream-report.js', '--fixture', 'docs/upstream/proma-watchlist.json'], { encoding: 'utf-8' });
assert.equal(result.status, 0);
assert.match(result.stdout, /直接复用/);
assert.match(result.stdout, /需要适配/);
assert.match(result.stdout, /明确忽略/);
console.log('PROMA_UPSTREAM_REPORT_OK');
```

**Step 2: Run test to verify it fails**

Run: `node test-proma-upstream-report.js`
Expected: FAIL because the script and watchlist file do not exist yet

**Step 3: Write minimal implementation**

Create `docs/upstream/proma-watchlist.json` with watched areas such as:

```json
[
  {
    "area": "process-visibility",
    "source": "Proma timeline / chat orchestration",
    "decision": "direct-reuse",
    "owner": "scienceforge-shell"
  },
  {
    "area": "research-workflow-depth",
    "source": "ScienceForge local",
    "decision": "ignore-upstream",
    "owner": "scienceforge-research-core"
  }
]
```

Create `scripts/proma-upstream-report.js` that:
- reads the watchlist
- groups items into `直接复用 / 需要适配 / 明确忽略`
- prints a short text report for review meetings

Create `docs/operations/proma-upstream-review.md` describing the cadence:
1. inspect recent Proma changes
2. classify each change against the watchlist
3. open one bounded ScienceForge task only for the accepted areas
4. run regression tests before merging

**Step 4: Run test to verify it passes**

Run: `node test-proma-upstream-report.js`
Expected: PASS with `PROMA_UPSTREAM_REPORT_OK`

**Step 5: Commit**

```bash
git add docs/operations/proma-upstream-review.md docs/upstream/proma-watchlist.json scripts/proma-upstream-report.js test-proma-upstream-report.js
git commit -m "chore: add proma upstream review workflow"
```

### Task 6: Make The Regression Pack Reflect The Real Product Goal

**Files:**
- Modify: `test-project-new-user-flow.js`
- Create: `test-project-skill-fallback-flow.js`
- Modify: `package.json`

**Step 1: Write the failing test**

Create `test-project-skill-fallback-flow.js` covering one realistic degraded path:
- open a project
- submit a `@sibyl-literature /tavily` task
- wait for either a timeout/fallback phrase or a completed run marker
- assert the UI never stays in a contradictory `running` state after fallback copy appears

Also extend `package.json` with a dedicated script target:

```json
{
  "scripts": {
    "test:project-flow": "node test-project-new-user-flow.js",
    "test:project-fallback": "node test-project-skill-fallback-flow.js"
  }
}
```

**Step 2: Run test to verify it fails**

Run: `npm run test:project-fallback`
Expected: FAIL because the new test does not exist yet and the product does not yet guarantee the fallback invariant

**Step 3: Write minimal implementation**

Update `test-project-new-user-flow.js` so it asserts the intended product shape, not just basic click-through:
- visible capability grouping
- visible alignment/provenance hint
- visible human-facing phase copy

Implement `test-project-skill-fallback-flow.js` with screenshots and a final assertion that the last turn reaches a terminal state after timeout/fallback.

Update `package.json` to expose both scripts.

**Step 4: Run test to verify it passes**

Run:
- `npm run test:project-flow`
- `npm run test:project-fallback`

Expected:
- both commands exit `0`
- screenshots and logs appear in `test-results/`

**Step 5: Commit**

```bash
git add test-project-new-user-flow.js test-project-skill-fallback-flow.js package.json
git commit -m "test: cover aligned project chat flows"
```
