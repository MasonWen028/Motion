# P0 Gate — Milestone & Bootstrap Gates

> **Authority tier: 5 (Milestone Gate).** Defines the gates that control progression.
> A gate is a human-review checkpoint. The agent does not proceed past a gate without
> explicit approval.

## Gate model

Two gates govern P0:

1. **P0 Bootstrap Gate** — controls entry into autonomous execution. Reached after the
   governance structure is bootstrapped and the DAG is proposed. **Current gate.**
2. **P0 Milestone Gate** — controls exit from P0. Reached when the validation matrix
   is complete and the hypothesis is supported or falsified with evidence.

Between gates, the agent operates autonomously within approved nodes (see
`AGENTS.md`).

---

## P0 Bootstrap Gate (CURRENT)

**Reached:** P0 bootstrap complete.
**Status:** AWAITING HUMAN APPROVAL.

### Bootstrap deliverables (must all be present)
- [x] `AGENTS.md` — agent operating manual, authority order, stop conditions.
- [x] `docs/00-FOUNDING.md` — product hypothesis, non-goals.
- [x] `docs/01-P0-SCOPE.md` — P0 scope, critical assessment requirement.
- [x] `docs/02-SRS.md` — requirements + 6-case validation matrix.
- [x] `docs/03-ARCHITECTURE.md` — architecture + P0 execution DAG (8 nodes).
- [x] `docs/04-DECISIONS.md` — ADRs + open decisions.
- [x] `docs/05-RISKS.md` — risk register.
- [x] `docs/gates/P0-GATE.md` — this file.
- [x] `docs/evidence/` — evidence directory + conventions.
- [x] `.loopx/` — goal, state, backlog, rules, handoff.
- [x] Baseline commit created.

### Approval questions for the human
1. Does the governance hierarchy + authority order match your intent?
2. Is the P0 DAG (P0-B root → A/C → D → E → F/G → H) acceptable, including P0-B as
   first executable node?
3. Are the VM expected outcomes (esp. VM-2 FAIL as keystone, VM-4 alignable) correct?
4. Open decision O-006 (AIST++ licensing) — can you confirm the licence permits this
   use, or should we proceed with a licence-clear synthetic reference?
5. Open decision O-005 — is proxy user capture (deterministic transforms) acceptable
   for P0, or is a real 2D→3D estimator required?

### Exit condition
Human approves the bootstrap. On approval, the agent begins the execution loop at
node **P0-B** (or the human-directed alternative).

---

## P0 Milestone Gate (FUTURE)

**Reached when:** validation matrix (VM-1..VM-6) executed with recorded evidence.

### Acceptance criteria (binding — from `02-SRS.md`)
1. R1–R8 implemented with recorded evidence.
2. All six VM cases have reproducible evidence; actual outcome == expected.
3. **VM-2 is demonstrably FAILED** (anti-cheat rejects static-pose reproduction).
4. **VM-5 is demonstrably FAILED/discriminated** (movement-order sensitivity).
5. **VM-4 is alignable** (speed-robustness).
6. Evidence includes reproducible commands, input sample IDs, commit SHA.
7. No unresolved P0/P1 risk blocks the claim.
8. Hypothesis explicitly **supported or falsified** with evidence — not ambiguous.

### Outcomes at the milestone gate
- **Supported** → P0 accepted; proceed to next milestone (post-P0 scope, separate
  gate).
- **Falsified** (e.g., VM-2 cannot be rejected) → P0 reports falsification with
  evidence. This is a valid P0 outcome; it is not a failure of process.
- **Inconclusive** → not acceptable; return to execution until conclusive.

### Stop conditions that force a gate before the milestone
Per `AGENTS.md`, the agent stops and requests review if:
- P0 scope must materially change;
- a major irreversible/high-cost architecture decision is required;
- licensing/provenance creates a material unresolved risk (O-006);
- a blocker cannot be resolved autonomously;
- the milestone gate is reached.

---

_Created: P0 bootstrap. Status: BOOTSTRAP GATE — AWAITING APPROVAL._
