# Docker Compose Recipes

Production-ready Docker Compose configurations for deploying Kestra with different backend combinations.

## Recipes

| Recipe | Backend | Best for |
|--------|---------|----------|
| [`jdbc-postgres`](jdbc-postgres/) | PostgreSQL (JDBC) | Getting started, small to mid-size deployments |
| [`jdbc-postgres-redis`](jdbc-postgres-redis/) | PostgreSQL + Redis | Production workloads that need faster queue processing |
| [`elasticsearch-redis`](elasticsearch-redis/) | Elasticsearch + Redis | Full-text search over logs and executions |
| [`elasticsearch-kafka`](elasticsearch-kafka/) | Elasticsearch + Kafka | High-throughput, distributed production environments |

## Worker configurations

Each recipe includes optional worker configurations:

- **Local workers** included in the main service (default)
- **Dedicated workers** running as separate containers
- **Remote workers** connecting over gRPC (Enterprise Edition)

## Quick start

```bash
cd jdbc-postgres
docker compose up -d
```

Then open the Kestra UI at [http://localhost:8080](http://localhost:8080).
