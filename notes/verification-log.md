# Verification Log

| Date | Item | Result | Evidence / limitation |
| --- | --- | --- | --- |
| 2026-08-12 | Scope check | Passed | No DataForge or researcher-authored repository was used as evidence. |
| 2026-08-12 | dagster NIW lead | Excluded | [dagster #19593](https://github.com/dagster-io/dagster/issues/19593) visibly reports repeated requests for a partition; no target-write code or diff was seen. |
| 2026-08-12 | dbt backfill lead | Excluded | [dbt-core #2881](https://github.com/dbt-labs/dbt-core/issues/2881) warns against overlapping backfills/daily runs; not a demonstrated mutable-partition predicate. |
| 2026-08-12 | Trino coercion lead | Excluded | [Trino #17338](https://github.com/trinodb/trino/issues/17338) visibly discusses coercion/truncation; engine issue, not in-scope ETL pipeline code. |
| 2026-08-12 | Delta rename lead | Excluded | [Delta #3227](https://github.com/delta-io/delta/issues/3227) reports schema-evolution rename failure, not silent downstream continuation. |
| 2026-08-12 | dbt BigQuery schema lead | Excluded | [dbt-bigquery #184](https://github.com/dbt-labs/dbt-bigquery/issues/184) reports orphan temporary tables under `on_schema_change='fail'`; not a drop/rename output defect. |
| 2026-08-12 | dbt snapshot lead | Excluded | [dbt-core discussion #7018](https://github.com/dbt-labs/dbt-core/discussions/7018) is a snapshot customization limitation, not an interval-boundary incident. |
| 2026-08-12 | cursor lead | Excluded | [SeaweedFS design](https://github.com/seaweedfs/seaweedfs/blob/master/S3_LIFECYCLE_REDESIGN.md) is design rationale, not a qualifying failure report. |
| 2026-08-12 | dbt duplicate-DML lead | Excluded | [dbt-core #10432](https://github.com/dbt-labs/dbt-core/issues/10432) visibly reports a `MERGE` duplicate-row error, but does not establish a rerun-created duplicate effect. |
| 2026-08-12 | dbt watermark lead | Excluded | [dbt-core discussion #10672](https://github.com/dbt-labs/dbt-core/discussions/10672) documents `MAX(date_day)` incremental filtering and retry reprocessing as design context, not a concrete failure report. |
| 2026-08-12 | GitHub API retrieval | Blocked by access surface | Direct `api.github.com` issue endpoints were rejected as unsafe by the browsing interface; no API-only fact was used. |
| 2026-08-12 | Pass 3 source policy | Passed | Framework/tool repositories were excluded as primary evidence; searches targeted downstream projects, DAG/model code, and incident-style artifacts. |
| 2026-08-12 | Apache Fineract BI lead | Excluded | [Apache Fineract Business Intelligence](https://github.com/apache/fineract-business-intelligence) is a real public dbt/ETL project, but its incremental duplicate condition is explicitly caught by a dbt test; no silent-bug claim is valid. |
| 2026-08-12 | Backfill partition lead | Excluded | [DataWorks guidance](https://www.alibabacloud.com/help/en/dataworks/user-guide/full-database-offline-synchronization-operations-and-tuning) warns of wrong-partition writes but gives no incident commit/diff. |
| 2026-08-12 | Schema rename lead | Excluded | [LakeOps guidance](https://lakeops.dev/blog/iceberg-schema-evolution-production) gives an additive-migration pattern but no inspectable production fix artifact. |
| 2026-08-12 | SCD lead | Excluded | [Temporal-interval walkthrough](https://salvisberg1.rssing.com/chan-35665870/all_p2.html) uses controlled teaching data, not a real incident. |
| 2026-08-12 | Watermark lead | Excluded | [Backfill/reprocessing article](https://datavidhya.com/learn/de-system-design/core-concepts/backfill-reprocessing/) is instructional rather than a real incident with an inspectable fix. |
