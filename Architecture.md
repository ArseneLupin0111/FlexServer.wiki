# Architecture

FlexServer is an npm workspaces monorepo: NestJS API (`packages/api`), React Vite dashboard (`packages/web`), and a separate Go host agent (`packages/agent`). This page explains components, data flows, and storage at the level needed to operate and debug. Daily usage is in [Usage](Usage); installation and environment variables are in [Installation](Installation) and [Configuration](Configuration).

## 1. Runtime overview

```mermaid
flowchart LR
  Browser["React dashboard<br/>packages/web"] <-->|REST + SSE + WSS| API["NestJS API<br/>packages/api<br/>Express + Helmet + rate-limit"]
  Agent["Go agent<br/>packages/agent<br/>Linux host"] -->|POST /api/agent/metrics<br/>bearer vma_*| API
  Agent -->|claim/result<br/>commands + logs| API
  API -->|ssh2 + ssh-keyscan| VPS["Remote VPS<br/>SSH"]
  Agent -->|Unix socket<br/>allowlist GET| Docker["Docker Engine<br/>/var/run/docker.sock"]
  API --> Store[("JSON files data/<br/>or PostgreSQL")]
```

- The backend starts from `packages/api/src/server.ts`: reads `PORT` (default `3000`), calls `createNestApp()`, `app.listen(port)`.
- `createNestApp` (`packages/api/src/app.ts`) creates the Express server, disables `x-powered-by`, keeps the Express 4-style query parser (`extended`), trusts proxy per `TRUST_PROXY_HOPS`, attaches a request ID, Helmet (CSP `default-src 'self'`, `frame-ancestors 'none'`, with Google Fonts allow), rate-limiting for mutations + login (in-memory store in JSON/demo, `rate_limit_buckets` table in Postgres; store errors are fail-closed `503`), serves static files from `public/` (`index.html`), a `1mb` JSON parser, a standard error filter, then mounts NestJS via `ExpressAdapter`.
- The SPA fallback applies only to registered client routes: `/`, `/vps/*`, `/pricing`, `/enterprise`, `/security`. `data/`, `private/`, `packages/api/`, `packages/web/` are never served statically.
- `createAppModule` (`packages/api/src/app.module.ts`) wires controllers/services via dependency injection and selects the repository per `STORAGE_DRIVER`.
- The terminal WebSocket is attached after `nestApp.init()` (`attachTerminalWebSocket`); the service manages sessions and a separate closer.

## 2. Backend modules

| Module | Source | Responsibility |
| --- | --- | --- |
| Config | `packages/api/src/config/app-config.ts` | Parses `APP_MODE`, terminal flags, private-network flags, storage directories, retention, SSH policy |
| VPS | `packages/api/src/vps/` | VPS metadata CRUD, provision/verify key, install/uninstall/upgrade/restart agent, rotate credential, SSH trust endpoints |
| SSH | `packages/api/src/ssh/` | `ssh2` wrapper + demo/host-policy gate, `ssh-keyscan` scan, pin resolution, verifier + key algorithm constraints |
| Agent ingest | `packages/api/src/agents/agent.controller.ts`, `agent.service.ts` | Verifies bearer tokens, ingests `POST /api/agent/metrics`, command queue, Docker management claim/result |
| Dashboard | `packages/api/src/dashboard/` | `GET /api/dashboard` overview (demo overview data + jobs/metrics/audit/terminal/settings) |
| Jobs / Metrics / Audit | `packages/api/src/jobs`, `metrics`, `audit` | Operations primitives, configurable history limits |
| Monitoring SSE | `packages/api/src/monitoring/` | Global stream `GET /api/monitoring/stream`, scoped `stream/:vpsId`, and `GET /api/vps/:id/monitoring/stream` |
| Docker monitoring | `packages/api/src/docker/docker-monitoring.*` | Latest + history/events/alerts/storage/rollups, v2 atomic ingest, retention/maintenance |
| Docker management | `packages/api/src/docker/docker-management.*` | Capability, `start/stop/restart` actions with confirm, claim/result for the agent |
| Docker logs | `packages/api/src/docker/docker-logs.*` | Ephemeral in-RAM broker, 1-1 subscription/viewer, separate SSE |
| Terminal | `packages/api/src/terminal/` | WebSocket sessions, global/dashboard/VPS limits, timeout, heartbeat, slow-consumer |
| Auth/session | `packages/api/src/auth/` | Login/logout/`me`, `DashboardSessionGuard`, `OriginGuard`, HttpOnly cookie |
| Local upgrade | `packages/api/src/local-upgrade/`, `release/` | Local agent upgrade job, Ed25519 manifest, release catalog, scoped updater credential |
| Persistence | `packages/api/src/persistence/` | Repository interface + two JSON/Postgres implementations, selected via `createRepositories` |

