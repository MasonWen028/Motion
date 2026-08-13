# Evidence Directory

> Repository for P0 verification evidence. Per `AGENTS.md`, **no node may be marked
> VERIFIED based solely on agent judgement.** Verification must point to concrete,
> reproducible evidence stored here.

## Naming convention

Evidence artifacts are grouped by node and case:

```
docs/evidence/
  P0-B/                       # node-level evidence
    invariance-tests/         # test outputs, plots
  P0-A/
    ingest-sample-<id>/
  ...
  VM-1/                       # validation-matrix case evidence
    input-ids.md
    transform.md              # "none" for VM-1
    command.sh
    output.txt
    verdict.md
  VM-2/
    ...
  matrix-summary.md           # case -> expected -> actual -> PASS/FAIL
  failed-experiments/         # preserved failed runs that informed decisions
```

## Required fields per evidence artifact

Each verification claim must reference:
- **input sample identifiers** — which data went in (pinned file/motion ID).
- **reproducible command** — the exact command to regenerate the result.
- **raw output** — the actual output (log, metric, plot).
- **verdict** — PASS/FAIL/DEGRADED with the threshold applied.
- **commit SHA** — the repository state the evidence was produced against.

## Small-artifact policy

- Keep evidence small and text-based where possible (logs, JSON, CSV, SVG plots).
- Large arrays (`.npz`, `.npy`) are git-ignored at repo root; if a small array is
  needed as evidence, store it here with a documented shape and a script to
  regenerate it rather than committing bulk data.
- Plots preferred as SVG/PNG (committed) over raw interactive notebooks.

## Failed experiments

Preserve failed experiments under `failed-experiments/` **only when they materially
inform a later decision** (e.g., an alignment approach that failed and why). Do not
archive routine test failures.

---

_Created: P0 bootstrap._
