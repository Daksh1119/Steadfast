# DSH — Dynamic SQL or stored-procedure re-execution hazard

## Accepted evidence

None. Count: **0**.

No accessible, in-scope GitHub incident with an inspected dynamic-DML before/after path was retained in this pass.

Search coverage in this pass did not produce a relevant direct candidate; further search should use `EXECUTE IMMEDIATE`/`sp_executesql` together with `duplicate`, `retry`, and `backfill`.

## Redirected search pass (2026-08-12)

Accepted evidence: **none**. No inspected, downstream-pipeline dynamic-SQL artifact established a retry-created silent mutation.

Queries: `"EXECUTE IMMEDIATE" "retry" "duplicate" "GitHub"`; `EXECUTE IMMEDIATE duplicate retry fix commit`; `sp_executesql idempotent guard added commit`. Result: 0 qualifying leads; engine/framework results were discarded.
