# Elasticsearch + Redis

Uses Elasticsearch as the repository/indexing backend and Redis for the queue. This enables full-text search across logs and execution data.

## When to use this

- You need full-text search over execution logs and flow metadata
- Your team already operates Elasticsearch
- You want Redis-backed queues for better concurrency handling

## Services

| Service | Purpose |
|---------|---------|
| `kestra` | Kestra server (standalone mode) |
| `postgres` | PostgreSQL database (required for core metadata) |
| `elasticsearch` | Elasticsearch for indexing and search |
| `redis` | Redis queue backend |

## Getting started

```bash
docker compose up -d
```

## Configuration

_Coming soon._
