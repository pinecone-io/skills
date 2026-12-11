---
name: pinecone-postgres
description: Sets up and uses pg_pinecone, Pinecone's open-source PostgreSQL extension for vector, filtered, full-text (BM25) and hybrid search on a pgvector column, served by the native, pgvector or remote Pinecone engine. Use it to add vector or semantic search to Postgres, configure pg_pinecone in a repository, replace a pgvector HNSW or IVFFlat index, fix filtered pgvector queries that return too few rows, store and search embeddings for RAG, move search from Postgres to Pinecone and back, or debug a pinecone.* SQL function or pg_pinecone error. Also use it to report a pg_pinecone bug, request a feature, upvote an existing GitHub issue, or get help in the pg_pinecone Discord channel. Use whenever the user mentions pg_pinecone, pgvector, Pinecone with Postgres, or vectors, embeddings or semantic search in Postgres or PostgreSQL, even if they do not name pg_pinecone. Not for the Pinecone SDKs or console on their own.
---

# pg_pinecone

pg_pinecone backs one pgvector `vector(n)` column with one of three engines. Queries never change
across engines: `ORDER BY embedding <=> $1 LIMIT k` is served by whichever engine backs the column.
Everything lives in schema `pinecone`. It is open source (Apache-2.0) and needs PostgreSQL 17 or 18
with pgvector. Written against pg_pinecone 0.14.0.

- Docs: https://docs.pinecone.io/guides/pg-pinecone/overview
- SQL reference (every function, setting and error): https://github.com/pinecone-io/pg_pinecone/blob/main/docs/reference.md
- Operator runbook: https://github.com/pinecone-io/pg_pinecone/blob/main/docs/runbook.md
- All docs in one file, for agents: https://raw.githubusercontent.com/pinecone-io/pg_pinecone/main/llms-full.txt

## Which engine

| Engine | Pick it when | Needs |
|---|---|---|
| `native` (default) | Filtered or unfiltered search inside Postgres, a small on-disk index, no network. Pushes one equality filter column into the scan. | nothing |
| `pgvector` | The table already has an HNSW index and queries do not filter. | pgvector |
| `remote` | The table has outgrown one Postgres server, or search should stop competing with transactions. Search runs on a Pinecone serverless index; rows stay in Postgres. | stored API key, `shared_preload_libraries = 'pg_pinecone'`, restart |

Full-text and hybrid search over text columns is a separate lane: `pinecone.track_docs` plus
`pinecone.search_docs` (BM25 on a Pinecone document index; `engine => 'local'` uses Postgres FTS with
no key). See `references/full-text-search.md`.

## Set up pg_pinecone in a repository

Use this when asked to add or configure pg_pinecone for a project. The goal is that the app's
existing vector column and SQL keep working, now backed by a pg_pinecone index.

1. **Find how Postgres runs.** Look at Compose files, Dockerfiles, example environment files,
   deployment config and migrations (Alembic, Prisma, Django, Rails, Knex, Flyway, plain SQL). Note the
   Postgres major version, every `vector(n)` column, and every existing `USING hnsw` or `ivfflat`
   index with its operator class. Read config, not secrets: do not open real `.env` files.
