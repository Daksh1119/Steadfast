# NIW — Non-idempotent write or re-execution

## Accepted evidence

None. Count: **0**.

## Excluded lead

| Repository | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| dagster-io/dagster | [Issue #19593](https://github.com/dagster-io/dagster/issues/19593) | The reporter describes multiple requested materializations for the same partition while a prior run is still pending/running. | The issue establishes duplicate scheduling risk, but this pass did not view a target write, before/after diff, or duplicate-row outcome. | Description seen |
| dbt-labs/dbt-core | [Issue #10432](https://github.com/dbt-labs/dbt-core/issues/10432) | An incremental model using `MERGE` emitted “Duplicate row detected during DML action.” | The shown `MERGE` is a guard and the report does not demonstrate duplicate effects on rerun. | Description seen |

Search query: `site:github.com/dagster-io/dagster/issues "watermark" OR "cursor"`; retained candidates: 1.

## Redirected search pass (2026-08-12)

Accepted evidence: **none**. The pass excluded framework repositories and searched for downstream project artifacts.

| Repository | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| apache/fineract-business-intelligence | [README troubleshooting](https://github.com/apache/fineract-business-intelligence#troubleshooting) | This public dbt/ETL project says its `unique_fact_delinquency_event_delinquency_event_key` test can fail because of duplicate rows from a previous incremental run, and prescribes a full refresh. | It is a real downstream project, but the duplicate condition is a **visible, controlled dbt test failure**, not a silent incorrect result; no before/after fix diff was viewed. | Description seen |

Queries: `"duplicate rows" "dbt incremental" fix -dbt-labs -apache -dagster`; `"ran twice" "duplicate rows" "SQL" "GitHub"`. Result: 1 relevant public-project lead, excluded; 0 accepted.
