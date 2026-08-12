# NIW — Non-idempotent write or re-execution

## Accepted evidence

None. Count: **0**.

## Excluded lead

| Repository | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| dagster-io/dagster | [Issue #19593](https://github.com/dagster-io/dagster/issues/19593) | The reporter describes multiple requested materializations for the same partition while a prior run is still pending/running. | The issue establishes duplicate scheduling risk, but this pass did not view a target write, before/after diff, or duplicate-row outcome. | Description seen |
| dbt-labs/dbt-core | [Issue #10432](https://github.com/dbt-labs/dbt-core/issues/10432) | An incremental model using `MERGE` emitted “Duplicate row detected during DML action.” | The shown `MERGE` is a guard and the report does not demonstrate duplicate effects on rerun. | Description seen |

Search query: `site:github.com/dagster-io/dagster/issues "watermark" OR "cursor"`; retained candidates: 1.
