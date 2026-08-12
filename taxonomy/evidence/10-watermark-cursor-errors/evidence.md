# WCE — Incremental watermark or cursor window error

## Accepted evidence

None. Count: **0**.

## Excluded lead

| Repository | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| seaweedfs/seaweedfs | [S3 lifecycle redesign](https://github.com/seaweedfs/seaweedfs/blob/master/S3_LIFECYCLE_REDESIGN.md) | The design explains why a single cursor across per-filer streams conflates positions and how pruned logs can silently drop events. | Design document, not a real ETL failure report, PR, or commit diff. | Description seen |
| dbt-labs/dbt-core | [Discussion #10672](https://github.com/dbt-labs/dbt-core/discussions/10672) | The discussion describes a classic incremental `MAX(date_day)` bookmark and says a retry after a timeout reprocesses the same batches. | It is maintainer design documentation, not a report of a concrete data gap/duplicate incident. | Description seen |

Search queries: `site:github.com "watermark" "duplicate" incremental load issue`; `site:github.com/airbytehq/airbyte/issues "cursor" "duplicate records"`; retained candidates: 0.
