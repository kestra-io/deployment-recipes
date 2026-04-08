# JDBC PostgreSQL

The simplest production-viable recipe. Kestra uses PostgreSQL as both its database backend and queue implementation via JDBC.

## When to use this

- You're evaluating Kestra or running a smaller deployment
- You want the fewest moving parts
- Your workload doesn't require dedicated queue infrastructure

## Services

| Service | Purpose |
|---------|---------|
| `kestra` | Kestra server (standalone mode) |
| `postgres` | PostgreSQL database |

## Getting started

```bash
docker compose up -d
```

## Configuration

_Coming soon._
