# 04 — Architecture Decision Records & Open Decisions

> **Authority tier: 4 (Architecture Decisions).** Records resolved and unresolved
> decisions. Resolved decisions are binding until superseded by a new ADR. Open
> decisions (`O-xxx`) are research/architecture questions that must be answered during
> execution; some may require human review (see `AGENTS.md` stop conditions).

## Format

Each ADR: **Context · Decision · Rationale · Consequences · Status**.
Open decisions: **Question · Why it matters · Owner · Blocks**.

---

## Resolved decisions

### ADR-001 — P0 uses classical, training-free, inspectable methods
- **Context:** P0 must validate a hypothesis about continuous-motion assessment. A
  trained black-box model would obscure whether the approach works and complicate
  falsification.
- **Decision:** Use classical methods (DTW, finite-difference features, weighted
  distance scoring, energy-based continuity). No large-scale training in P0.
- **Rationale:** Inspectability and falsifiability. Every score must be traceable to
  computable features. Fits P0 scope (no large-scale training).
- **Consequences:** Less "smart" than a learned model, but that is the point for P0.
  Learned components are explicitly deferred past the milestone gate.
- **Status:** RESOLVED (bootstrap). Supersedes none.

### ADR-002 — P0-B is the DAG root and first executable node
- **Context:** The DAG has 8 fixed nodes (P0-A..P0-H). Normalization (P0-B) defines
  the representational contract every other node consumes.
- **Decision:** P0-B is the sole root. P0-A (reference ingestion) depends on P0-B
  because A's exit condition is a *normalized* reference. P0-A's raw-parsing sub-step
  may begin in parallel with P0-B's spec sub-step, but A cannot exit before B.
- **Rationale:** "Define the coordinate system before placing points in it." Making B
  first prevents A/C from producing non-canonical artifacts that must be reworked.
- **Consequences:** Slight serialization; acceptable for an 8-node P0. Max parallelism
  remains available downstream (A‖C after B; F‖G after E).
- **Status:** RESOLVED (bootstrap).

### ADR-003 — Adapt LoopX semantics into a markdown state kernel
- **Context:** LoopX is a Python CLI state kernel storing objective/gates/todos/
  evidence/quota in `.loopx/` (JSON registry internally). The project requires a
  repository-local governance system migratable to the Fenric AI workbench later.
- **Decision:** Adopt LoopX *semantics* (objective, state, backlog/todos, rules,
  handoff, gates, evidence) but persist them as **human-readable, git-tracked
  markdown** under `.loopx/` (goal.md, state.md, backlog.md, rules.md, handoff.md)
  rather than installing the LoopX CLI/JSON registry now.
- **Rationale:** Markdown is inspectable, diffable, and agent-friendly without a
  runtime dependency. The semantics — not the storage format — are what make LoopX
  work. Migration to a real LoopX kernel later is a storage swap, not a redesign.
- **Consequences:** No quota/lease enforcement yet (handled by `rules.md` discipline).
  Acceptable for a single-agent P0. If multi-agent execution arrives, revisit.
- **Status:** RESOLVED (bootstrap).

### ADR-004 — DTW for temporal alignment (proposed)
- **Context:** R4 requires alignment robust to reasonable speed differences (VM-4).
- **Decision:** Use DTW (dynamic time warping) for P0-D.
- **Rationale:** Handles speed variation by construction; no training; well-understood.
- **Consequences:** O(T·U) cost — fine for P0 sequence lengths. Cost-function design
  is an open decision (O-002).
- **Status:** PROPOSED (confirm at P0-D entry).

### ADR-005 — VM cases constructed as deterministic transforms of the reference (proposed)
- **Context:** The validation matrix needs controlled, reproducible cases (VM-2 pauses,
  VM-3 reduced amplitude, VM-5 reordered, VM-6 jerk). Real captures of these exact
  conditions are hard to obtain reproducibly for P0.
- **Decision:** Construct VM-1..VM-6 as **deterministic programmatic transforms** of a
  pinned reference (e.g., insert zero-velocity gaps for VM-2; scale joint excursion
  for VM-3; permute segments for VM-5; add jitter for VM-6). VM-1 is the untransformed
  reference; VM-4 is a time-stretched reference.
- **Rationale:** Reproducibility and falsifiability. Each case is exactly specified and
  re-runnable. Avoids capture-noise confounds for the *validation* question.
- **Consequences:** Does not test real-capture robustness — that is deliberately P0's
  out-of-scope proxy assumption (R3). Capture realism is risk R5.
- **Status:** PROPOSED (confirm at P0-H entry).

---

## Open decisions (unresolved — research/architecture)

| ID | Question | Why it matters | Owner | Blocks |
|----|----------|----------------|-------|--------|
| O-001 | Exact canonical joint set — SMPL 24-joint skeleton or a reduced subset? | Defines the representation everything targets; affects comparability. | P0-B | P0-B exit |
| O-002 | DTW cost feature space — raw joint positions, velocities, or a combined cost? | Determines alignment quality and VM-4 behaviour. | P0-D | P0-D exit |
| O-003 | Score fusion — how are per-dimension distances combined into one score + continuity penalty? | Core of R6; weighting decides whether VM-1 vs VM-3/VM-6 discriminate. | P0-F | P0-F exit |
| O-004 | Anti-cheat pause-detection threshold — how is the freeze/move boundary calibrated? | Decides VM-2 rejection; over-sensitive rejects VM-1, under-sensitive passes VM-2. | P0-G | P0-G exit |
| O-005 | Does P0 user capture need a real 2D→3D pose estimator, or do proxy transforms suffice? | Scope boundary; a real estimator adds dependency + noise. P0 hypothesis is about *assessment*, not capture. | P0-C / human | P0-C exit |
| O-006 | AIST++ licence confirmation — does it permit this use? | **Provenance/legal.** Unresolved licensing is a stop condition. | human | P0-A start |

### Open decisions likely requiring human review
- **O-006** (licensing/provenance) — a material unresolved risk; must be confirmed
  before P0-A ingests real AIST++ data. This is a documented stop condition.
- **O-005** (capture realism boundary) — touches the scope of "user capture"; if a
  real estimator is judged necessary, that may be a scope change requiring approval.

---

_Created: P0 bootstrap. Status: ACTIVE._