2. **Pick the install path.** Ask the user before changing the image or data volume of a database
   that holds data they care about. Never delete data (a data volume, a table, a remote Pinecone
   index) without the user's explicit yes.
   - **Postgres in Docker that the project controls:** switch the image to
     `pineconeteam/pg_pinecone:pg17` or `:pg18` (it includes pgvector). A data directory only opens
     on the major version that created it, so a project on Postgres 16 or older needs a dump and
     restore. Offer a fresh volume only if the user confirms the data can be lost.
   - **A server the user manages:** a release build, PGXN or Postgres.app (see Install below).
   - **A managed Postgres service** (Amazon RDS, Cloud SQL, Azure and the like) can load only the
     extensions the provider ships. If it does not offer pg_pinecone, say so plainly, offer to run
     the image elsewhere (the Railway and Render templates below), and offer to upvote
     [issue #14](https://github.com/pinecone-io/pg_pinecone/issues/14), which tracks managed providers
     (see `references/report-an-issue.md`). Do not try to work around the provider. To keep the
     managed database and still use Pinecone for search, the app can write vectors to a Pinecone
     index through the SDK alongside Postgres: see `pinecone-quickstart`.
3. **Preload the library** if the project will use `remote` or `track_docs`:
   `shared_preload_libraries = 'pg_pinecone'` (Docker: `-c shared_preload_libraries=pg_pinecone`
   after the image name, or the Compose `command:`), then restart. A reload is not enough.
4. **Add a migration** in the project's own migration tool, pgvector first:
   ```sql
   CREATE EXTENSION IF NOT EXISTS vector;
   CREATE EXTENSION IF NOT EXISTS pg_pinecone;
   ```
5. **Create the index** for each vector column, matching the metric of the existing index
   (`vector_cosine_ops` is `cosine`, the default; `vector_l2_ops` is `l2`; `vector_ip_ops` is `ip`).
   If queries filter on one column with `=` (tenant, category), make it the `filter_column`:
   ```sql
   SELECT pinecone.create_index('items', 'embedding', filter_column => 'tenant_id');
   ```
   Replacing an HNSW index: build the pg_pinecone index first, then drop the HNSW one, so queries are
   served the whole time. Details in `references/switch-from-pgvector.md`. Keep the application's
   queries as they are.
6. **Verify.** `SELECT * FROM pinecone.doctor(remote => false) WHERE status <> 'ok';` should return
   no `fail` rows. `EXPLAIN` on a real query should show `Index Scan using <table>_<column>_pinecone_idx`;
   on a small table Postgres may choose a sequential scan, which is exact and fine. Run the
   project's tests.
7. **Report** what changed (image, migration, indexes) and what was not done. `remote` is optional
   and needs a Pinecone API key.

### Handling the Pinecone API key

Only `remote`, `track_docs` and Pinecone Inference (`pinecone.embed`, `pinecone.rerank`) need a key.
Check that `PINECONE_API_KEY` is set without printing its value:

```bash
[ -n "$PINECONE_API_KEY" ] && echo "PINECONE_API_KEY is set" || echo "PINECONE_API_KEY is missing"
```

If it is missing, ask the user to create one at https://app.pinecone.io/?sessionType=signup and
export it. Never print, log or echo the key, and never write it into a migration, a committed file
or a command's arguments, where other processes can read it.
Store it from the environment; psql reads it inside the session:

```bash
psql "$DATABASE_URL" <<'SQL'
\set key `printenv PINECONE_API_KEY`
SELECT pinecone.set_api_key(:'key');
SQL
```

In application code, pass it as a query parameter.

## Install

- **Docker** (pgvector image plus pg_pinecone; tags `pg17`, `pg18`, `latest` = pg18):
  `docker run -d -e POSTGRES_PASSWORD=secret pineconeteam/pg_pinecone:pg17 -c shared_preload_libraries=pg_pinecone`
  (the `-c` flag goes after the image name; it is only needed for `remote` and `track_docs`).
- **Prebuilt release:** from https://github.com/pinecone-io/pg_pinecone/releases, unpack
  `pg_pinecone-<version>-pg<17|18>-<platform>.tar.gz`, copy the archive's `lib/pg_pinecone.so` into
  `$(pg_config --pkglibdir)/` and every `extension/pg_pinecone*` file into
  `$(pg_config --sharedir)/extension/`. Linux x86_64 builds need an x86-64-v3 CPU.
- **PGXN:** `pgxn install pg_pinecone`, with Rust and `cargo install cargo-pgrx --version 0.19.2 --locked`.
- **Postgres.app** (macOS, PG 18): the `.pkg` from the releases page, then stop and start the server.
- **Hosted templates** with the extensions already created:
  [Railway](https://railway.com/deploy/pg-pinecone) and
  [Render](https://render.com/deploy?repo=https://github.com/pinecone-io/pg_pinecone_render).

Requirements: PostgreSQL 17 or 18, a superuser for `CREATE EXTENSION`, pgvector on the server.

## The first five calls

```sql
-- 1. health, no network
SELECT * FROM pinecone.doctor(remote => false);

-- 2. a table whose vector dimension matches the embedding model
CREATE TABLE items (id bigint PRIMARY KEY, body text, embedding vector(3));
INSERT INTO items VALUES (1, 'a', '[1,2,3]'), (2, 'b', '[4,5,6]'), (3, 'c', '[7,8,9]');

-- 3. a native index (default engine, default metric 'cosine'; 'l2' and 'ip' are the others)
SELECT pinecone.create_index('items', 'embedding');          -- creates items_embedding_pinecone_idx

-- 4. search with the operator of the metric: <=> cosine, <-> l2, <#> inner product
SELECT id, body FROM items ORDER BY embedding <=> '[1,2,4]' LIMIT 2;

-- 5. confirm the index is used (a toy table may prefer a seqscan: SET enable_seqscan = off for this check only)
EXPLAIN (COSTS OFF) SELECT id FROM items ORDER BY embedding <=> '[1,2,4]' LIMIT 2;
```

Embeddings from Pinecone Inference (needs the stored key; `pinecone.embed` returns `real[]`):

```sql
-- multilingual-e5-large is 1024-d, so the column must be vector(1024)
SELECT id, body FROM items
ORDER BY embedding <=> (SELECT pinecone.embed('what should I order?')::vector) LIMIT 5;
-- bulk: pinecone.embed_batch(text[]) returns (ordinal, embedding); input_type defaults to 'passage'
```

## Go deeper

Read only the file for the task at hand.

| Task | Read |
|---|---|
| Filter vector search by tenant, category or another column | `references/filtered-search.md` |
| Replace a pgvector HNSW index | `references/switch-from-pgvector.md` |
| Move search to Pinecone, and back | `references/remote-engine.md` |
| Full-text or hybrid search from SQL | `references/full-text-search.md` |
| One Pinecone namespace per tenant | `references/partitions.md` |
| Docker, Compose and hosting settings | `references/deploy.md` |
| Show the change helped: recall, latency, plans | `references/measure-recall.md` |
| An error, a stuck queue, an upgrade | `references/troubleshooting.md` |
| Report a bug, request a feature, upvote an issue | `references/report-an-issue.md` |

## When something fails: doctor() first

```sql
SELECT check_name, status, detail, hint FROM pinecone.doctor() WHERE status <> 'ok';
SELECT table_name, mode, queue_state, last_error FROM pinecone.status();
```

Each row carries the fix in `hint`. `doctor(remote => false)` makes no network request. Then read
`references/troubleshooting.md`, which covers the eight most common mistakes.

## Get help

- **Questions, ideas, feedback:** the #pg_pinecone channel in the Pinecone Discord, https://discord.gg/92bc8zPqGC
- **Bugs and feature requests:** follow `references/report-an-issue.md`. It searches existing issues
  first and upvotes a match instead of filing a duplicate, and it shows the user every post before
  it is made.
- **Security issues:** never a public issue. Report privately at
  https://github.com/pinecone-io/pg_pinecone/security/advisories/new
