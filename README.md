# Idempotency and Schema-Drift Research

This repository supports a proposed DEEM 2027 / DBTest short paper on pre-execution detection of idempotency violations and silent schema-drift bugs in SQL/dbt ETL code.

## Status

Phase 1 is retained in `Literature Surveys/` (the original workspace did not contain the filenames shown in the requested target layout). Phase 2 has a deliberately conservative, evidence-gated **seven-category consolidated taxonomy**. Three public-evidence passes found no qualifying silent-bug instances, so every category remains `WEAK`; excluded leads are separate from accepted evidence. The taxonomy also contains clearly labeled, non-evidentiary synthetic illustrations based on a pinned commit of an independent public pipeline. No self-authored DataForge code was used.

## Layout

- `docs/failure-taxonomy.md` — Phase 2 write-up and search coverage.
- `taxonomy/taxonomy.yaml` — machine-readable candidate categories and rule signatures.
- `taxonomy/evidence/` — one audit file per draft category.
- `notes/verification-log.md` — append-only record of fact checks and exclusions.

Later-phase directories are present as empty scaffolding only.
