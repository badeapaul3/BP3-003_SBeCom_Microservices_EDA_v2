# SBeCom — Event-Driven Microservices E-Commerce Platform

An e-commerce backend decomposed from a monolith into **seven Spring Boot services**, with event-driven
order processing, a distributed configuration server, service discovery, and a full observability stack.

This is the v2 of the SBeCom platform. Its predecessor — the monolith it was extracted from — is
[BP3-003_SBeCom_Microservices_Monolith_v1](https://github.com/badeapaul3/BP3-003_SBeCom_Microservices_Monolith_v1).
The two repositories together are a before/after record of the same domain.

## Services

| Service | Responsibility |
| :--- | :--- |
| `configserver` | Spring Cloud Config — serves per-environment configuration to the other services |
| `eureka` | Service discovery and registration |
| `gateway` | Single entry point, routing and cross-cutting concerns |
| `user` | Accounts, authentication, Keycloak-backed identity |
| `product` | Catalogue, categories, images |
| `order` | Order lifecycle and checkout |
| `notification` | Asynchronous notifications driven by events |

## Infrastructure

Provisioned with Docker Compose in [`deploy/docker/docker-compose.yml`](./deploy/docker/docker-compose.yml):

- **Data** — PostgreSQL (transactional), MongoDB (document data)
- **Messaging** — Kafka + Zookeeper (event backbone), RabbitMQ
- **Identity** — Keycloak
- **Observability** — Prometheus, Grafana, Loki + Alloy (logs), Zipkin (tracing), MinIO (object storage)

The `additional/` directory holds the standalone learning tracks that fed this platform: Kafka producer/consumer,
Keycloak auth demos, config-management demos, and the Loki/Prometheus evaluation stacks.

## Running it

```bash
git clone https://github.com/badeapaul3/BP3-003_SBeCom_Microservices_EDA_v2.git
cd BP3-003_SBeCom_Microservices_EDA_v2
docker compose -f deploy/docker/docker-compose.yml up -d
```

Bring the stack up bottom-first (config server → eureka → gateway → domain services). Port mappings for every
container are declared in the compose file; the gateway is the only service you need to call from outside.

## What it demonstrates

- **Domain decomposition** — seven services with separate data ownership, not a distributed monolith by directory
- **Event-driven consistency** — order flow carried over Kafka rather than synchronous call chains
- **Configuration as an external concern** — config server rather than per-service properties
- **Operability** — metrics, logs, traces and service registry wired in from the start rather than bolted on

## Known limitations

Stated plainly, because they are the honest state of this repository:

- **No automated tests.** The test surface is zero; correctness was verified by running the stack. This is the
  single biggest gap and the first thing I would address.
- **`additional/` is a learning scratchpad**, not production code. It is kept for the record, not as a reference.
- **Local-development credentials only.** Compose files use local passwords; runtime secrets are externalised.
- **No CI pipeline.** The build is reproducible locally but nothing gates a merge.

## Forthcoming

Testcontainers coverage for the service boundaries, a GitHub Actions build, and using the observability stack
to produce a per-service SLO baseline.

## License

MIT — see [LICENSE](./LICENSE).