Main routes (see controllers for full prefixes):

- Dashboard/auth/health: `GET /api/dashboard`, `POST /api/auth/login|logout`, `GET /api/auth/me`, `GET /api/health`.
- VPS: `GET/POST /api/vps`, `GET/PATCH/DELETE /api/vps/:id`, `POST :id/provision-key|verify-key|install-agent|uninstall-agent|upgrade-agent|restart-agent|rotate-agent`, `GET :id/jobs|metrics|audit`, `GET :id/monitoring/stream`, `POST :id/ssh/host-key/scan|trust`, `DELETE :id/ssh/host-key/trust`.
- Agent: `POST /api/agent/metrics`, `POST /api/agent/commands/claim|result`, `POST /api/agent/docker-management/:vpsId/:operationId/claim|result`, `POST /api/agent/logs/claim`, `POST /api/agent/logs/:subscriptionId/chunks|result`.
- Docker dashboard: `GET /api/vps/:id/docker/history|containers/current|events|storage|rollups|alerts`, `POST alerts/:alertId/acknowledge`, `GET /api/vps/:id/docker/management/capability`, `POST/GET actions`, `GET logs/stream`.
- Monitoring SSE: `GET /api/monitoring/stream`, `GET /api/monitoring/stream/:vpsId`.

## 3. Frontend

`packages/web` is a Vite React app using shadcn-style primitives + Tailwind tokens.

- `src/App.tsx`: public routes `/`, `/pricing`, `/enterprise`, `/security`; everything else goes into `DashboardApp` (login gate in local mode).
- Dashboard list `/vps` + create `/vps/new`; per-VPS workspace (`VpsWorkspaceLayout` plus Overview/Metrics/Jobs/Docker/Container/Terminal/Audit/Settings pages).
- `DashboardContext` holds overview/servers/jobs/metrics/audit + Docker metrics; `VpsWorkspaceContext` holds per-VPS state.
- `lib/live-api.ts`: `subscribeMonitoring` reads the SSE envelope with `schemaVersion: 1`, EventSource reconnect, no `Last-Event-ID` replay; REST refetch after invalidation.
- The Docker detail page (`/vps/:vpsId/docker`) is the existing route, shows retained-vs-total clearly and links from the panel; do not create a second competing Docker route.
- Public pages do not link the dashboard and do not bypass the login gate.

## 4. Storage: JSON and PostgreSQL

Selected via `STORAGE_DRIVER` (`json` default for local/demo dev, `postgres` for production). `createRepositories` (`packages/api/src/persistence/repositories/create-repositories.ts`) returns the same `RepositorySet` for both drivers: `vps`, `audit`, `jobs`, `metrics`, `agent`, `sessions`, `adminCredential`, `hostKeyPins`, `dockerMonitoring`, `dockerManagement`, `localUpgrades` (+ `pool` in Postgres).

JSON mode (single-process, atomic file replace):

