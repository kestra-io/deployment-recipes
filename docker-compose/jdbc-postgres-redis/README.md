# JDBC PostgreSQL + Redis

Adds Redis as a dedicated queue backend on top of the PostgreSQL JDBC configuration. This improves performance under higher concurrency compared to the JDBC-only queue.

## When to use this

- Production workloads with moderate to high concurrency
- You want better queue throughput without the complexity of Kafka
- You're scaling beyond what the JDBC queue handles comfortably

## Services

| Service | Purpose |
|---------|---------|
| `kestra` | Kestra server (standalone mode) |
| `postgres` | PostgreSQL database |
| `redis` | Redis queue backend |

## Getting started

```bash
docker compose up -d
```

## Configuration

_Coming soon._
