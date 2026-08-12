# JTM — Schema-evolution join/type mismatch

## Accepted evidence

None. Count: **0**.

## Excluded lead

| Repository | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| trinodb/trino | [Issue #17338](https://github.com/trinodb/trino/issues/17338) | The issue describes coercion/truncation that changes comparison results. | No join or ETL transformation was shown; it supports only a search hypothesis. | Description seen |

## Redirected search pass (2026-08-12)

Accepted evidence: **none**. No public downstream dbt/DAG repository yielded a viewed join-key schema/type evolution diff with a real silent-result report.

Queries: `"join type mismatch" "incorrect results" "GitHub" SQL`; `join type mismatch incorrect results production fix commit`; `schema evolution join broke fix path:models`. Result: 0 qualifying leads; engine/framework results were discarded.