| File | Contents |
| --- | --- |
| `data/vps.json` | VPS metadata (`kind` default `remote`, `managedBy` default `user`, two Docker flags default `false`) |
| `data/agents.json` | Credential hash + agent state (latest Docker is a compatible projection, v2 source of truth lives in docker-monitoring) |
| `data/metrics.json` | Host metric samples |
| `data/jobs.json` / `data/audit.json` | Jobs + audits (metadata redacts secrets before persist) |
| `data/sessions.json` / `data/admin-credential.json` | Cookie sessions + admin credential |
| `data/host-key-pins.json` | Trusted SSH pins (`vpsId`, `host`, `port`, `fingerprint`, `keyType`, `trustedAt`) |
| `data/docker-monitoring.json` | Latest + history/events/storage/alerts v2 (`dockerJsonMaxBytes` limit 32 MiB, maintenance rewrite 8 MiB; when full, new history/event writes are rejected but latest still updates) |
| `data/docker-management.json` | Bounded management operation state (TTL 5 minutes) |

Key material lives under `private/` (e.g. `private/keys/`), with restrictive file modes, never served statically.

PostgreSQL mode:

- `DATABASE_URL` is required when `STORAGE_DRIVER=postgres`; pool `DB_POOL_MAX` (default `10`), optional `DB_SSL`.
- Tables `vps`, agent credential/state, jobs, audit, `metric_samples` + `metric_latest`, `ssh_host_key_pins` (upsert by `vps_id`), `agent_docker_metrics` (latest one row/VPS, upsert keeps the newest `collected_at`), Phase 1 Docker tables (history/samples/events/storage/alerts/watermark) are plain Postgres tables, hypertable not required.
- Docker v2 ingest is one atomic unit: a single Postgres transaction commits latest + samples + events + storage + alert transitions + event watermark; JSON commits a single atomic mutation. Never edit old migrations (e.g. `009_docker_metrics.sql` immutable); new changes use the next numbered migration.
- Compose runs a one-shot `migrate` service for core migrations before the API starts (`depends_on: migrate: service_completed_successfully`). The optional Timescale migration (`--include-optional`, `create_hypertable('metric_samples', 'effective_at')`) runs only when the DB user has extension rights; plain PostgreSQL remains fully supported. CI verifies both `timescale/timescaledb:2.17.2-pg16` and `postgres:16`.
- Never store raw agent tokens; only SHA-256 hashes. `metric_samples.effective_at = receivedAt ?? collectedAt`; `metric_latest.sample_id` is best-effort metadata. No mandatory Redis/Prometheus/event broker.

Default retention/maintenance policy (all configurable within validation ceilings): raw host/container Docker 7 days, hourly rollups 30 days, Docker events 14 days + per-VPS cap, resolved alerts 30 days, latest one row/VPS; JSON maintenance rewrite max 8 MiB or 2s per pass, Postgres max 5000 rows or 2s, max 500 raw/VPS/pass, resume by keyset.

## 5. Host metrics flow

```mermaid
flowchart TB
  Collect["Agent Collector<br/>procfs: stat/meminfo/statfs/loadavg/net-dev/uptime"] --> Push["push.Client<br/>retry backoff + jitter"]
  Push -->|POST /api/agent/metrics<br/>Authorization: Bearer vma_*| Ingest["AgentController.ingestMetrics<br/>verify token → bind vpsId"]
  Ingest --> Validate["Zod strict<br/>Docker schema v1/v2 + timestamp window"]
  Validate --> Repo["Agent/Metric/DockerMonitoring repo<br/>JSON atomic or Postgres txn"]
  Repo --> SSE["MonitoringService<br/>snapshot + metrics.updated<br/>envelope v1, poll 5s"]
  SSE --> UI["DashboardContext<br/>Overview/Servers/Metrics/Docker panel"]
  Repo --> REST["GET /api/metrics<br/>GET /api/vps/:id/metrics<br/>GET /api/dashboard"]
```

