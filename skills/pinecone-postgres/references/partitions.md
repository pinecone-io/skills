# Partitions: one Pinecone namespace per tenant

On the `remote` engine, a partition column gives each of its values its own Pinecone namespace.
Choose a filter column when tenants share one search space and queries only narrow results; choose a
partition column when tenants must be stored and searched apart.

```sql
SELECT pinecone.create_index('docs', 'embedding', engine => 'remote', partition_column => 'tenant_id');
-- or, while a native index goes remote:
SELECT pinecone.set_engine('docs', 'remote', partition_column => 'tenant_id');
```

## Rules

- Namespaces are named `<schema>.<table>:<value>`, at most 512 bytes.
- The column must be NOT NULL and `smallint`, `integer`, `bigint`, `text` or `varchar` (no `uuid`).
  The table needs a single-column primary key.
- Declare the partition when the index is created or goes remote, not on an index that is already
  remote. On `engine => 'native'` the column is only a filter key.
- Every query needs `WHERE tenant_id = <value>`. A query without it, or with `IN` or a range, is
  refused before any request is sent, so one tenant's search can never read another's rows.
- Pinecone limits namespaces per index by plan (100 on Starter, more on paid plans). A refusal shows
  up as a failed partition in `pinecone.status()`.
- `pinecone.delete_partition('docs', 42)` deletes a tenant's namespace. The rows stay in Postgres.

Full detail: "Partition column on a remote index" in the reference,
https://github.com/pinecone-io/pg_pinecone/blob/main/docs/reference.md
