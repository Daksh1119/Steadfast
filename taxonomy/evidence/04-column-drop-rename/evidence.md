# CDR — Downstream column drop or rename drift

## Accepted evidence

None. Count: **0**.

## Excluded leads

| Repository | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| delta-io/delta | [Issue #3227](https://github.com/delta-io/delta/issues/3227) | Schema-evolution `INSERT` involving a renamed nested field fails when it was expected to succeed. | This is a visible rename/evolution report, but failure is not silent downstream continuation. | Description seen |
| dbt-labs/dbt-bigquery | [Issue #184](https://github.com/dbt-labs/dbt-bigquery/issues/184) | Incremental `MERGE` with `on_schema_change='fail'` leaves `__dbt_tmp` tables. | Schema-change handling defect, but not an absent/renamed field yielding silently incorrect output. | Description seen |

Search query: `site:github.com/dbt-labs "column" "renamed" issue "schema"`; retained candidates: 0.
