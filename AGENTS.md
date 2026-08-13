# AGENTS.md — Fenric Motion Agent Operating Manual

> **Read this first.** This is the entry point for any agent (including one with no
> prior conversation context) resuming work on Fenric Motion. It defines the authority
> order, the execution loop, autonomous authority, stop conditions, and evidence
> rules. Do not begin work without understanding this file.

## Project in one paragraph

Fenric Motion validates whether a reference dance motion (AIST++-derived) and a
user-captured sequence can be compared on **continuous movement quality** — and
whether the system can **reject static-pose reproduction** (hitting key poses without
performing the motion). P0 is a technical-validation milestone only. See
`docs/00-FOUNDING.md`.

## Authority order (binding)

Lower layers must **never silently override** higher layers. To change a higher
layer, file a change request and obtain human approval at a gate.

1. **Founding/Product Hypothesis** — `docs/00-FOUNDING.md`
2. **P0 Scope** — `docs/01-P0-SCOPE.md`
3. **SRS / Acceptance Criteria** — `docs/02-SRS.md`
4. **Architecture Decisions** — `docs/03-ARCHITECTURE.md`, `docs/04-DECISIONS.md`
5. **Milestone Gate / Risk** — `docs/gates/P0-GATE.md`, `docs/05-RISKS.md`
6. **Execution backlog/state** — `.loopx/backlog.md`, `.loopx/state.md`
7. **Implementation** — source code, tests, `docs/evidence/`

If implementation appears to require violating scope/architecture, **stop** and raise
a change request. Do not silently work around it.

## The execution loop

Autonomous work follows this cycle. Do not rely on conversational memory as
authoritative state — the repository is the source of truth.

```
DISCOVER → PLAN → EXECUTE → VERIFY → RECORD EVIDENCE → UPDATE STATE → SELECT NEXT NODE
```

- **DISCOVER:** read `.loopx/state.md` and `.loopx/backlog.md` to learn current
  position; read the relevant governance docs for the node.
- **PLAN:** confirm the node's objective, dependencies (are they satisfied?), and
  acceptance criteria.
- **EXECUTE:** implement/test/debug within the node's authority.
- **VERIFY:** run verification; point to concrete evidence (see Evidence Rules).
- **RECORD EVIDENCE:** write artifacts to `docs/evidence/<node>/` or
  `docs/evidence/VM-<n>/`.
- **UPDATE STATE:** update `.loopx/state.md`, `.loopx/backlog.md` (node status), and
  `.loopx/handoff.md`.
- **SELECT NEXT NODE:** pick the next node whose dependencies are satisfied and which
  is not blocked.

## Autonomous authority

Within an **approved node**, you may — without requesting human approval:

- research (read papers, docs, repos)
- implement
- test
- debug
- refactor
- rerun experiments
- update evidence
- update `.loopx/` execution state
- resolve open decisions (`O-xxx`) that do not change scope or incur high/irreversible
  cost

You are expected to diagnose, remediate, and retry autonomously. A failed
implementation or test is **not** a stop condition.

## Stop conditions — request human review ONLY when

1. **P0 scope must materially change** (adding/removing a non-goal, changing the
   validation matrix semantics).
2. **A major irreversible / high-cost architecture decision** is required (e.g.,
   adopting a large trained model, a paid dependency, a rewrite of the canonical
   representation).
3. **Licensing/provenance creates a material unresolved risk** (e.g., AIST++ licence
   unclear — open decision O-006).
4. **A blocker cannot be resolved autonomously** after genuine effort.
5. **The P0 milestone gate has been reached** (validation matrix complete).

When you stop, raise a **specific, answerable question** in `.loopx/handoff.md` and
the gate doc — not a vague "waiting for owner". State what you tried and what decision
you need.

**Do not stop merely because an attempt or test failed.** Diagnose and retry.

## Evidence rules (binding)

- **No node may be marked VERIFIED based solely on agent judgement.**
- Verification must point to concrete evidence: automated test results, experiment
  outputs, plots/metrics, input sample identifiers, generated artifacts, reproducible
  commands, commit SHA.
- Evidence lives in `docs/evidence/` (see its README for conventions).
- **Preserve failed experiments** when they materially inform later decisions
  (`docs/evidence/failed-experiments/`).
- A node's exit condition (in `03-ARCHITECTURE.md`) must be met with evidence before
  its status flips to VERIFIED.

## Keystone invariant

> **VM-2 (correct key poses with unnatural pauses) MUST be rejected.** If at any point
> the assessment passes VM-2, the hypothesis is falsified for that design — do not
> weaken the check to make it pass. Report it.

This is the single most important correctness property in the project.

## State kernel (`.loopx/`)

The repository uses a markdown adaptation of LoopX semantics (ADR-003):

| File | Purpose |
|------|---------|
| `.loopx/goal.md` | the lifetime objective (tier-1-aligned) |
| `.loopx/state.md` | current execution position + node statuses |
| `.loopx/backlog.md` | the P0 DAG as an actionable backlog |
| `.loopx/rules.md` | execution rules, authority, stop conditions (mirrors this file) |
| `.loopx/handoff.md` | resumption notes + open questions for the next agent/turn |

**Update `state.md` and `handoff.md` at the end of every work session** so a fresh
agent can resume. The repository must contain enough information to resume correctly
without conversational memory.

## Quick start for a resuming agent

1. Read this file.
2. Read `.loopx/state.md` → where are we?
3. Read `.loopx/handoff.md` → any open question or blocker?
4. Read `.loopx/backlog.md` → pick the next unblocked, non-verified node.
5. Read that node's spec in `docs/03-ARCHITECTURE.md`.
6. Run the execution loop.

---

_Created: P0 bootstrap. Status: ACTIVE._
