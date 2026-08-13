# .loopx/rules.md — Execution Rules

> Mirrors `AGENTS.md` in condensed form. The rules an agent must obey each turn.
> Authoritative source is `AGENTS.md`; this is the quick-reference.

## Authority order (never override upward)

Founding (00) > P0 Scope (01) > SRS (02) > Architecture (03/04) > Gate/Risk (gate/05)
> Backlog/State (.loopx) > Implementation (code/evidence).

## Execution loop

DISCOVER → PLAN → EXECUTE → VERIFY → RECORD EVIDENCE → UPDATE STATE → SELECT NEXT NODE.

Repository is the source of truth. Update `state.md` + `handoff.md` every session.

## Autonomous authority (within an approved node, no approval needed)

research · implement · test · debug · refactor · rerun experiments · update evidence ·
update `.loopx/` state · resolve open decisions that don't change scope or incur
high/irreversible cost.

## Stop conditions (request human review ONLY when)

1. P0 scope must materially change.
2. A major irreversible / high-cost architecture decision is required.
3. Licensing/provenance creates a material unresolved risk (O-006).
4. A blocker cannot be resolved autonomously after genuine effort.
5. The P0 milestone gate is reached.

**A failed attempt or test is NOT a stop condition.** Diagnose, remediate, retry.

When stopping: raise a *specific, answerable* question in `handoff.md` + the gate doc.
State what was tried and what decision is needed. No vague "waiting for owner".

## Evidence rules

- No node VERIFIED on agent judgement alone.
- Evidence = tests / experiment outputs / plots / metrics / input IDs / artifacts /
  reproducible commands / commit SHA. Stored in `docs/evidence/`.
- Preserve failed experiments that materially inform later decisions.
- Node exit condition (`03-ARCHITECTURE.md`) must be met with evidence before VERIFIED.

## Keystone invariant

**VM-2 (key poses + unnatural pauses) MUST be rejected.** If the system passes VM-2,
the hypothesis is falsified for that design — report it; do not weaken the check.

## Non-goals (binding, from `00-FOUNDING.md`)

production UI · authentication · social features · subscriptions · skill trees ·
digital-avatar experiences · multiple dance genres · LLM coaching · large-scale
training. Implementing any without an approved change request is a violation.

## External-action caution

No production writes, publishing, or public actions without explicit need and
review. Read/organize/learn freely; act externally with care.

---

_Created: P0 bootstrap. Status: ACTIVE._
