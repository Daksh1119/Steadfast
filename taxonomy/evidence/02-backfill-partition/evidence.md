# BPT — Ambiguous backfill partition targeting

## Accepted evidence

None. Count: **0**.

## Excluded lead

| Repository | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| dbt-labs/dbt-core | [Issue #2881](https://github.com/dbt-labs/dbt-core/issues/2881) | The discussion recommends preventing overlapping backfills and daily runs that mutate the same production objects. | It is a run-concurrency warning, not a verified `MAX(date)`/mutable-boundary wrong-partition write. | Description seen |

Search query: `site:github.com "backfill" "partition" "fix" dbt`; retained candidates: 1.

## Redirected search pass (2026-08-12)

Accepted evidence: **none**.

| Source | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| Alibaba Cloud DataWorks documentation | [Offline synchronization operations and tuning](https://www.alibabacloud.com/help/en/dataworks/user-guide/full-database-offline-synchronization-operations-and-tuning) | Documentation warns that changing partition rules may overwrite the wrong partition and advises checking business-date parameters during backfills. | General operational guidance, not a concrete production incident or inspectable fix commit/diff. | Description seen |

Queries: `"backfill" "wrong partition" fix -dbt-labs -apache -dagster`; `"backfill" "wrong partition" fix commit`; `MAX(date) backfill overwrite issue -tool-repos`. Result: 1 guidance lead, excluded; 0 accepted.
