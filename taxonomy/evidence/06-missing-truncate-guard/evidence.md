# TGR — Reload state-reset omission

## Accepted evidence

None. Count: **0**.

No accessible, in-scope GitHub incident with an inspected before/after write path was retained in this pass.

Search query: `site:github.com "missing truncate" ETL SQL pull request`; retained candidates: 0.

## Redirected search pass (2026-08-12)

Accepted evidence: **none**. No real downstream public pipeline commit or complete incident showed a reload that omitted its state reset and silently persisted stale/duplicate data.

Queries: `"forgot truncate" reload "duplicate" "GitHub" -apache -dbt-labs`; `"missing truncate" reload duplicate data fix`; `full refresh duplicate rows commit fix`. Result: 0 qualifying leads.
