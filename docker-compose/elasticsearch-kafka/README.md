# Elasticsearch + Kafka

The most scalable configuration. Uses Elasticsearch for indexing and search, and Kafka as the queue and event streaming backbone. Designed for high-throughput, distributed production environments.

## When to use this

- High event volume requiring distributed queue processing
- You need durable, replayable message streams
- Your team already operates Kafka (or is prepared to)

## Trade-offs

- More infrastructure to manage (Kafka + ZooKeeper or KRaft, Elasticsearch)
- Higher resource requirements
- Best suited for teams with Kafka operational experience

## Services

| Service | Purpose |
|---------|---------|
| `kestra` | Kestra server (standalone mode) |
| `postgres` | PostgreSQL database (required for core metadata) |
| `elasticsearch` | Elasticsearch for indexing and search |
| `kafka` | Kafka for queue and event streaming |

## Getting started

```bash
docker compose up -d
```

## Configuration

_Coming soon._
