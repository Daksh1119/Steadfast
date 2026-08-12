# SCD — SCD boundary or versioning error

## Accepted evidence

None. Count: **0**.

## Excluded lead

| Repository | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| dbt-labs/dbt-core | [Discussion #7018](https://github.com/dbt-labs/dbt-core/discussions/7018) | The discussion says custom snapshot materializations cannot rename the required `dbt_scd_id`, `dbt_valid_from`, and `dbt_valid_to` columns. | SCD-related design constraint, not an observed overlapping/gapped interval bug. | Description seen |

Search query: `site:github.com "LEAD(" "SCD" "fix" "GitHub"`; retained candidates: 0.

## Redirected search pass (2026-08-12)

Accepted evidence: **none**.

| Source | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| Philipp Salvisberg blog | [Merging temporal intervals with gaps](https://salvisberg1.rssing.com/chan-35665870/all_p2.html) | The SQL walkthrough constructs overlapping, gapped, duplicate, and negative `valid_from`/`valid_to` intervals to explain cleansing logic. | Controlled illustrative data, not a real pipeline incident or fix artifact. | Description seen |

Queries: `"overlapping" "valid_from" "valid_to" "fix" "GitHub" -dbt-labs -apache`; `"overlapping" OR "gap" valid_from valid_to fix commit`; `LEAD window function SCD bug fix path:models`. Result: 1 illustrative lead, excluded; 0 accepted.
