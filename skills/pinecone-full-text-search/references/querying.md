# Querying

All reads on a Pinecone document index go through `idx.documents.search(...)` (ranked), `idx.documents.fetch(...)` (direct, by ID or filter), or `idx.documents.list(...)` (enumerate IDs). The interesting shape is the **single** `score_by` clause and the `filter={...}` predicate — everything else is plumbing.

## The one-scoring-type rule

A single `documents.search` request ranks by **one** scoring type. `score_by` accepts a list, but every entry must share a type, except that `text` and `query_string` (both BM25) can be mixed:

- `text` clauses, each listing one or more fields in `fields`. One clause over several fields scores the same as one clause per field.
- A single `query_string` clause, which targets multiple fields with inline `field:term` qualifiers inside the Lucene expression. It rejects `field` and `fields`.
- `dense_vector` clauses must appear alone.
- `sparse_vector` clauses must appear alone.
- `text` and `query_string` clauses can be combined. Any other mix, like `text` + `dense_vector`, is rejected by the server.

To compose lexical and dense / sparse signals, put the lexical signal in `filter` via the text-match operators (`$match_phrase` / `$match_all` / `$match_any`) and let the vector clause in `score_by` do the ranking. That's the supported hybrid pattern in `2026-07`.

## `score_by` signal types

### 1. `text` — BM25 token-OR on a single text field

```python
resp = idx.documents.search(
    namespace=NAMESPACE,
    top_k=5,
    score_by=[{"type": "text", "fields": ["body"], "query": "beautifully written"}],
    include_fields=["*"],
)
```

Tokenizes `query` with the field's analyzer, scores each matching document with a BM25 ranker over the inverted index, returns the top `top_k`. Multiple terms use **OR semantics** — documents matching any token participate, those matching more / rarer tokens score higher. Phrase constraints (adjacent words in order) are **not** supported here — use `query_string` with quotes, or a `$match_phrase` filter, for phrase semantics.

`fields` is a list of FTS-enabled `string` fields. A document matches if the query matches in any listed field, and its score is the sum of its BM25 scores in the fields that matched. The singular `field` form is deprecated: the SDK moves it into `fields` with a `DeprecationWarning`.

### 2. `query_string` — Lucene syntax (boolean / phrase / boost / slop / prefix / cross-field)

```python
resp = idx.documents.search(
    namespace=NAMESPACE,
    top_k=5,
    score_by=[{
        "type": "query_string",
        "query": 'body:(classic AND ("masterpiece" OR timeless)) NOT body:boring',
    }],
    include_fields=["*"],
)
```

Supported operators (full table in the public docs, summarized here):

| Operator       | Syntax              | Example                           |
|----------------|---------------------|-----------------------------------|
| Term           | `field:(word)`      | `body:(computers)`                |
| Multiple terms | `field:(a b)`       | `body:(machine learning)` (OR)    |
| Exact phrase   | `field:("words")`   | `body:("machine learning")`       |
| AND / OR / NOT | `AND` / `OR` / `NOT`| `body:(a AND (b OR c)) NOT d`     |
| Required       | `+term`             | `body:(+database search)`         |
| Excluded       | `-term`             | `body:(database -deprecated)`     |
| Phrase slop    | `"…"~N`             | `body:("fast search"~2)`          |
| Boost          | `term^N`            | `body:(machine^3 learning)`       |
| Phrase prefix  | `"… word"*`         | `body:("james w"*)`               |
| Fuzzy term     | `term~N` or `term~` | `body:(compxter~1)`               |
| Regex          | `field:/pattern/`   | `body:/comput.*/`                 |
| Cross-field    | `f1:(…) OR f2:(…)`  | `title:(quantum) OR body:(quantum machine)` |

Fuzzy (`~N`, edit distance 0-2; bare `~` picks a distance from term length) and regex (`/…/`, matched against analyzed tokens, not raw field text) are `query_string`-only — the `~` and `/…/` syntax is treated as literal text under `type: "text"`. Fuzzy matching is best-effort on stemmed fields, since a typo can shift which stem a term normalizes to; it's most reliable on fields without stemming.

**Cross-field clauses** are unique to `query_string` — they let one expression target multiple text-searchable fields with their own sub-clauses. The clause takes no `field` or `fields` (the server rejects both with a `400`): qualifiers in the expression choose the fields, and an unqualified term runs against every text-searchable field in the schema.

```python
score_by=[{
    "type": "query_string",
    "query": 'title:(quantum)^2 OR body:("machine learning")',
}]
```

Single-term prefix wildcards (`auto*`) are **not** supported. Use phrase prefix instead: `"machine lea"*` (phrase must contain at least two terms; only the last is matched as prefix).

#### Match-all — unfiltered results up to `top_k`

