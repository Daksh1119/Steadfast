# CDR — Downstream column drop or rename drift

## Accepted evidence

None. Count: **0**.

## Excluded leads

| Repository | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| delta-io/delta | [Issue #3227](https://github.com/delta-io/delta/issues/3227) | Schema-evolution `INSERT` involving a renamed nested field fails when it was expected to succeed. | This is a visible rename/evolution report, but failure is not silent downstream continuation. | Description seen |
| dbt-labs/dbt-bigquery | [Issue #184](https://github.com/dbt-labs/dbt-bigquery/issues/184) | Incremental `MERGE` with `on_schema_change='fail'` leaves `__dbt_tmp` tables. | Schema-change handling defect, but not an absent/renamed field yielding silently incorrect output. | Description seen |

Search query: `site:github.com/dbt-labs "column" "renamed" issue "schema"`; retained candidates: 0.

## Redirected search pass (2026-08-12)

Accepted evidence: **none**.

| Source | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| LakeOps Blog | [Iceberg schema-evolution pitfalls](https://lakeops.dev/blog/iceberg-schema-evolution-production) | The article describes renamed columns breaking dbt models and recommends an additive migration plus backfill before dropping the old field. | Generic best-practice article; it identifies no inspectable production incident commit/PR. | Description seen |

Queries: `"renamed column" "models" SQL "fix" -dbt-labs -delta`; `"column renamed" broke pipeline production postmortem`; `SELECT * schema change silent commit fix`. Result: 1 generic guidance lead, excluded; 0 accepted.