- Agent (`cmd/vps-agent/main.go`, `internal/run/run.go`): `-config <path>` required; `-once` collects+pushes once; `-state` overrides state; `-host-only` (with `-once`) host metrics only; `-version` prints the `version+buildId` identity. Default state is at `~/.vps-manager-agent/state.json` (fallback `/var/lib/vps-manager-agent/state.json`).
- The collector owns no second metrics owner: the command worker and logs worker run on separate goroutines and never delay the collection loop.
- The server returns runtime config after each successful push (required `dockerMetricsEnabled` + optional `history/containerHistory/events/storage` capability); the agent learns the Docker flags from it. A wrong Docker v1/v2 branch getting `400` makes the push client retry once without Docker and disables Docker collection.
- Auth errors `401`/`403` and `400`/`404` are fatal, never retried; `409` is a CAS/identity conflict, the Runner handles the pending batch rather than blindly retrying. Tokens are not logged; `vpsId` is derived from the credential, never trusted from the payload.
- The browser receives `monitoring.snapshot` (overview + servers + jobs + metrics + audit + dockerMetrics) then periodic `metrics.updated`; Docker Phase 1 uses small invalidation + REST refetch instead of stuffing history into the snapshot. Gaps are `null`, never interpolated.

## 6. SSH and host-key trust flow

```mermaid
flowchart TB
  Create["POST /api/vps<br/>create record"] --> Prov["POST /api/vps/:id/provision-key<br/>password in body"]
  Prov --> Pin{"Pin present?<br/>DB vps_id → DB host:port → env vpsId → env host:port"}
  Pin -->|missing| Scan["ssh-keyscan -T 10 -p port target<br/>after host policy check"]
  Scan --> Err["409 SSH_HOST_KEY_TRUST_REQUIRED<br/>fingerprint + preferred keyType"]
  Err --> UI["Trust Host Key dialog<br/>compare provider console/out-of-band fingerprint;<br/>standalone ssh-keyscan is not enough"]
  UI -->|agree| Trust["POST .../ssh/host-key/trust<br/>backend rescans + matches"]
  Trust --> Prov2["Retry provision-key<br/>ssh2 + hostVerifier + pin"]
  Pin -->|present| Prov2
  Prov2 --> Verify["POST .../verify-key<br/>+ audit vps.key.*"]
```

- Demo mode throws before any real SSH provider call.
- `HostKeyPinService.scanHostKey`: async policy check + vetted address resolution first, scans exactly the vetted address (anti-DNS-rebinding TOCTOU), wraps IPv6 in `[]`, `ssh-keyscan -T 10` timeout + 15s kill switch, parses `host key-type base64`, SHA-256 fingerprint, dedupes, fail-closed when empty.
- `trustKey`: rescans, finds an exact fingerprint match in the current results, stores `keyType` from the scan (never trusts the client hint), `upsert`s by `vpsId`.
- `SshService`: resolves trusted fingerprints, builds a `hostVerifier` comparing pins (`vpsId` first, `host:port` after), constrains `serverHostKeyAlgorithms` to exactly the trusted key type so `ssh2` never negotiates an unpinned key type. Terminal requires `requireHostKeyPin` + vetted host.
- Changing `host`/`port` revokes the old trust. The provision password is not persisted/logged/returned; private keys live only in `private/keys/`.

## 7. Docker monitoring / management / logs flow

```mermaid
flowchart TB
  Socket["Docker Engine<br/>/var/run/docker.sock<br/>Linux-only"] --> AgDocker["Agent Docker collector<br/>5s budget, allowlist GET"]
  AgDocker -->|v1/v2 + snapshotId<br/>instance/containerKey<br/>watermark/batchId| Ingest["POST /api/agent/metrics<br/>validate + atomic ingest unit"]
  Ingest --> MonRepo[("DockerMonitoring repo<br/>latest + samples + events<br/>+ storage + alerts")]
  MonRepo --> MonREST["REST history/events<br/>alerts/storage/rollups<br/>keyset + 30 days"]
  MonRepo --> Inv["SSE invalidation<br/>docker.latest/events/alerts<br/>≤32 KiB"]
  UI2["Dashboard Docker page<br/>REST refetch"] <--> MonREST
  UI2 <--> Inv
  UIAct["POST management/actions<br/>confirm + idempotencyKey"] --> Queue[("DockerManagement repo<br/>TTL 5m")]
  AgCmd["Agent command worker<br/>claim → docker control → result"] <--> Queue
  Viewer["GET logs/stream<br/>?agentInstanceId&containerKey"] --> Broker[("DockerLogsService<br/>RAM-only, 4/VPS 32/instance")]
  AgLogs["Agent logs worker<br/>json + logs?tail=200&follow=1"] <--> Broker
```

