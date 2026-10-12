# Configuration

[Start](Home) · [Installation](Installation) · [Security](Security-and-Operations)

The API reads environment variables and `.env`. Full reference: [`.env.example`](https://github.com/ArseneLupin0111/FlexServer/blob/main/.env.example) and the [config parser](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/config/app-config.ts). With Compose, only variables declared in the service's `environment` are passed into the container; do not assume every variable in `.env` is automatically visible to the API.

## Runtime and storage

| Variable | Default / requirement | Meaning |
| --- | --- | --- |
| `PORT` | `3000` | API port |
| `APP_MODE` | `demo` | `demo` simulates; `local` for real infrastructure |
| `DATA_DIR` | `data` | Application data |
| `PRIVATE_DIR` | `private` | Sensitive data/private keys; not public |
| `STORAGE_DRIVER` | `json` | `json` or `postgres` |
| `DATABASE_URL` | Required with Postgres | Connection string; keep secret |
| `DB_SSL` | `false` | Enables TLS for the database; the current configuration uses `rejectUnauthorized=false`, which does not guarantee certificate verification |
| `DB_POOL_MAX` | `10` | Connection pool limit |
| `POSTGRES_PASSWORD` | Required in Compose | DB password and input for building the connection string |
| `LOCAL_AGENT_ENABLED` | `true` in local | In-process metrics collector |

Changing the mode does not migrate demo data to real infrastructure. Use separate directories/databases. Docker Compose selects Postgres while a source run defaults to JSON. Migrations must run before the API uses Postgres:

```bash
npm run migrate:db
```

Run with `STORAGE_DRIVER=postgres` and the correct `DATABASE_URL` configuration. Optional Timescale migration:

```bash
npm run migrate:db -- --include-optional
```

This is not an automatic conversion of JSON data to Postgres. See the [storage guide](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/postgres-timescale-storage.md) before changing drivers.

## Dashboard authentication

| Variable | Default / requirement |
| --- | --- |
| `DASHBOARD_SESSION_SECRET` | Required in local, at least 32 characters |
| `DASHBOARD_SESSION_TTL_SECONDS` | `86400` seconds |
| `DASHBOARD_PUBLIC_ORIGIN` | Canonical origin `https://dashboard.example.test`; required when the terminal is enabled |
| `DASHBOARD_COOKIE_SECURE` | `false` for development; set `true` with HTTPS |
| `DASHBOARD_COOKIE_SAME_SITE` | `lax`; `none` requires Secure |
| `TRUST_PROXY_HOPS` | `0`; set to the exact number of trusted proxies, do not trust every proxy |

The origin contains only scheme + host + port if present; no path, query, fragment, credentials, or trailing `/`. If the public origin is HTTPS in local mode, the cookie must be Secure.

The admin password is **not set via an API environment variable**; use `npm run set-dashboard-password`. `DASHBOARD_ADMIN_PASSWORD` is a secret for the CI/CD bootstrap process, not a normal runtime login variable.

## SSH and terminal

| Variable | Default / purpose |
| --- | --- |
| `ALLOW_PRIVATE_NETWORK_TARGETS` | `false`; opt-in to private targets in local mode |
| `SSH_HOST_KEY_POLICY` | `strict`; do not weaken the policy to bypass trust errors |
| `SSH_HOST_KEY_PINS` | JSON map from VPS ID or `host:port` to fingerprint |
| `ENABLE_WEB_TERMINAL` | `false` |
| `TERMINAL_GLOBAL_LIMIT` | `10` |
| `TERMINAL_DASHBOARD_LIMIT` | `3` |
| `TERMINAL_VPS_LIMIT` | `2` |
| `TERMINAL_PENDING_LIMIT` | `10` |
| `TERMINAL_OPEN_TIMEOUT_MS` | `10000` |
| `TERMINAL_IDLE_TIMEOUT_MS` | `900000` |
| `TERMINAL_LIFETIME_MS` | `7200000` |

A real terminal requires local mode, authentication, the correct origin, a valid SSH target, and an already-trusted host-key pin. Enable it only after verifying HTTPS/WSS and the reverse proxy. Buffer, heartbeat, and revocation limits are described in `.env.example`.

## Rate limits and retention

| Variable | Default |
| --- | --- |
| `RATE_LIMIT_WINDOW_MS` / `RATE_LIMIT_MAX` | `60000` ms / `120` |
| `DOCKER_ALERT_ACK_RATE_LIMIT_WINDOW_MS` / `DOCKER_ALERT_ACK_RATE_LIMIT_MAX` | `60000` ms / `30` |
| `JOB_HISTORY_LIMIT` | `1000` jobs with JSON |
| `AUDIT_HISTORY_LIMIT` | `5000` events with JSON |
| `METRIC_WINDOW_LIMIT` | `120` samples/VPS window |
| `DOCKER_MAINTENANCE_INTERVAL_SECONDS` | `21600` |
| `DOCKER_ROLLUP_RETENTION_DAYS` | `30` |
| `DOCKER_RESOLVED_ALERT_RETENTION_DAYS` | `30`; does not prune open alerts |

## Release catalog for the agent

`AGENT_RELEASE_PUBLIC_KEY` and `AGENT_RELEASE_MANIFEST_URL` are an opt-in pair. If both are empty, the catalog is unavailable; setting only one variable fails startup. The public key is an Ed25519 base64 value of 32 raw bytes — **not the signing private key**. The manifest uses HTTPS on allowlisted GitHub hosts. `AGENT_RELEASE_TTL_SECONDS` defaults to `300`.

Configuring the catalog does not mean agent self-updates or upgrades are confirmed safe on every production host. Read the [upgrade runbook](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/local-agent-upgrade-operations.md).

## Sources

- [Environment reference](https://github.com/ArseneLupin0111/FlexServer/blob/main/.env.example)
- [Config parser](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/config/app-config.ts)
- [Compose environment](https://github.com/ArseneLupin0111/FlexServer/blob/main/docker-compose.yml)
- [Storage and migration](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/postgres-timescale-storage.md)
