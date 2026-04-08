Opinionated, production-ready Docker Compose and Kubernetes configurations for deploying **Kestra**.

Every Kestra employee has a slightly different Docker Compose file on their machine. So do most users. This repository provides a maintained set of reference configurations so you don't have to guess what a solid setup looks like.

## What's included

The repository is organized into three top-level directories based on deployment method:

```
standalone/          Run Kestra directly on a host (no containers)
docker-compose/      Docker Compose recipes for different backend combinations
kubernetes/          Kubernetes manifests and Helm configurations (coming soon)
```

Each recipe is a self-contained directory with all necessary configuration files.

### Docker Compose

| Recipe | Backend | Best for |
|--------|---------|----------|
| [`jdbc-postgres`](docker-compose/jdbc-postgres/) | **PostgreSQL** (JDBC) | Getting started, small to mid-size deployments |
| [`jdbc-postgres-redis`](docker-compose/jdbc-postgres-redis/) | **PostgreSQL** + **Redis** | Production workloads that need faster queue processing |
| [`elasticsearch-redis`](docker-compose/elasticsearch-redis/) | **Elasticsearch** + **Redis** | Full-text search over logs |
| [`elasticsearch-kafka`](docker-compose/elasticsearch-kafka/) | **Elasticsearch** + **Kafka** | High-throughput, distributed production environments |

### Workers

Each Docker Compose recipe includes optional worker configurations:

- **Local workers** included in the main service
- **Dedicated workers** running as separate containers
- **Remote workers** connecting over gRPC

### Kubernetes

_(Coming soon)_

## Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/kestra-io/deployment-recipes.git
   cd deployment-recipes
   ```

2. Pick a recipe and start it:
   ```bash
   cd docker-compose/jdbc-postgres
   docker compose up -d
   ```

3. Open the Kestra UI at [http://localhost:8080](http://localhost:8080).

## Which recipe should I use?

If you're evaluating Kestra or running a smaller deployment, start with `jdbc-postgres`. It has the fewest moving parts and covers most use cases.

For production, `jdbc-postgres-redis` adds Redis as a dedicated queue backend, which improves performance under higher concurrency. The Elasticsearch and Kafka configurations are for teams that need advanced search or high-throughput event processing.

See the README in each recipe directory for configuration details and trade-offs.

## Contributing

If you spot an issue or want to propose a new recipe, open an issue or PR. These configurations are meant to evolve with Kestra, so feedback from real deployments is valuable.

## License

Apache License 2.0