To populate an initial view before a user enters a query, or return an unfiltered list of documents, use `query_string` with `query: "*"` and omit `filter`:

```python
resp = idx.documents.search(
    namespace=NAMESPACE,
    top_k=10,
    score_by=[{"type": "query_string", "query": "*"}],
    include_fields=["*"],
)
```

This returns up to `top_k` documents from the namespace in **arbitrary order**, not relevance-ranked keyword results. The standalone `"*"` is a supported match-all query, distinct from unsupported single-term prefix wildcards such as `auto*`. No synthetic field, sentinel value, or schema change is needed.

### 3. `dense_vector` — score against a stored dense vector

```python
resp = idx.documents.search(
    namespace=NAMESPACE,
    top_k=5,
    score_by=[{"type": "dense_vector", "field": "embedding", "values": query_vector}],
    include_fields=["title", "body"],
)
```

`field` is a single string (singular) naming a `dense_vector` field. `values` is a `list[float]` matching the field's declared dimension. Typically produced by embedding the user's query through the same (or a compatible) model at runtime. For text embedders with a passage/query distinction (e.g. `multilingual-e5-large`), use `input_type="query"` on the query side. Must appear alone in `score_by`.

### 3b. `embed` / `sparse_embed` — score a field Pinecone embeds

```python
resp = idx.documents.search(
    namespace=NAMESPACE,
    top_k=5,
    score_by=[{"type": "embed", "fields": ["chunk_text"], "query": "how do I get my money back?"}],
    include_fields=["chunk_text"],
)
```

For a `string` field that declares `embed` (or `sparse_embed`, with `"type": "sparse_embed"`). Pass plain-text `query`; Pinecone embeds it with the field's model. Must appear alone in `score_by`.

### 4. `sparse_vector` — score against a stored sparse vector

```python
resp = idx.documents.search(
    namespace=NAMESPACE,
    top_k=5,
    score_by=[{
        "type": "sparse_vector",
        "field": "sparse_embedding",
        "sparse_values": {"indices": q.sparse_indices, "values": q.sparse_values},
    }],
    include_fields=["title", "body"],
)
```

Stored and queried as `{"indices": [...], "values": [...]}`. Hosted sparse models (e.g. `pinecone-sparse-english-v0`) return embeddings with `.sparse_indices` and `.sparse_values` ready to drop in. Must appear alone in `score_by`. The `sparse_vector` field this scores against must have been declared explicitly at schema-creation time — see `references/schema-design.md`.

## Multi-field BM25

Two equivalent ways to score across multiple text fields in one request:

**Option A — one `text` clause listing every field:**

```python
score_by=[{"type": "text", "fields": ["title", "intro", "body"], "query": q}]
```

This scores the same as one `text` clause per field. Use separate clauses only when each field needs a different query.

**Option B — one `query_string` cross-field expression:**

```python
score_by=[{
    "type": "query_string",
    "query": f'title:({q}) OR intro:({q}) OR body:({q})',
}]
```

Both reward documents that match in multiple fields. **`2026-07` weights every contributing field equally** — there is no per-clause weight parameter. To approximate weighting, use Option B with `^N` term boosts inside the query string (`title:({q})^3 OR body:({q})`).

## Filtering

Filters run **before** scoring — they shrink the candidate set, then the chosen `score_by` ranks survivors. Two families of operators.

### Text-match filters (on text-searchable fields)

These operate on `full_text_search`-enabled fields and reuse the field's tokenizer / stemmer. Each value is a single string (max 128 tokens). Not available inside `query_string` — they live in `filter`.

| Operator         | Semantics                                                    |
|------------------|--------------------------------------------------------------|
| `$match_phrase`  | Exact phrase match — tokens must be contiguous and in order. |
| `$match_all`     | All tokens present, in any order.                            |
| `$match_any`     | At least one token present.                                  |

```python
filter={"body": {"$match_phrase": "machine learning"}}      # exact phrase
filter={"body": {"$match_all":   "machine learning"}}      # both tokens, any order
filter={"body": {"$match_any":   "AI robotics"}}           # either token
```

These are the supported way to compose lexical pre-filtering with `dense_vector` (or `sparse_vector`) scoring — see "Cross-modal hybrid" below.

> **Scoring-only operators don't go in `filter`.** Phrase slop (`"…"~N`), term boost (`^N`), and phrase prefix (`"… word"*`) influence ranking, so they're available in `query_string` `score_by` but not in `filter`.

### Metadata filters (on filterable fields)

Standard comparison and membership operators. On a managed index, **none** of `string`, `string_list`, `float`, or `boolean` metadata fields are declared in the schema — any field present on an upserted document is auto-indexed for filtering regardless of type (see `references/schema-design.md` → "Filterable metadata — never schema-declared on managed indexes").

