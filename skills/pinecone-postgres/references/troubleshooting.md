# Troubleshooting

## Start with doctor()

```sql
SELECT check_name, status, detail, hint FROM pinecone.doctor() WHERE status <> 'ok';
```

One row per check (`version`, `shared_preload_libraries`, `pgvector`, `credentials`,
`control_plane_url`, `reachability`, `outbox`, `failed_partitions`, `worker`), each `ok`, `warn` or
`fail`, with the fix in `hint`. `pinecone.doctor(remote => false)` makes no network request. Then
`SELECT table_name, mode, queue_state, last_error FROM pinecone.status();` for per-table queue state
(`idle`, `active`, `backoff`, `parked`, `NO WORKER`). Only after that read the "Errors" table in the
reference: https://github.com/pinecone-io/pg_pinecone/blob/main/docs/reference.md#errors

`doctor()` arrived in 0.13.0. On an older install it does not exist until
`ALTER EXTENSION pg_pinecone UPDATE` has run.

## Common mistakes

1. **`remote` or `track_docs` without `shared_preload_libraries`.** The background worker that drains
   writes and backfills only starts when `pg_pinecone` is preloaded; otherwise `status()` shows
   `queue_state = 'NO WORKER'` and `promote`, `create_index(.., engine => 'remote')` and `track_docs`
   warn. Fix: `shared_preload_libraries = 'pg_pinecone'` in postgresql.conf (Docker: the `-c` flag)
   and a **restart**; a reload is not enough. The `doctor()` rows `shared_preload_libraries` and
   `worker` say so.
2. **Upgrading: restart first, then `ALTER EXTENSION pg_pinecone UPDATE`.** Install the new files,
   restart Postgres, then run the update in every database. Between the two the worker idles
   (`SELECT * FROM pinecone.worker_version()` shows `idle = true`, `compiled` newer than `installed`)
   and `doctor()` warns on `version`. Updating before the restart fails with
   `could not find function "..._wrapper"`. Never overwrite the loaded `.so` in place (delete, then
   copy, or `install -m 755`).
3. **Expecting any `WHERE` to be filtered inside the search.** An index pushes exactly one equality
   column: `filter_column => 'col'` on `create_index` (native and remote). Every other predicate is
   applied after a batch comes back. On a native index the default `pinecone.iterative_scan = auto`
   keeps scanning (up to `pinecone.max_scan_tuples`, 20,000 rows). On a remote index `auto` runs as
   `off`: it re-queries up to `pinecone.am_max_topk`, then errors; set `relaxed_order` to end quietly
   at `max_scan_tuples`. Under `off` a selective residual returns fewer than `LIMIT` rows.
   `SELECT pinecone.last_scan_mode()` and `pinecone.last_scan_stats()` after a query show what
   happened. See `filtered-search.md`.
4. **Dimension mismatch.** `vector(n)` must equal the model's output size and is fixed at
   `create_index` (a new model means a new column and index). Errors: pgvector's
   `expected N dimensions, not M` on INSERT, `pg_pinecone: different vector dimensions N and M` on a
   query, `pinecone.topk: query has N dimensions, but ... is tracked with dimension M`,
   `pinecone.search_docs: vector has N dimensions — index "..." expects M`. The native engine caps the
   dimension at what fits one page (an error names it); use `remote` above it.
5. **Session key where a stored key is required.** `SET pinecone.api_key` serves `embed`, `topk` and
   `search_docs` in that session only. `create_index(.., engine => 'remote')`,
   `set_engine(.., 'remote')`, `promote` and the worker need `pinecone.set_api_key(...)` (stored in
   `pinecone.secret`, `https://` URLs only). The errors read `engine 'remote' needs a stored API key`
   or `writers' sync triggers need pinecone.set_api_key(...)`. See SKILL.md for storing the key from
   the environment.
6. **Reading right after writing on `remote` or `track_docs`.** Both are eventually consistent with
   no read-your-writes: `flush()` and `flush_docs()` wait for delivery, and Pinecone indexes up to
   about a minute later. `native` and `pgvector` have no delay.
7. **`pinecone.topk` on a `create_index` table.** `topk` is for tables registered with
   `pinecone.track` or `pinecone.promote` (the older tracked-table surface); an index-managed table
   says `is managed by the pg_pinecone index — DROP INDEX to detach`. Query it with
   `ORDER BY ... LIMIT` instead.
8. **A parked queue.** `queue_state = 'parked'` means repeated permanent failures (bad payload,
   auth): read `last_error`, fix the cause, then `SELECT pinecone.outbox_retry('items')` (documents:
   `pinecone.unpark_docs`).

Also common:

- **`CREATE EXTENSION pg_pinecone` before `CREATE EXTENSION vector`.** pg_pinecone builds on the
  `vector` type; create pgvector first. The `doctor()` row `pgvector` fails when it is missing.
- **A managed Postgres service** that does not ship pg_pinecone cannot load it. Run the Docker image,
  a Railway or Render template, or a server you manage, and upvote
  [issue #14](https://github.com/pinecone-io/pg_pinecone/issues/14).
- **The index is never used on a small table.** Below a few hundred thousand rows Postgres often
  prefers a sequential scan for filtered queries, which is exact. Do not set `enable_seqscan = off`
  in production code to force the index.

## Settings worth knowing

Set with `SET pinecone.<name>`; the full list is under "Configuration" in the reference.

`api_key` (session only), `timeout_ms` (5000), `iterative_scan` (`auto`), `max_scan_tuples` (20000),
`mode_l_threshold` (0.01), `scan_fraction` and `rescore_multiplier` (0 = the index's calibrated
values), `am_cloud` / `am_region` (`aws` / `us-east-1`), `auto_maintain` (off; see
`pinecone.index_drift(idx)` and `pinecone.schedule_maintenance(idx)` for a native index that
drifted). `worker_enabled`, `worker_naptime_ms` and `databases` take effect only when preloaded, and
on `ALTER SYSTEM` plus a reload.

## Where to look next

- Reference: "Configuration" (every setting), "Function x mode support", "`pinecone.doctor()`",
  "`pinecone.status()` columns", "Errors" (message, cause, fix), "Limits".
- Runbook (https://github.com/pinecone-io/pg_pinecone/blob/main/docs/runbook.md): `NO WORKER`, parked
  queues, engine lifecycle, attaching an existing Pinecone index, partitioned tables, upgrading.
- Still stuck: ask in the Pinecone Discord, or file a bug with `report-an-issue.md`.
