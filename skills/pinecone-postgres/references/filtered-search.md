# Filtered search

## The problem with HNSW

```sql
SELECT ... FROM objects WHERE department = $1 ORDER BY embedding <=> $2 LIMIT 10;
```

pgvector's HNSW index searches first and filters after. It collects `hnsw.ef_search` candidates
(default 40) from the whole table, then Postgres drops rows that fail the `WHERE`. When the filter
is selective, the page comes back short or empty, with no error.

pgvector's own fixes, measured on 503,480 Met Museum objects (20 queries in each of 19 departments;
"works" means a full page with at least 9 of the exact top 10; pg_pinecone 0.13.0, pgvector 0.8.7):

| Method | Works | Mean recall | Median time |
|---|---|---|---|
| HNSW default | 7% | 0.11 | 1.9 ms |
| `ef_search = 200` | 17% | 0.25 | 3.8 ms |
| Iterative scan | 50% | 0.72 | 22.6 ms |
| Exact search | 100% | 1.00 | 24.5 ms |
| pg_pinecone | 93% | 0.97 | 8.4 ms |

pgvector's iterative scan fills the page, so it looks fixed, but the rows it adds are often not the
closest. Exact search is always right but reads every matching row, so it slows as the group grows.
The full example: https://github.com/pinecone-io/pg-pinecone-examples/tree/main/filtered-search-with-pg-pinecone

## The fix

Give pg_pinecone the filter column when creating the index:

```sql
SELECT pinecone.create_index('objects', 'embedding', filter_column => 'department');
```

It applies `WHERE department = $1` while it searches, so it keeps going until it has enough
matching rows. How depends on the share of rows that match, which the index estimates:

- At or below `pinecone.mode_l_threshold` (default 0.01, 1% of rows): mode L, an exact filter-first
  scan of every matching row.
- Above it: mode H, IVF probing with the filter checked inside each probed list, probing more lists
  than an unfiltered search.

So "filters during the search" is always accurate; "pre-filters" is accurate only for narrow
filters. `SELECT pinecone.last_scan_mode();` after a query shows which mode ran.

## Limits

- One extra column per index: a filter column or a partition column. Its type must be `smallint`,
  `integer`, `bigint`, `text` or `varchar`.
- Only `=` on that column runs inside the index. Ranges, `IN` or a second column are applied to each
  returned batch; see mistake 3 in `troubleshooting.md` for how `pinecone.iterative_scan` handles
  that on native and remote indexes.
- For a tenant column on a remote index where tenants must be stored apart, use a partition column
  instead (`partitions.md`).

## Does the table need it?

- On small tables Postgres reads every matching row for filtered queries instead of using the index,
  because that is cheaper, and those results are already exact. In the example above, Postgres chose
  a sequential scan at 50,000 rows and the index at 503,480 rows with default planner costs; the
  crossover depends on the data and settings. Check with `EXPLAIN`.
- Do not force the index with `enable_seqscan = off` in production code. It is fine in a one-off
  check that the index works.
- Groups that are a small share of the table are where HNSW misses most. Measure those first
  (`measure-recall.md`).
