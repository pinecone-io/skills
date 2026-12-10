# Full-text and hybrid search from SQL

pg_pinecone keeps a Pinecone document index in sync with a table's text columns and searches it with
BM25. It needs the stored API key and the preloaded worker. `engine => 'local'` searches with
Postgres full-text search instead, with no key and no delay.
Docs: https://docs.pinecone.io/guides/pg-pinecone/full-text-search

## Track and search

```sql
SELECT pinecone.track_docs('articles',
  text_columns     => '["title", "body"]',
  metadata_columns => ARRAY['author'],
  vector_column    => 'embedding');                 -- optional: the one dense field, for hybrid search
SELECT pinecone.flush_docs('articles');              -- true once every committed change was delivered

SELECT a.id, a.title, s.score
FROM pinecone.search_docs('articles', 'postgres vector search', k => 10) s
JOIN articles a ON a.id = s.id::bigint
ORDER BY s.rank;
```

`search_docs` returns only `(id text, score real, rank integer)`; join back to the table for the
columns. Search is eventually consistent: a change is searchable up to about a minute after
`flush_docs` reports delivery.

## Parameters

`search_docs(tbl, query, mode => 'text', field, must, filter, vector, engine => 'remote', k => 10, partition)`

- `query`: BM25 over every declared text column, or over `field` alone.
- `mode => 'query_string'`: Lucene syntax such as `title:(postgres AND "vector search"^2) -body:old`.
- `must`: text-match requirements, with `$match_phrase`, `$match_all` or `$match_any`.
- `filter`: conditions on the declared `metadata_columns`.
- `vector`: rank by the dense field instead of BM25. With a `query` and a `field`, the text becomes a
  `$match_all` requirement and the vector ranks what is left: hybrid search in one request.
- `k`: 0 to 10,000.

## Notes

- Row-level security applies to the join, not to Pinecone: the remote engine returns every match's
  id and score, and the join drops rows the caller cannot see.
- A 429 is either the monthly quota (SQLSTATE 53400) or a rate limit (transient); the message says
  which.
- Other functions: `pinecone.embed` and `pinecone.embed_batch` (default model
  `multilingual-e5-large`), `pinecone.rerank` (default `bge-reranker-v2-m3`).
- Full detail: "Document sync (`track_docs`)" and "Search (`search_docs`)" in the reference.
