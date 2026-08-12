# TCD — Silent type-coercion drift

## Accepted evidence

None. Count: **0**.

## Excluded lead

| Repository | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| trinodb/trino | [Issue #17338](https://github.com/trinodb/trino/issues/17338) | The issue reports that a long `varchar` can be coerced to `char(65536)`, silently truncate, and alter comparison results. | Direct coercion behavior, but the repository is an SQL engine and no ETL pipeline code/diff was inspected. | Description seen |

Search query: `site:github.com/airbytehq/airbyte/issues "type coercion"`; retained candidates: 0. The documented lead arose from the broader targeted search.

## Redirected search pass (2026-08-12)

Accepted evidence: **none**. No public dbt-project or DAG commit with a viewed implicit-cast regression and a real downstream silent-output report was retained.

Queries: `"implicit cast" bug fix "models" SQL -dbt-labs -trinodb -spark`; `"silently" type mismatch dbt OR airflow production`; `implicit cast bug fix commit path:models extension:sql`. Result: 0 qualifying or sufficiently complete leads.
