# Run and deploy pg_pinecone

## Local, with Docker Compose

```yaml
name: my-app
services:
  db:
    image: pineconeteam/pg_pinecone:pg17     # or pg18; built for linux/amd64 and linux/arm64
    command: ["postgres", "-c", "shared_preload_libraries=pg_pinecone"]
    environment:
      POSTGRES_PASSWORD: postgres
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
volumes:
  pgdata:
```

- Bind ports to `127.0.0.1` for local work, and give each project its own Compose `name:` and ports
  so several can run at once.
- To compare engines side by side, run a second container on the matching `pgvector/pgvector` tag
  with the same data.
- For large index builds raise `maintenance_work_mem` (2GB), `max_parallel_maintenance_workers` (7)
  and the container's `shm_size` (3g). Building 500,000 rows of 768 dimensions needed about 8 GB of
  Docker memory.
- Read the database URL from an environment variable with a local default, so the same code runs
  against a hosted database.

## Hosting

- Railway: https://railway.com/deploy/pg-pinecone
- Render: https://render.com/deploy?repo=https://github.com/pinecone-io/pg_pinecone_render
- Any host that runs containers can run the image directly.
- A managed Postgres service needs to ship pg_pinecone, because the library must be in
  `shared_preload_libraries`. Otherwise run the image yourself, and upvote
  [issue #14](https://github.com/pinecone-io/pg_pinecone/issues/14).
