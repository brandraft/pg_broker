---
title: Installation & Deployment
description: Deploy pg_broker with CloudNativePG, Docker Compose, or build from source.
---

## CloudNativePG (Kubernetes HA)

The repository `Dockerfile` builds separate `cnpg` (PostgreSQL 17.5 + `pg_broker`) and `gateway` targets. Gateways connect to PostgreSQL over certificate- and hostname-verified TLS and advertise a shared Kubernetes `Service` endpoint.

Live verification passed on 3 CNPG database instances (`ANY 1` synchronous replication) + 2 gateways across:

- Gateway deployment restarts
- Database switchover and synchronous-standby fencing
- Hard primary-host power loss (`105.82 s` to consumer resume)
- Separate-cluster logical restore via `pg_dump`/`pg_restore`

See [`deploy/cnpg/README.md`](https://github.com/justusepostgres/pg_broker/blob/main/deploy/cnpg/README.md) and [`deploy/cnpg-ha/README.md`](https://github.com/justusepostgres/pg_broker/blob/main/deploy/cnpg-ha/README.md) for Kubernetes manifests and verification scripts.

## Docker Compose (Local Development)

```sh
docker compose up --build -d
BOOTSTRAP_SERVERS=127.0.0.1:9092 .venv/bin/python examples/client.py
docker compose restart gateway
```

The Compose file binds both ports to loopback. If you change the database password, update the gateway’s `DATABASE_URL` as well. Kafka-side authentication and TLS are not implemented—keep the Kafka gateway endpoint on a trusted network.

## Least-Privilege Database Service Account

The sample CNPG bootstrap grants core gateway privileges. For outbox processing, also grant execute on the relay function and restart the gateway. For a restricted gateway role, grant `CONNECT` on the database and `EXECUTE` on the security-definer entry points (tables and internal functions are revoked from `PUBLIC`):

```sql
GRANT CONNECT ON DATABASE postgres TO broker_app;
GRANT EXECUTE ON FUNCTION public.broker_call(jsonb) TO broker_app;
GRANT EXECUTE ON FUNCTION public.broker_fetch_many(jsonb) TO broker_app;
GRANT EXECUTE ON FUNCTION public.broker_fetch_binary(jsonb) TO broker_app;
GRANT EXECUTE ON FUNCTION public.broker_append_bytes(text, integer, bytea) TO broker_app;
GRANT EXECUTE ON FUNCTION public.broker_commit_many(jsonb) TO broker_app;
-- Include this grant for gateways that should drain the v0.2.0 outbox.
GRANT EXECUTE ON FUNCTION public.broker_outbox_relay(integer) TO broker_app;
```

The gateway detects optional fetch, append, and bulk commit functions at startup and can fall back to older paths. Without relay permission it leaves outbox rows pending. Restart gateways after adding grants to activate the faster binary read/write paths.