| Operator | Example                                                     | Semantics                            |
|----------|---------------------------------------------------------------|--------------------------------------|
| `$eq`    | `{"category": {"$eq": "tech"}}`                             | Equals                               |
| `$ne`    | `{"category": {"$ne": "archive"}}`                          | Not equals                           |
| `$gt`    | `{"year": {"$gt": 2023}}`                                   | Greater than                         |
| `$gte`   | `{"year": {"$gte": 2023}}`                                  | Greater than or equal                |
| `$lt`    | `{"year": {"$lt": 2025}}`                                   | Less than                            |
| `$lte`   | `{"year": {"$lte": 2025}}`                                  | Less than or equal                   |
| `$in`    | `{"category": {"$in": ["a", "b"]}}`                         | In list (works on `string_list` too) |
| `$nin`   | `{"category": {"$nin": ["a", "b"]}}`                        | Not in list                          |
| `$exists`| `{"category": {"$exists": true}}`                           | Field has a value (`true`) or absent |

### Composing with `$and` / `$or` / `$not`

Multiple keys at the top level of a filter object are implicitly AND-ed. Use `$and`, `$or`, `$not` for explicit / nested composition. Text-match and metadata filters compose freely:

```python
filter={
    "$and": [
        {"body": {"$match_all": "federal reserve"}},     # text-match operator
        {"category": {"$eq": "finance"}},                # metadata operator (auto-indexed, not schema-declared)
        {"year": {"$gte": 2024}},                         # metadata operator (also auto-indexed, not schema-declared)
        {"$not": {"tags": {"$in": ["opinion"]}}},
    ],
}
```

## Cross-modal hybrid: dense ranking + text-match filter

The supported way to compose lexical and dense signals in one request: dense (or sparse) `score_by`, plus a text-match `filter` that hard-restricts the candidate set to documents whose lexical field contains the right tokens / phrase.

```python
results = idx.documents.search(
    namespace=NAMESPACE,
    top_k=10,
    filter={"body": {"$match_phrase": "beautifully written"}},
    score_by=[{
        "type": "dense_vector",
        "field": "review_embedding",
        "values": embed("a moving family epic"),
    }],
    include_fields=["*"],
)
```

Read it top-down: only docs whose `body` contains the exact phrase `"beautifully written"`, ranked by dense-vector similarity to the embedding of "a moving family epic." One round trip, server-side hard filter, dense rerank.

When to use which text-match operator inside a hybrid query:

| Use `$match_phrase` when… | Use `$match_all` when…                       | Use `$match_any` when…                 |
|----------------------------|------------------------------------------------|------------------------------------------|
| Adjacency matters (named events, idioms, multi-word concepts where order is the signal). | All tokens are required but order is not (geography + topic, e.g. `"illinois cardinal"`). | At least one token is enough (broader recall — useful as a soft filter). |

## `include_fields` modes

`include_fields` controls what each match object carries back in the response.

| Value                        | Behaviour                                                      |
|-------------------------------|------------------------------------------------------------------|
| *(omitted, or `null`)*       | `_id` and `_score` only, on most builds — but some backend builds `400` on omission. |
| `[]`                         | `_id` and `_score` only (lightest payload).                    |
| `["*"]`                      | All stored fields (including fields not declared in the schema).|
| `["field1", "field2"]`       | Only the listed fields (projection).                            |

**Always pass `include_fields` explicitly** on `documents.search`. Being explicit avoids surprises and makes the call's intent obvious.

User metadata fields literally named `score` are returned alongside the system-owned `_score` match score — the leading underscore prevents collisions.

## Reading match objects

Match objects carry:

- `m.id` (string) — document ID (`_id` in the JSON).
- `m.score` (float) — system match score (`_score` in the JSON); **higher is better**.
- The fields requested via `include_fields`.

`m.id` and `m.score` always return the document ID and match score, even when a document has its own field named `score`. Read that field with `m.get("score")`. `m._id` and `m._score` are aliases.

## `documents.fetch` — direct retrieval by ID or filter

`documents.fetch` accepts exactly one of `ids` or `filter`:

```python
# By ID — never paginated.
fetched = idx.documents.fetch(
    namespace=NAMESPACE,
    ids=["doc-1", "doc-2", "does-not-exist"],
    include_fields=["*"],
)
for doc_id, doc in fetched.documents.items():
    print(doc_id, doc.to_dict())
```

Missing IDs are silently omitted from the response (no error). `ids` accepts 1–1000 entries per call.

A `filter`-based fetch is **paginated** — up to 10,000 documents per page:

```python
page = idx.documents.fetch(namespace=NAMESPACE, filter={"views": {"$gt": 100}}, include_fields=["*"])
while True:
    for doc_id, doc in page.documents.items():
        print(doc_id, doc.title)
    if page.pagination is None:
        break
    page = idx.documents.fetch(
        namespace=NAMESPACE,
        filter={"views": {"$gt": 100}},
        include_fields=["*"],
        pagination_token=page.pagination.next,
    )
```

