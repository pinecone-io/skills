# Remote engine: move search to Pinecone, and back

Pinecone stores and searches the vectors; Postgres keeps the rows and the SQL. Use it when a table
outgrows one Postgres server, or when vector search should stop competing with transactions.

Needs `shared_preload_libraries = 'pg_pinecone'` (with a restart) and a stored API key. Store the key
from the environment, as SKILL.md shows; `SET pinecone.api_key` is session-only and not enough.

## Go remote

```sql
SELECT pinecone.set_engine('items', 'remote');       -- serverless index in pinecone.am_cloud / am_region (aws, us-east-1)
SELECT table_name, mode, queue_state, last_error FROM pinecone.status();  -- the worker backfills; wait for idle
SELECT pinecone.flush('items');                      -- true once queued writes were delivered (timeout_ms defaults to 60000)
```

- `set_engine` creates or adopts the Pinecone index and queues a backfill. Until the backfill
  finishes, queries keep using the local index and writes go to both, so there is no gap.
- A filter column carries over as Pinecone metadata.
- Pinecone needs up to about a minute after delivery to make new vectors searchable. Wait before
  measuring: right after `flush`, a filtered search can return 10 rows that are not the true top 10,
  and the same search a minute later finds them.
- Each query is a network round trip. In one test, filtered searches took 100 to 400 ms on remote
  against about 3 ms on native.
- On a small sample, set `enable_seqscan = off` in the test session or Postgres will not use the
  index at all.

## Come back to native

```sql
SELECT pinecone.set_engine('items', 'native');
```

It returns at once and queues a rebuild; queries keep using the remote index until the rebuild
starts. The rebuild is a blocking `REINDEX`: reads that use the index and writes to the table wait
for it (seconds to minutes, growing with table size), so plan it for a quiet time. On success the
Pinecone index it created (or this table's namespace, if the index is shared) is deleted.

## Keep it cheap and safe

- Try it on a sample table first to save quota.
- Keep the key out of code, logs and shell history.
- After switching back, list the project's Pinecone indexes to confirm the test index is gone, then
  `SELECT pinecone.clear_api_key();` if nothing else needs the key.
- Remote and `track_docs` are eventually consistent: see mistake 6 in `troubleshooting.md`.
