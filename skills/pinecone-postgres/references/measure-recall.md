# Measure before and after

Before switching an index, measure what queries return today; after switching, measure again with
the same queries. Without a baseline there is no way to tell whether the change helped, and a
filtered search that silently returns too few rows looks fine until someone counts.

## Ground truth

- Exact search: the same SQL in a transaction with `SET LOCAL enable_indexscan = off`. It reads every
  matching row, so it is slow but always right.
- Recall: the share of the exact top k the index returned. Count rows tied at the cutoff distance as
  correct, or near-duplicate items make good results look wrong.
- A useful pass or fail per query: a full page with at least 9 of the exact top 10. Readers feel
  short pages more than averages.

## Enough queries

- Use 20 or more realistic queries for each filter value that matters, including the smallest
  groups; small groups are where HNSW misses most.
- Report median latency, and say what hardware and settings were used.

## Check the plan

Run `EXPLAIN` (or enable `auto_explain`) and confirm which index each query used. If the
pg_pinecone index never appears, the table is probably small enough that Postgres prefers a
sequential scan.

## Reporting

Round numbers that change between runs; HNSW builds vary slightly, so recall and build times move a
little each time. Compare speed only among methods that return a correct page: an index that
returns nothing is fast.
