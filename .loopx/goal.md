# .loopx/goal.md — Lifetime Objective

> The durable project intention. Outlives any single chat session. Aligned to
> `docs/00-FOUNDING.md` (tier 1). Only the next bounded transition is executable.

## Objective

Validate the Fenric Motion founding hypothesis:

> Given a reference dance motion derived from AIST++ and a user's captured motion
> sequence, the system can evaluate **continuous movement quality** rather than
> isolated pose similarity, and can reliably **reject attempts that merely reproduce
> key poses without performing the motion continuously**.

## Current milestone

**P0 — Continuous Motion Assessment Feasibility** (technical validation only).

## Keystone invariant

VM-2 (correct key poses separated by unnatural pauses) MUST be rejected. If the
system passes VM-2, the hypothesis is falsified for that design — report, do not
weaken the check.

## Success definition (P0)

The validation matrix (`docs/02-SRS.md`) is executed with reproducible evidence, all
verdicts match expected, and the hypothesis is explicitly **supported or falsified**.
See `docs/gates/P0-GATE.md`.

## What this goal does NOT authorize

Open-ended autonomy. Only the next bounded node (per `.loopx/backlog.md`) is
executable. Non-goals in `docs/00-FOUNDING.md` are binding. Production, UI, auth,
social, subscriptions, skill trees, avatars, multiple genres, LLM coaching, and
large-scale training are out of scope unless a change request is approved.

## Authority

This goal is subordinate to `docs/00-FOUNDING.md`. It does not override scope,
SRS, or architecture.

---

_Created: P0 bootstrap. Status: ACTIVE._
