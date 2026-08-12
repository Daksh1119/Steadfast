# Idempotency and Schema-Drift Research

This repository supports a proposed DEEM 2027 / DBTest short paper on pre-execution detection of idempotency violations and silent schema-drift bugs in SQL/dbt ETL code.

## Status

Phase 1 is retained in `Literature Surveys/` (the original workspace did not contain the filenames shown in the requested target layout). Phase 2 is initialized with a deliberately conservative, evidence-gated taxonomy. The first search pass found several real GitHub reports, but **no draft category yet has two independently verified, in-scope code/diff instances**. Consequently, `taxonomy.yaml` marks every candidate `WEAK` and the human-readable report distinguishes excluded leads from accepted evidence. No self-authored DataForge code was used.

## Layout

- `docs/failure-taxonomy.md` — Phase 2 write-up and search coverage.
- `taxonomy/taxonomy.yaml` — machine-readable candidate categories and rule signatures.
- `taxonomy/evidence/` — one audit file per draft category.
- `notes/verification-log.md` — append-only record of fact checks and exclusions.

Later-phase directories are present as empty scaffolding only.
