# Failure Taxonomy: Evidence-Gated Phase 2 Draft

## Method and evidence gate

This is a **provisional taxonomy, not a validated bug corpus**. A category receives STRONG at three qualifying independent instances, MODERATE at two, and WEAK at zero or one. A qualifying instance must come from a public independent dbt, Airflow, Dagster, or plain-SQL ETL repository and have a resolvable GitHub issue, pull request, or commit URL. “Full diff seen” is reserved for a diff actually inspected; this pass saw descriptions only. Reports from database engines and operational systems are retained only as excluded leads, never counted as validating ETL evidence. No DataForge material was searched or cited.

## Candidate categories

### NIW — Non-idempotent write or re-execution

A write is non-idempotent when a retry or repeated logical batch can add an additional effect rather than converge to the prior state. A rule should identify append/`INSERT`-style writes lacking a key-aware `MERGE`, `ON CONFLICT`, replacement, deduplication, or a run-level mutual-exclusion guarantee. It differs from TGR because NIW covers retry and overlap even when the job is incremental; TGR is the full-reload state-reset subcase.

| Repository | Commit/PR/issue | What happened | Why it matches | Access |
| --- | --- | --- | --- | --- |
| dagster-io/dagster | [Issue #19593](https://github.com/dagster-io/dagster/issues/19593) | Reporter says eager auto-materialization requested the same partition repeatedly while a run was still pending/running. | Operationally related to duplicate work, but no target-write code/diff was inspected. **Excluded from count.** | Description seen |
| dbt-labs/dbt-core | [Issue #10432](https://github.com/dbt-labs/dbt-core/issues/10432) | An incremental Snowflake `MERGE` failed with “Duplicate row detected during DML action” despite the reporter’s asserted unique key. | It is a real duplicate-key diagnostic, but the report does not establish a rerun-created duplicate effect and the shown `MERGE` is a guard. **Excluded from count.** | Description seen |

Evidence strength: **WEAK (0 qualifying)**. The report is a promising search pivot, not a mined SQL instance.

### BPT — Ambiguous backfill partition targeting

This category covers a backfill that derives its target from mutable current state (for example, an unbounded `MAX(date)`) instead of an explicit historic partition. Detect a state-derived boundary in a backfill path and require a run parameter or bounded predicate. It differs from WCE because BPT selects the wrong partition for a historical job; WCE advances incremental progress.

| Repository | Commit/PR/issue | What happened | Why it matches | Access |
| --- | --- | --- | --- | --- |
| dbt-labs/dbt-core | [Issue #2881](https://github.com/dbt-labs/dbt-core/issues/2881) | The discussion warns against overlapping production backfills and daily runs that mutate the same objects. | Concurrency/backfill conflict, but not a demonstrated mutable-`MAX` target-selection bug. **Excluded from count.** | Description seen |

Evidence strength: **WEAK (0 qualifying)**.

### TCD — Silent type-coercion drift

Type-coercion drift occurs when implicit conversion changes the result of a persisted transformation, comparison, or load across versions without an explicit cast and assertion. The static signature is mixed-type comparisons, joins, unions, or inserts with no explicit `CAST` and no test of the converted semantics. It differs from JTM because TCD includes non-join expressions; JTM is specifically a key relationship error.

| Repository | Commit/PR/issue | What happened | Why it matches | Access |
| --- | --- | --- | --- | --- |
| trinodb/trino | [Issue #17338](https://github.com/trinodb/trino/issues/17338) | The report describes cross-version type behavior and notes that a long `varchar` coerced to `char(65536)` can be silently truncated and change comparison results. | Direct coercion symptom, but it is an engine issue rather than pipeline-repository ETL code. **Excluded from count.** | Description seen |

Evidence strength: **WEAK (0 qualifying)**.

### CDR — Downstream column drop or rename drift

This category concerns loss of a column’s semantic identity after an upstream rename/drop, particularly where permissive schema evolution, positional mapping, or `SELECT *` prevents a clear contract failure. The signature is an evolving source plus star/positional projection without declared-column or schema-contract checks. It differs from TCD/JTM because its primary change is field identity or presence, not representation of a join key.

| Repository | Commit/PR/issue | What happened | Why it matches | Access |
| --- | --- | --- | --- | --- |
| delta-io/delta | [Issue #3227](https://github.com/delta-io/delta/issues/3227) | A schema-evolution `INSERT` with a renamed nested field was reported to fail when it was expected to evolve. | Rename/evolution evidence, but the observed behavior was a failure, not a silently continuing downstream pipeline. **Excluded from count.** | Description seen |
| dbt-labs/dbt-bigquery | [Issue #184](https://github.com/dbt-labs/dbt-bigquery/issues/184) | Incremental `MERGE` with `on_schema_change='fail'` left temporary tables behind. | Schema-change handling defect but not a drop/rename silent-output defect. **Excluded from count.** | Description seen |

Evidence strength: **WEAK (0 qualifying)**.

### SCD — SCD boundary or versioning error

An SCD implementation is faulty when a business key has overlapping, gapped, non-monotonic, or multiply-current validity intervals. Candidate rules inspect `LEAD`, `LAG`, self-joins, and close/open updates for deterministic business-key/time ordering, one captured load timestamp, and interval invariants. It differs from WCE because SCD manages dimensional validity intervals rather than extraction progress.

| Repository | Commit/PR/issue | What happened | Why it matches | Access |
| --- | --- | --- | --- | --- |
| dbt-labs/dbt-core | [Discussion #7018](https://github.com/dbt-labs/dbt-core/discussions/7018) | Discussion says overriding built-in snapshot behavior does not work when required SCD columns are renamed. | Snapshot/SCD design limitation, not an observed interval-boundary bug. **Excluded from count.** | Description seen |

Evidence strength: **WEAK (0 qualifying)**.

### TGR — Reload state-reset omission

This category is a full-reload path whose load can leave old rows reachable because no delete, truncate, atomic replacement, or table swap is established in the same execution boundary. A rule looks for a full-source read followed by append/`INSERT` with none of those reset patterns. It is narrower than NIW: the diagnostic claim is stale/full-reload state, not any retry.

| Repository | Commit/PR/issue | What happened | Why it matches | Access |
| --- | --- | --- | --- | --- |
| — | — | No qualifying GitHub report or diff was found in this pass. | — | — |

Evidence strength: **WEAK (0 qualifying)**.

### DSH — Dynamic SQL or stored-procedure re-execution hazard

Dynamic SQL is hazardous when the mutation target/predicate cannot be statically resolved and a retry can reapply a non-idempotent action. The signature is `EXECUTE IMMEDIATE`, `EXEC`, or constructed DML with interpolated identifiers/predicates and no execution key, immutable batch marker, or idempotent operation. It differs from NIW because the ambiguity arises from runtime SQL construction rather than the known write form.

| Repository | Commit/PR/issue | What happened | Why it matches | Access |
| --- | --- | --- | --- | --- |
| — | — | No qualifying GitHub report or diff was found in this pass. | — | — |

Evidence strength: **WEAK (0 qualifying)**.

### JTM — Schema-evolution join/type mismatch

This category is a join that remains executable but has altered key semantics after an upstream representation/type change, causing wrong matches, missing matches, or cardinality changes. Detect equality joins on unlike/inferred key types and require explicit normalization plus uniqueness/cardinality checks. It differs from TCD by requiring a relational-key impact, and from CDR by requiring a join rather than field absence.

| Repository | Commit/PR/issue | What happened | Why it matches | Access |
| --- | --- | --- | --- | --- |
| trinodb/trino | [Issue #17338](https://github.com/trinodb/trino/issues/17338) | The report describes type coercion that can silently truncate and alter comparison results. | Comparison semantics are relevant but no join or ETL pipeline example was shown. **Excluded from count.** | Description seen |

Evidence strength: **WEAK (0 qualifying)**.

### NHD — Null-handling semantic drift

Null-handling drift occurs when `COALESCE`, `IFNULL`, `NVL`, or equivalent defaulting changes the meaning of missing data after a source/version/schema change without validation of source presence, null rate, or output domain. It differs from CDR because the field remains present, and from TCD because the value change arises from null/default semantics rather than conversion.

| Repository | Commit/PR/issue | What happened | Why it matches | Access |
| --- | --- | --- | --- | --- |
| — | — | No qualifying GitHub report or diff was found in this pass. | — | — |

Evidence strength: **WEAK (0 qualifying)**.

### WCE — Incremental watermark or cursor window error

A watermark/cursor error creates a duplicate or gap when a boundary is replayed or skipped after ties, late data, retries, or partial completion. The signature is a strict/non-strict timestamp predicate based on a stored maximum with no deterministic tie-breaker/deduplication, or a cursor update outside the successful target-write transaction. It differs from BPT because it is progress-state safety rather than historic partition selection.

| Repository | Commit/PR/issue | What happened | Why it matches | Access |
| --- | --- | --- | --- | --- |
| seaweedfs/seaweedfs | [S3 lifecycle redesign](https://github.com/seaweedfs/seaweedfs/blob/master/S3_LIFECYCLE_REDESIGN.md) | The design states that a single cursor across per-filer streams is insufficient and that pruned logs can silently drop events. | Useful design rationale only; it is not a bug report/ETL pipeline instance. **Excluded from count.** | Description seen |
| dbt-labs/dbt-core | [Discussion #10672](https://github.com/dbt-labs/dbt-core/discussions/10672) | The microbatch proposal states that retrying a timed-out classic incremental query reprocesses the same batches and describes `MAX(date_day)` bookmark filtering. | Maintainer design discussion rather than a report of a concrete incorrect output; retained as a high-value structural search lead only. **Excluded from count.** | Description seen |

Evidence strength: **WEAK (0 qualifying)**.

## Revised taxonomy decision

No category is validated for paper claims yet. Keep the ten codes as **search hypotheses** rather than merge, drop, or promote them: the observed leads indicate that re-execution, schema evolution, coercion, snapshots, and cursors are plausible themes, but none meets the stated independent pipeline-and-diff evidence threshold. Premature merging would mask the fact that the evidence gap differs by category. A later pass may merge NIW/TGR, BPT/WCE, TCD/JTM, or CDR/NHD only after qualifying cases establish a common code-level cause.

## Search coverage log

Platform searched: public GitHub pages through a web search interface; commit/PR/issue search results were inspected when returned. GitHub API URLs were not accessible through that interface, so no API-derived claims were recorded. The engine did not expose a reliable total-hit count; the `retained` count below is the number of directly relevant candidate pages opened from the returned ranking.

| Query | Retained | Outcome |
| --- | ---: | --- |
| `site:github.com "fix duplicate" "INSERT" ETL commit` | 0 | No qualifying ETL artifact retained. |
| `site:github.com "missing truncate" ETL SQL pull request` | 0 | No qualifying artifact retained. |
| `site:github.com "watermark" "duplicate" incremental load issue` | 0 | No qualifying artifact retained. |
| `site:github.com "backfill" "partition" "fix" dbt` | 1 | dbt-core #2881, excluded: concurrent runs, not mutable partition selection. |
| `site:github.com/apache/airflow/issues "duplicate" "backfill"` | 0 | No qualifying artifact retained. |
| `site:github.com/dbt-labs/dbt-core/issues "schema change"` | 0 | No qualifying artifact retained. |
| `site:github.com/dagster-io/dagster/issues "watermark" OR "cursor"` | 1 | dagster #19593, excluded: duplicate scheduling rather than code-level write evidence. |
| `site:github.com/meltano/singer-sdk/issues "duplicate" OR "bookmark"` | 0 | No qualifying artifact retained. |
| `site:github.com/dbt-labs "column" "renamed" issue "schema"` | 0 | No qualifying artifact retained. |
| `site:github.com "LEAD(" "SCD" "fix" "GitHub"` | 0 | No qualifying artifact retained. |
| `site:github.com "COALESCE" "incorrect" "dbt" issue` | 0 | No qualifying artifact retained. |
| `site:github.com/airbytehq/airbyte/issues "cursor" "duplicate records"` | 0 | No qualifying artifact retained. |
| `site:github.com/airbytehq/airbyte/issues "watermark" "data loss"` | 0 | No qualifying artifact retained. |
| `site:github.com/airbytehq/airbyte/issues "type coercion"` | 0 | No qualifying artifact retained. |
| `site:github.com/airbytehq/airbyte/issues "SCD" "valid_to"` | 0 | No qualifying artifact retained. |
| `site:github.com/airbytehq/airbyte/issues "duplicate records" "incremental"` | 1 | dbt-core #10432 surfaced; excluded because `MERGE` failed rather than creating rerun duplicates. |
| `site:github.com/airbytehq/airbyte/issues "data duplication" cursor` | 0 | No qualifying artifact retained. |
| `site:github.com/apache/airflow/issues "duplicate rows" "backfill"` | 0 | No qualifying artifact retained. |
| `site:github.com/dbt-labs/dbt-core/issues "duplicate rows" "incremental"` | 2 | dbt-core #10432 and #10672 retained as excluded leads. |

## Categories requiring more evidence or removal

All ten remain WEAK. NIW, BPT, TCD, CDR, SCD, TGR, DSH, JTM, NHD, and WCE require two qualifying examples each before a paper can claim they are a verified real-world taxonomy. TGR, DSH, and NHD have no even partially related retained lead in this pass and should be searched first before retaining them.

## Pass 3: redirected mining conclusion (2026-08-12)

This pass deliberately excluded dbt, Airflow, Dagster, Spark, Delta, Trino, Airbyte, Hudi, and equivalent data-infrastructure repositories as primary sources. It searched for real downstream dbt projects, pipeline/DAG code, commit-oriented terms, and engineering writeups. No accepted instance was added: every retained lead was either generic guidance, controlled illustrative data, a framework result, or an explicitly detected failure. The strongest redirected lead was the public [Apache Fineract Business Intelligence](https://github.com/apache/fineract-business-intelligence) dbt/ETL project: its README explicitly says that a prior incremental run can leave duplicates, but the condition is caught by a dbt uniqueness test and therefore does not satisfy the paper's silent-bug gate.

| Code | Final evidence strength | Recommendation | Rationale |
| --- | --- | --- | --- |
| NIW | WEAK (0) | Supplement with a synthetic example | A real downstream project yielded only a detected duplicate condition; a controlled injected append/retry case can evaluate the intended static signature without claiming a real silent incident. |
| BPT | WEAK (0) | Supplement with a synthetic example | Wrong-partition risk is documented operationally, but no inspectable real incident diff was found. |
| TCD | WEAK (0) | Supplement with a synthetic example | No downstream implicit-cast regression with a complete, inspectable before/after was found. |
| CDR | WEAK (0) | Supplement with a synthetic example | Rename risk appears in generic migration guidance, not in a qualifying incident artifact. |
| SCD | WEAK (0) | Supplement with a synthetic example | Available interval examples were deliberately constructed teaching cases. |
| TGR | WEAK (0) | Merge into NIW | Reload-reset omission is a full-reload mechanism for the same repeated-write symptom; no independent evidence supports it as a distinct category. |
| DSH | WEAK (0) | Merge into NIW | Dynamic construction affects analyzability, but its failure effect is repeated unsafe mutation; no distinct incident evidence was found. |
| JTM | WEAK (0) | Merge into TCD | Join-key type evolution is a relational subcase of type-semantic drift; no distinct downstream incident was found. |
| NHD | WEAK (0) | Supplement with a synthetic example | The null-default semantic pattern remains independently meaningful, but this pass found no auditable real incident. |
| WCE | WEAK (0) | Supplement with a synthetic example | Instructional examples describe the pattern but do not establish a real, inspectable cursor incident. |

The recommended synthetic examples must be clearly labeled **SYNTHETIC**, must be injected only into a clean independent open-source pipeline (never DataForge), and must retain the upstream project's license/provenance plus a minimal test proving the bad behavior before the analyzer rule is evaluated. They are suitable for rule evaluation, not for claims about real-world prevalence.
