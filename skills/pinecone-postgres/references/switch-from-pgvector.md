# Switch from pgvector HNSW to pg_pinecone

The `vector` column, the data and the application SQL stay the same. Only the index changes.

## Steps

1. Run Postgres with pg_pinecone installed. In Docker, use the pg_pinecone image, which includes
   pgvector, and preload the library if the table may go `remote` later:

   ```yaml
   services:
     db:
       image: pineconeteam/pg_pinecone:pg17
       command: ["postgres", "-c", "shared_preload_libraries=pg_pinecone"]
   ```

   Keep the same Postgres major version as the existing data directory.

2. Create the extension after pgvector:

   ```sql
   CREATE EXTENSION IF NOT EXISTS vector;
   CREATE EXTENSION IF NOT EXISTS pg_pinecone;
   ```

3. Build the pg_pinecone index, then drop the HNSW index. HNSW keeps serving queries while the new
   index builds.

   ```sql
   SELECT pinecone.create_index('objects', 'embedding', filter_column => 'department');
   DROP INDEX objects_embedding_hnsw;
   ```

   `create_index` uses cosine by default; pass `metric => 'l2'` or `metric => 'ip'` to match
   `vector_l2_ops` or `vector_ip_ops`. The index is named `<table>_<column>_pinecone_idx`. Leave out
   `filter_column` if queries do not filter.

   If the HNSW index was itself built by `pinecone.create_index(.., engine => 'pgvector')`,
   `SELECT pinecone.set_engine('objects', 'native');` does both steps: it builds the native index,
   then drops the HNSW one.

4. Check the plan: `EXPLAIN` on a real query should show
   `Index Scan using objects_embedding_pinecone_idx`. Small tables may use a sequential scan instead.

5. Measure recall before and after with the same queries (`measure-recall.md`).

## Size and build time, measured

On 503,480 rows of 768 dimensions: HNSW was about 1.5 GB and built in about 30 s with
`maintenance_work_mem = 2GB`, 7 parallel workers and `shm_size: 3g`. The pg_pinecone index was
67 MB and built in about 20 s.

## Tips

- Keep the pg_pinecone statements in one migration, so the switch is easy to find, review and
  reverse.
- To switch back: drop the pg_pinecone index and recreate the HNSW index. If the table is on
  `remote`, switch it to `native` first.
