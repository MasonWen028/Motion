# .loopx/state.md — Execution State

> Current execution position. Updated at the end of every work session. A fresh agent
> reads this first to know where the project is. **Repository is the source of truth,
> not conversational memory.**

## Current position

- **Milestone:** P0 — Continuous Motion Assessment Feasibility
- **Phase:** BOOTSTRAP COMPLETE — at the **P0 Bootstrap Gate**, awaiting human approval.
- **Active node:** none (no node entered yet; P0-B is proposed first executable node)
- **Last action:** governance structure bootstrapped, baseline commit created.

## Node status

| Node | Title | Status | Dependencies | Notes |
|------|-------|--------|--------------|-------|
| P0-B | Canonical skeleton & normalization | READY (blocked on gate) | — | proposed first node |
| P0-A | AIST++ reference ingestion | BLOCKED | P0-B; O-006 licence | licence confirm needed before real ingest |
| P0-C | User pose-sequence capture | BLOCKED | P0-B; O-005 | proxy-vs-real decision |
| P0-D | Temporal alignment | BLOCKED | P0-A, P0-C | |
| P0-E | Motion-feature extraction | BLOCKED | P0-D | |
| P0-F | Continuous quality assessment | BLOCKED | P0-D, P0-E | |
| P0-G | Anti-pose-cheat / continuity | BLOCKED | P0-E, P0-F | keystone |
| P0-H | End-to-end validation matrix | BLOCKED | P0-F, P0-G | |

Status values: `READY` · `IN_PROGRESS` · `VERIFIED` · `BLOCKED` · `FAILED`.

## Open decisions (mirrors `docs/04-DECISIONS.md`)

- O-001 canonical joint set — blocks P0-B exit
- O-002 DTW cost feature space — blocks P0-D exit
- O-003 score fusion weighting — blocks P0-F exit
- O-004 anti-cheat threshold calibration — blocks P0-G exit
- O-005 real pose estimator vs proxy — blocks P0-C exit (likely human)
- O-006 AIST++ licensing — **blocks P0-A start** (human, stop condition)

## Quota / governance

- Single-agent execution (no lease/quota enforcement; see ADR-003, R9).
- No production writes, no publishing, no external actions without explicit need.

## Next step

Await P0 Bootstrap Gate approval. On approval, begin execution loop at **P0-B**
(unless the human directs otherwise or O-006 forces a synthetic-reference pivot).

---

_Last updated: P0 bootstrap. Commit: (pending baseline)._