- Only the agent dials the socket; the API/web never accept/mount/proxy/dial it. Docker collection has a global 5s budget, lists totals before the 20-cap, sequential stats, deterministic rotation, honest degrade when the budget is exhausted.
- Identity: `agentInstanceId` is 32 characters from a 256-bit HMAC installation key (root-owned `0600` file); `containerKey` is opaque and stable within one instance; the API trusts the instance as an authenticated claim binding `vpsId`, not the credential. Reset/reinstall is a recorded transition that orphans the old instance history/alerts instead of joining by name.
- Events use a fixed window `[since, until]` + durable watermark + edge digest + single pending batch + CAS `fromWatermark`; the API returns `committed/already_committed/replay_ignored`, and `409` conflicts never half-write.
- Management: capability `supported` only for non-system + `dockerManagementEnabled=true`; strict action `{action, target:{containerKey, agentInstanceId?}, confirmation:{confirmed:true}, idempotencyKey}`; the agent claims with a credential binding `vpsId` + `x-agent-instance` header, reports a bounded receipt, uncertain outcomes never replay.
- Logs: 1-1 viewer with subscription, fixed tail 200, one line 4 KiB, batch 100 lines/32 KiB, 1s heartbeat, claim+ready 30s, idle-live 10s, 2h lifetime, 15s revalidate, viewer keeps 2000 lines/1 MiB, reconnect is a new subscription. See full limits in [Usage](Usage).

## 8. Deployment and related processes

- `Dockerfile` builds the web into `public/`, compiles the API into `dist/`, runs non-root, exposes `3000`, health at `/api/health`. `docker-compose.yml` demo uses Postgres + migrate + `data`/`private` volumes; `down` keeps volumes, `down -v` removes them.
- The one-command installer (`scripts/install/install.sh`, defaults `/opt/vps-manager`, web `38280`, API `38281`) generates `.env` + web+API compose, pulls/starts, waits for health, sets the dashboard password, extracts the agent binary from the API container, bootstraps the credential, installs the systemd agent + `flexserverctl`. It does not promise a `:latest` image exists if CI only publishes `:sha` — check the tag before installing.
- Nginx/reverse proxy: `proxy_pass /api/` to the API, long WSS terminal timeout (~1h), SSE (~3h), CSP/`nosniff`/`Referrer-Policy`/`X-Frame-Options`/`Permissions-Policy` headers matching the backend.
- CI publishes images by commit digest, deploys by digest; the production gate for agent binary upgrades + staging fault-injection is unverified per current docs — do not treat it as proven.

## Sources

- [Repository](https://github.com/ArseneLupin0111/FlexServer)
- [Architecture](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/architecture.md)
- [Demo guide](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/demo.md)
- [Security model](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/security.md)
- [Docker monitoring plan](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/docker-monitoring-plan.md)
- [Postgres storage](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/postgres-timescale-storage.md)
- [App entry](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/app.ts)
- [Server entry](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/server.ts)
- [App module](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/app.module.ts)
- [App config](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/config/app-config.ts)
- [Repository wiring](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/persistence/repositories/create-repositories.ts)
- [VPS controller](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/vps/vps.controller.ts)
- [VPS service](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/vps/vps.service.ts)
- [Host key pin service](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/ssh/host-key-pin.service.ts)
- [SSH host policy](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/ssh/ssh-host-policy.ts)
- [Agent controller](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/agents/agent.controller.ts)
- [Monitoring service](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/monitoring/monitoring.service.ts)
- [Docker monitoring controller](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/docker/docker-monitoring.controller.ts)
- [Docker management service](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/docker/docker-management.service.ts)
- [Docker logs service](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/docker/docker-logs.service.ts)
- [Web App routes](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/web/src/App.tsx)
- [Agent entrypoint](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/agent/cmd/vps-agent/main.go)
- [Agent push client](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/agent/internal/push/client.go)
