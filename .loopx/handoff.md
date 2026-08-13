# .loopx/handoff.md — Resumption & Handoff Notes

> Written for the next agent/turn that resumes with no conversational context. Read
> this after `state.md`. Keep it current. Raise *specific, answerable* questions here
> when blocked.

## Current situation

P0 governance bootstrap is **complete**. The repository now contains the full
governance hierarchy, the proposed P0 execution DAG, ADRs, a risk register, and the
`.loopx/` state kernel. A baseline commit has been created.

**We are stopped at the P0 Bootstrap Gate awaiting human approval.** No P0 node has
been entered. No motion-assessment code has been written (by instruction — bootstrap
only).

## What a resuming agent should do

1. Read `AGENTS.md`, then `.loopx/state.md`, then this file.
2. Check whether the **P0 Bootstrap Gate** has been approved (look for an approval
   marker in `docs/gates/P0-GATE.md` or a human instruction).
3. If approved → begin the execution loop at **P0-B** (canonical skeleton &
   normalization), unless the human directed otherwise.
4. If not approved → do not begin execution. Surface the open approval questions
   below.

## Open questions for the human (Bootstrap Gate)

These are the specific decisions blocking autonomous start. They are answerable, not
vague:

1. **Governance/DAG approval** — Is the authority order and the P0 DAG (P0-B root →
   A‖C → D → E → F‖G → H) acceptable, with P0-B as first executable node?
2. **VM expected outcomes** — Are the six expected verdicts correct, especially
   VM-2=FAIL (keystone) and VM-4=alignable/potentially-PASS?
3. **O-006 — AIST++ licensing.** Does the AIST++ licence permit this use?
   - If YES → proceed to ingest real AIST++ at P0-A.
   - If NO / UNCLEAR → pivot to a licence-clear synthetic reference motion and record
     it as a scope change. This unblocks P0-A without legal risk.
4. **O-005 — User capture realism.** Is proxy user capture (deterministic transforms
   of the reference to construct VM cases) acceptable for P0, or is a real 2D→3D pose
   estimator required? (P0 hypothesis is about *assessment*, not capture.)

## What has been tried

Nothing implementation-wise (bootstrap only). Research: inspected the empty repo,
reviewed LoopX's design (state kernel: objective/gates/todos/evidence/quota/handoff)
and adapted its *semantics* into a markdown `.loopx/` (ADR-003) rather than installing
the LoopX CLI — to keep the governance inspectable, diffable, and migration-ready for
the Fenric AI workbench.

## Known blockers

- **O-006 (licence)** is a hard stop condition before real AIST++ ingestion at P0-A.
  Until resolved, P0-A cannot ingest real data; a synthetic-reference fallback is the
  documented contingency.
- All other nodes are blocked by DAG dependencies, not by external blockers.

## Notes for the first execution node (P0-B)

- Resolve **O-001** (canonical joint set) at P0-B entry. Proposed basis: SMPL 24-joint
  skeleton (AIST++ is SMPL-based), possibly reduced. Document the choice as an ADR.
- P0-B invariance tests (scale/translation/rotation/fps) must pass before exit.
- P0-A's raw-parsing sub-step may begin in parallel with P0-B's spec, but P0-A cannot
  exit before P0-B (ADR-002).

## Commit

Baseline commit: see `git log` (created at bootstrap). Evidence directory is empty
pending execution.

---

_Last updated: P0 bootstrap. Next writer: the agent that resumes after gate approval._
