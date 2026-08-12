# SCD — SCD boundary or versioning error

## Accepted evidence

None. Count: **0**.

## Excluded lead

| Repository | Link | Observed description | Reason excluded | Access |
| --- | --- | --- | --- | --- |
| dbt-labs/dbt-core | [Discussion #7018](https://github.com/dbt-labs/dbt-core/discussions/7018) | The discussion says custom snapshot materializations cannot rename the required `dbt_scd_id`, `dbt_valid_from`, and `dbt_valid_to` columns. | SCD-related design constraint, not an observed overlapping/gapped interval bug. | Description seen |

Search query: `site:github.com "LEAD(" "SCD" "fix" "GitHub"`; retained candidates: 0.