An ID-based fetch never sets `response.pagination` (always `None`), so existing single-page `fetch(ids=...)` call sites need no loop.

## `documents.delete` — by ID, filter, or `delete_all`

```python
# By IDs (1–1000 per call). Non-existent IDs are silently ignored.
resp = idx.documents.delete(namespace=NAMESPACE, ids=["doc-1", "doc-2"])

# By filter — deletes every document matching the metadata expression.
resp = idx.documents.delete(namespace=NAMESPACE, filter={"views": {"$lt": 5}})
print(resp.matched_records)   # point-in-time count when the server accepted the request

# Wipe the entire namespace.
idx.documents.delete(namespace=NAMESPACE, delete_all=True)
```

Exactly one of `ids`, `filter`, or `delete_all` must be given. `documents.delete` returns a `DeleteDocumentsResponse` (it used to return `None`). `matched_records` is populated only for a filtered delete — it's a point-in-time count when the server accepted the request, not a promise about how many documents ultimately disappear (deletes apply asynchronously). It's `None` for an ID-list or `delete_all` delete. Deletes are permanent within the namespace.

## `documents.list` — enumerate document IDs

New in the graduated API — no equivalent existed under `pinecone.preview`. Lazily paginated, sorted by `_id`, and returns IDs only (no other fields):

```python
# Iterate every document ID in a namespace.
for doc in idx.documents.list(namespace=NAMESPACE):
    print(doc.id)

# Restrict to IDs starting with a prefix — handy for the chunk-ID convention
# in references/ingestion.md ("doc-42", "doc-42#p2", "doc-42#p3", ...).
for doc in idx.documents.list(namespace=NAMESPACE, prefix="doc-42"):
    print(doc.id)

# Page manually instead of letting the iterator follow every page.
for page in idx.documents.list(namespace=NAMESPACE, limit=20).pages():
    print(len(page.items), "ids, next token:", page.pagination_token)
```

`namespace` is required. `limit` (1–100) tunes page size only — the default iterator form above still walks every page; use `.pages()` (or `itertools.islice`) if you want to stop early. `prefix` is ASCII-only, ≤512 characters. There's no `filter` — for anything beyond an ID prefix, use `documents.search` or `documents.fetch(filter=...)` instead, both of which return actual field data.

Useful for confirming what's in a namespace before a `delete_all`, or auditing chunk coverage for a parent document by prefix.

## Worked cross-modal example — "pick your signal" pattern

One index with two FTS text fields and one multimodal dense vector field. The dense field holds an embedding that lives in a shared text/image space (e.g. a Gemini multimodal embedding of each document's representative image). Because text and image share the space, a typed description can be embedded as text and scored against the stored image vectors.

### Schema

```python
schema = (
    SchemaBuilder()
    .add_string_field("title", full_text_search={"language": "en"})
    .add_string_field("body",  full_text_search={"language": "en", "stemming": True})
    .add_dense_vector_field("image_embedding", dimension=DIM, metric="cosine")
    .build()
)
```

### Three query modes against the same index

**1. Pure text — multi-field BM25 token-OR.**

```python
resp = idx.documents.search(
    namespace=NS,
    top_k=10,
    score_by=[{"type": "text", "fields": ["title", "body"], "query": "transformer architecture"}],
    include_fields=["title", "body"],
)
```

**2. Exact phrase via `query_string`.**

```python
resp = idx.documents.search(
    namespace=NS,
    top_k=10,
    score_by=[{
        "type": "query_string",
        "query": 'body:("attention is all you need")',
    }],
    include_fields=["title", "body"],
)
```

**3. Pure dense — semantic query against stored vectors.**

```python
q_emb = embed("a paper introducing self-attention for sequence modeling")
resp = idx.documents.search(
    namespace=NS,
    top_k=10,
    score_by=[{"type": "dense_vector", "field": "image_embedding", "values": q_emb}],
    include_fields=["title", "body"],
)
```

**4. Hybrid — `$match_all` filter narrows; dense ranks.**

```python
q_emb = embed("self-attention for sequence modeling")
resp = idx.documents.search(
    namespace=NS,
    top_k=10,
    filter={"body": {"$match_all": "transformer"}},
    score_by=[{"type": "dense_vector", "field": "image_embedding", "values": q_emb}],
    include_fields=["title", "body"],
)
```

The same index supports all four modes; which one you want depends on whether the user's intent is keyword-driven (Mode 1), phrase-driven (Mode 2), appearance-driven (Mode 3), or "constrain by keyword, rank by appearance" (Mode 4). That's the pick-your-signal pattern — build the index once, vary the query shape per user intent.
