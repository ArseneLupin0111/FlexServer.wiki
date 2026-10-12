# Usage

Daily operations guide: explore in demo mode, then switch to local mode to manage real VPS instances. Read [Installation](Installation), [Configuration](Configuration), and [Security and Operations](Security-and-Operations) before touching real infrastructure.

> Convention: `APP_MODE=demo` is simulated data, `APP_MODE=local` is real infrastructure. Switching modes does not migrate data and does not turn demo records into real VPS instances.

## 1. How demo and real VPS differ

### Demo: explore the UI, no real SSH

- Open `http://localhost:3000/vps`. No dashboard password, no SSH needed.
- The backend returns simulated servers, resource indicators, metric history, jobs, audits, and terminal output from fixtures.
- All real mutations are blocked. Real SSH and real network terminal are disabled.
- Docker monitoring needs a real agent snapshot; the preview on the landing page is only a static illustration.
- Realtime Docker logs in demo return `logsSupported: false` with an explicit reason, without faking the source.

Use demo to learn the `/vps` layout, Jobs, Metrics, Terminal, Audit, and Settings.

### Local: real VPS workflow

```text
Log in to the dashboard (HttpOnly cookie)
→ create the VPS record
→ Trust Host Key (backend rescans)
→ provision-key (password in body only)
→ create the agent token
→ agent pushes metrics / SSE updates
→ enable Docker monitoring / view logs / run management actions (if needed)
```

Local requires the admin password and session secret. See [Configuration](Configuration) to set `DASHBOARD_SESSION_SECRET` and [Security and Operations](Security-and-Operations) before exposing the dashboard publicly over HTTPS.

## 2. Adding a VPS and establishing SSH trust

### 2.1. Creating the record

Dashboard or API:

```http
POST /api/vps
```

The body follows `createVpsSchema` (strict, extra fields are rejected):

| Field | Constraints |
| --- | --- |
| `name` | required, 1–120 characters |
| `host` | required, 1–255 characters |
| `port` | 1–65535, default `22` |
| `username` | required, 1–64 characters |
| `displayName` | optional, 1–80 characters |
| `provider`, `tags` (max 20, each tag 1–40), `status` (`unknown`/`healthy`/`warning`/`unreachable`), `notes` (max 1000) | optional |
| `password` | the create schema allows an optional 1–4096 character field, but `create` neither stores nor uses it; the real password is only used at `provision-key` (required) and `install-agent` (optional) |

Example:

```json
{
  "name": "hetzner-01",
  "host": "203.0.113.20",
  "port": 22,
  "username": "root"
}
```

Related endpoints:

```http
GET /api/vps
GET /api/vps/:id
PATCH /api/vps/:id
DELETE /api/vps/:id
```

Note: records with `kind: "local"` or `managedBy: "system"` are system-managed hosts. For these hosts you may only patch the two Docker flags (`dockerMetricsEnabled`, `dockerManagementEnabled`), and at least one flag must be present. Do not use the manual SSH/agent endpoints for the local host.

Changing `host`/`port` revokes the old trust (`revokeTrust`) and requires trusting again.

### 2.2. SSH host key trust (default `strict`)

The default is `SSH_HOST_KEY_POLICY=strict`. When `provision-key` runs without an existing pin, the backend automatically scans the host key and returns a structured error with code `SSH_HOST_KEY_TRUST_REQUIRED` including `vpsId`, `host`, `port`, `fingerprint`, and `keyType`. The dashboard shows a "Trust SSH host key?" dialog so you can compare the fingerprint against the provider console or an already-trusted out-of-band fingerprint; a self-run `ssh-keyscan` result alone is not sufficient for verification because it can still be MITM'd.

Correct flow:

```http
POST /api/vps/:id/ssh/host-key/scan
POST /api/vps/:id/ssh/host-key/trust
DELETE /api/vps/:id/ssh/host-key/trust
```

Scan returns the list of scanned keys (key type, base64 key, `SHA256:...` fingerprint). Trust requires:

```json
{
  "fingerprint": "SHA256:...",
  "keyType": "ssh-ed25519"
}
```

The backend **rescans at trust time**, matches the submitted fingerprint against the current scan result, and only stores the pin on match. `keyType` is stored from the scan result (deciding which `ssh2` algorithm is allowed to negotiate), never trusting the client hint blindly. Never silently trust an unknown key.

Pin resolution order:

1. DB by `vps_id`
2. DB by `host:port`
3. Env `SSH_HOST_KEY_PINS[vpsId]`
4. Env `host:port`

Env pins are advanced backward-compatible configuration; DB pins are trusted by users through the UI. To revoke trust:

```http
DELETE /api/vps/:id/ssh/host-key/trust
```

→ returns `204` on success.

Implementation details: scanning uses `spawn('ssh-keyscan', ['-T', '10', '-p', port, target])`, checks the host policy before scanning (including anti-DNS-rebinding protection by scanning the vetted address), wraps IPv6 in square brackets, and is fail-closed when no key can be parsed. Key selection deterministically prefers `ed25519 → ecdsa → rsa`, independent of output order.

The host policy blocks metadata/link-local, localhost, and private networks, unless local mode explicitly allows them via `ALLOW_PRIVATE_NETWORK_TARGETS`. Terminal always requires a resolved pin (a missing vetted host or pin is a rejection).

### 2.3. Provisioning and verifying the key

The password is used in the `provision-key` body (required) and the `install-agent` body (optional). A `password` field in the VPS create payload, if sent, is neither stored nor effective; the update schema (`PATCH`) omits `password`. Never store it in `localStorage`/`sessionStorage`/IndexedDB/cookies/public assets/backend JSON files/logs/responses. Private keys live under `private/keys/`, are not shown on the dashboard, and are never returned via API.

```http
POST /api/vps/:id/provision-key
```

```json
{ "password": "one-time-password" }
```

The backend ensures a keypair exists for the VPS, pushes the public key to the server over pinned SSH, marks `markKeyProvisioned`, and records audit `vps.key.provision`. Failures record a `failure` audit and rethrow.

To re-check a provisioned key:

```http
POST /api/vps/:id/verify-key
```

→ `{ "data": { "ok": true } }`, with audit `vps.key.verify`.

If you hit connection problems, see [Troubleshooting](Troubleshooting).

## 3. Installing the metrics agent

The agent is a lightweight Go binary that runs on the VPS, collects periodically, and pushes back to the backend. Full collection needs Linux (other platforms return `ErrUnsupported` for procfs-based collection).

### 3.1. Build

```bash
npm run build:agent
```

This command builds both `vps-agent` and `vps-updater` for `linux/amd64`, placed at `packages/agent/dist/vps-agent-linux-amd64` (and `vps-updater-linux-amd64`). Manual build from the agent directory:

```bash
cd packages/agent
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o dist/vps-agent-linux-amd64 ./cmd/vps-agent
```

Requires Go 1.21+ per the agent README (the builder image uses a newer version; follow the README for manual builds).

### 3.2. Creating a token

Create the VPS record first, then generate a one-time-display token for that exact VPS:

```bash
npm run create-agent-token -- -- --vps-id <vps_id>
```

Example:

```bash
npm run create-agent-token -- -- --vps-id vps_123
```

The command prints JSON with `vpsId`, `credentialId`, a `token` of the form `vma_<credentialId>_<secret>`, and a `configExample` to copy. The raw token is printed only once; the server only stores the SHA-256 hash. For local testing, `backendUrl` may be `http://localhost:3000`.

### 3.3. Config file

Create a JSON file:

```json
{
  "backendUrl": "https://your-backend.example.com",
  "vpsId": "vps_123",
  "token": "vma_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "intervalSeconds": 15,
  "requestTimeoutSeconds": 10
}
```

| Field | Constraints (enforced by `config.go` source) |
| --- | --- |
| `backendUrl` | required absolute URL, scheme `http`/`https`. `http` only for loopback (`localhost`, `127.0.0.1`, `::1`); everything else must be `https` |
| `vpsId` | required, non-empty |
| `token` | required, non-empty, never logged |
| `intervalSeconds` | `>= 1` |
| `requestTimeoutSeconds` | `> 0` |
| `statePath` | optional, state file path |

`Config.String()` always redacts the token. `vma_...`-shaped strings in backend error bodies are also redacted. `401`/`403` and `400`/`404` errors are fatal, never retried. TLS never skips verification. `vpsId` is not sent in the push payload; the backend derives it from the token.

### 3.4. Running

One-shot trial run (test/debug):

```bash
vps-agent -config /path/to/config.json -once
```

Example with a just-built binary:

```bash
./vps-agent -config ./config.json -once
```

Continuous run:

```bash
vps-agent -config /path/to/config.json
```

The agent collects every `intervalSeconds`; failed pushes retry with exponential backoff + jitter. `SIGINT`/`SIGTERM` shut down gracefully. Show the version:

```bash
vps-agent -version
```

Advanced flags (read `main.go` before using them): `-state <path>` overrides the state file, `-host-only` (must be combined with `-once`) pushes only host metrics, skipping durable Docker state.

Manual end-to-end check:

1. Start the app.
2. Create a VPS, record the `id`.
3. Generate a token per section 3.2.
4. Save the `configExample` to a JSON file on the Linux VPS/VM.
5. Run one push with `-once`.
6. Check that the backend has a sample:

```bash
curl http://localhost:3000/api/metrics
```

7. Open the Metrics page; the SSE stream updates from metrics pushed by the agent.

Host collection includes: CPU (`/proc/stat`, % by delta), Memory (`/proc/meminfo`, % used), Disk (`statfs("/")`, % root), Load (`/proc/loadavg`, 1-minute load), Network Rx/Tx (`/proc/net/dev`, bytes/s, loopback excluded), Uptime (`/proc/uptime`, seconds).

### 3.5. Installing systemd on the local host

Installs the agent binary + config as a systemd service (needs root):

```bash
sudo ./scripts/install/install-local-agent.sh --binary /tmp/vps-agent --config /tmp/agent-config.json
```

Options (see `--help` as canonical):

```text
--binary <path>       Agent binary path (required)
--config <path>       JSON config file (required on install)
--service-name <name> Service name (default: vps-manager-agent)
--service-user <user> User running the service (default: vps-manager-agent)
--enable-docker-metrics-access  Add the docker group to the unit (see section 5)
--dry-run             Only print what would be done, write nothing
--uninstall           Stop, disable, and remove the agent
--install-cli         Also install flexserverctl (enabled by default)
--skip-cli            Do not install flexserverctl
--cli-source <path>   flexserverctl.py source
--cli-dest <path>     Where to install the CLI (default: /usr/local/bin/flexserverctl)
--help                Print help
```

The script installs the binary to `/usr/local/bin/vps-manager-agent` (`root:root 0755`), creates a shell-less system user/group, installs the config to `/etc/vps-manager-agent/config.json` (`root:vps-manager-agent 0640`), writes a hardened systemd unit, then `daemon-reload` + enable + start/restart. To remove:

```bash
sudo ./scripts/install/install-local-agent.sh --uninstall
```

Check status/logs:

```bash
sudo systemctl status vps-manager-agent
sudo journalctl -u vps-manager-agent -f
```

Installing the agent never installs/upgrades the updater. Upgrading the agent/updater binary is a manual manifest-signed process, see [Security and Operations](Security-and-Operations).

### 3.6. `flexserverctl` for changing the backend URL

CLI installed alongside the agent (`/usr/local/bin/flexserverctl`, needs `python3`):

```bash
flexserverctl help
flexserverctl validate-url https://api.example.com
flexserverctl validate-url https://api.example.com --updater
sudo flexserverctl set-backend https://api.example.com --dry-run
sudo flexserverctl set-backend https://api.example.com
flexserverctl set-backend https://api.example.com --mode user
```

- `validate-url` has no side effects (exit `0` valid, `1` invalid). `--updater` applies the `https`-only rule for `apiBase`.
- `set-backend` keeps the `vma_...` token, never prints the token, and never logs config contents. It probes `GET <url>/api/health` (`{"ok": true}`) before writing. `--mode auto` (default) picks `systemd` when running as root with a systemd agent, otherwise `user` when `~/.vps-manager-agent` exists.
- Systemd mode writes `backendUrl` in `/etc/vps-manager-agent/config.json` and `apiBase` in `/etc/vps-updater/config.json` (if the updater exists). User mode writes `~/.vps-manager-agent/config.json`.
- Do not reuse `install.sh --backend-url` to repoint an installed agent: that flag only sets the value for new configs, it does not edit existing configs.

### 3.7. Installing the agent remotely over SSH (dashboard)

```http
POST /api/vps/:id/install-agent
POST /api/vps/:id/uninstall-agent
POST /api/vps/:id/upgrade-agent
POST /api/vps/:id/restart-agent
POST /api/vps/:id/rotate-agent
```

`install-agent` accepts an optional `{ "password": "..." }`, returns `{ jobId, state }` immediately; the background job uses the provisioned SSH key to install, then revokes the credential and cleans up state on removal. `upgrade-agent`/`restart-agent` are lease/fenced jobs; dashboard refreshes must reuse the existing job instead of creating a new one.

## 4. Metrics, Jobs, Audit, and the realtime flow

The dashboard reads via REST + SSE. Dashboard endpoints (all behind session + origin guard):

```http
GET /api/health
GET /api/dashboard
GET /api/vps
GET /api/vps/:id/jobs
GET /api/vps/:id/metrics
GET /api/vps/:id/audit
GET /api/jobs
GET /api/metrics
GET /api/audit
GET /api/monitoring/stream
GET /api/monitoring/stream/:vpsId
GET /api/vps/:id/monitoring/stream
```

- `GET /api/health` keeps the `{ "ok": true }` contract (+ maintenance telemetry when present).
- `metrics.updated` / `monitoring.snapshot` are SSE envelopes with `schemaVersion: 1`. There is no `Last-Event-ID` replay; clients use EventSource reconnect + REST refetch.
- Metric gaps return `null`, never interpolated.
- Agent ingest goes through `POST /api/agent/metrics` (bearer token, credential bound by `vpsId`). The server returns runtime config (required `dockerMetricsEnabled` + optional Docker capabilities); the agent learns the Docker flags from the successful response. A wrong-version Docker branch getting `400` makes the agent retry once without Docker and disables Docker collection.
- Jobs/Audit/Metrics are JSON-backed primitives (MVP) with configurable history limits (`JOB_HISTORY_LIMIT`, `AUDIT_HISTORY_LIMIT`, `METRIC_WINDOW_LIMIT`).

## 5. Docker: monitoring, management actions, and logs

Three independent areas, do not confuse them:

| Area | Default | Requires |
| --- | --- | --- |
| Monitoring (read-only: inventory/metrics/events/alerts/storage) | `dockerMetricsEnabled=false` | Agent v2 + snapshot + socket permission on the host |
| Management actions (`start`/`stop`/`restart`) | `dockerManagementEnabled=false` | Agent with command worker + target discovery + confirm |
| Realtime read-only logs | No new toggle; allowed for non-system VPS in local mode | Viewer opens a subscription + agent claims + target in current inventory |

Enable/disable on a VPS:

```http
PATCH /api/vps/:id
```

```json
{ "dockerMetricsEnabled": true }
```

```json
{ "dockerManagementEnabled": true }
```

Disabling monitoring (`true → false`) cleans monitoring history per the `monitoring_disabled` policy; disabling management does not stop currently allowed read-only log streams and does not allow further actions.

### 5.1. Read-only monitoring

Only the Go agent may open `/var/run/docker.sock`. The NestJS API and web never accept/mount/proxy/dial the socket. The agent only calls a fixed GET allowlist: `/version`, `/containers/json?all=1&size=false`, `/containers/{id}/stats?stream=false`, `/events` with bounded filters/time, `/system/df` (and exactly the two log paths when a viewer exists, see 5.3). There is no generic request helper taking a path from the API/UI.

Never collect/persist: env, arbitrary labels, mount source/dest/contents, command/entrypoint/args, secrets, Docker configs/secrets, inspect payloads. Only keep: opaque public IDs, bounded display names, bounded image refs, bounded state/status, creation time, derivable health, numeric resource counters.

- `containerTotal`/`containerRunning` are the authoritative totals from `/containers/json`; `containers` is only a subset of at most 20 samples (deterministic rotation, preferring running/unhealthy/state-changed). UI/API must not present the subset as the full inventory.
- The storage overview is a sanitized aggregate with `GET /system/df` semantics (totals + reclaimable/active for images/containers/volumes/build cache), no object/volume/mount/layer/cache record names.
- Operational events are stored in a separate bounded repository/table, not as `AuditEvent`, not written to `data/audit.json`/audit table. Low-volume user alert acks may produce audits; daemon events do not.
- Bounded queries, keyset pagination, max 30 days:

```http
GET /api/vps/:id/docker/history
GET /api/vps/:id/docker/instances/:agentInstanceId/containers/:containerKey/history
GET /api/vps/:id/docker/containers/current
GET /api/vps/:id/docker/events
GET /api/vps/:id/docker/storage
GET /api/vps/:id/docker/rollups
GET /api/vps/:id/docker/alerts
POST /api/vps/:id/docker/alerts/:alertId/acknowledge
```

Defaults/maxima: history `100`/`500`, events `50`/`200`, alerts `50`/`200`. Docker SSE is small invalidation (`docker.latest.updated`, `docker.events.available`, `docker.alerts.updated`), at most one type per VPS per 5s tick, max 32 KiB per frame; overflow is `refresh_required` then REST refetch.

If an old agent only sends schema v1, the API reports capability instead of inventing container-history identity.

### 5.2. Management actions (with confirm)

Check capability:

```http
GET /api/vps/:id/docker/management/capability
```

→ `{ supported, reason, actions: ["start","stop","restart"], logsSupported, maxLogLines: 200, targets }`. `supported` is only `true` for non-system VPS with `dockerManagementEnabled === true`. System VPS is always `false`.

Create an action (dashboard must confirm):

```http
POST /api/vps/:id/docker/management/actions
```

```json
{
  "action": "restart",
  "target": { "containerKey": "<opaque-32>", "agentInstanceId": "<opaque-32>" },
  "confirmation": { "confirmed": true },
  "idempotencyKey": "<opaque-max-64>"
}
```

`action` is only `start`/`stop`/`restart`. `containerKey` is an opaque ID stable within one `agentInstanceId`, never exposing the raw Docker ID. `idempotencyKey` matches regex `[A-Za-z0-9._~-]+`. To follow up:

```http
GET /api/vps/:id/docker/management/actions/:operationId
```

The agent picks up work via the authenticated command queue (`POST /api/agent/commands/claim`, `POST /api/agent/commands/result`, and `POST /api/agent/docker-management/:vpsId/:operationId/claim|result` with credential bound to the correct `vpsId` + `x-agent-instance` header). The worker claims independently of the metrics loop so slow commands never block collection. Results are bounded `ok`/`exitCode`/`message`; uncertain outcomes are reported without replaying the mutation. The API stores bounded operation state in JSON/Postgres, TTL 5 minutes, and never opens the Docker socket.

Deploy an agent build with a command worker before enabling management for a VPS. Management capability/target discovery still exists when monitoring is off; monitoring data remains controlled by `dockerMetricsEnabled`.

### 5.3. Realtime logs (ephemeral, never persisted)

Logs are a narrow read-content exception: only when a viewer exists, only in RAM, never written to jobs/audit/storage/monitoring/monitoring SSE/`data/`/Postgres.

Open a stream (both queries are REQUIRED, no `tail`/`cursor`/`follow`; fixed tail 200):

```http
GET /api/vps/:id/docker/management/logs/stream?agentInstanceId=<id>&containerKey=<key>
```

Each valid connection creates one ephemeral in-RAM subscription; that connection is the sole viewer. Pre-SSE-header policy check: dashboard session + origin, VPS exists, `logsSupported` (non-system VPS in local mode), target in current inventory (`listCurrentContainers`) with the exact `agentInstanceId`/`containerKey` pair. Policy errors return plain JSON, not SSE.

Locked limits on both sides (API + agent, fail-closed, unknown keys rejected):

- Max 4 streams/VPS, 32 streams/API instance.
- One subscription = exactly one Docker request: `GET /containers/{id}/json` (reads `Config.Tty`, max 256 KiB) then one `GET /containers/{id}/logs?stdout=1&stderr=1&tail=200&timestamps=1&follow=1`. No snapshot-then-follow, no self-reconnect of the source within one subscription.
- One line max 4 KiB UTF-8 (cut at rune boundary, reports `truncated=true` once). One batch max 100 lines and 32 KiB serialized JSON. Sequence starts at 1, increments per batch/heartbeat; `lines: []` is a per-second heartbeat so silent containers still prove liveness.
- Agent side: max 4 concurrent follow sources, claim every second while slots remain, one in-flight upload so batches do not reorder, 4-batch queue, when full fail the stream (`stream_lost`) instead of buffering unboundedly or dropping silently.
- Browser side: keep at most 2000 lines or 1 MiB text, drop oldest with notice, batch renders at most 1/100ms.
- Claim + `ready` must arrive within 30s after the viewer opens, else `agent_unavailable`. Once live, 10s without batch/heartbeat is `stream_lost`. Hard lifetime 2h (`expired`); reconnect is a new subscription, Docker re-serves the newest 200 lines, the gap in between is intentionally not replayed to avoid implicit duplicate/backfill. Revalidate policy/session every 15s; expired session is `session_expired`; `res.write()` false is `slow_consumer`.
- Browser SSE: `docker.logs.state` (`waiting`/`live`), `docker.logs.lines` (`stdout`/`stderr`/`combined`, only TTY is `combined`), `docker.logs.closed` (`completed`/`failed`/`expired` + `errorCode`). Browser EventSource does not auto-reconnect; `onerror` closes immediately, shows a reconnect button.
- Only safe error codes: `container_not_found`, `target_mismatch`, `daemon_unreachable`, `logs_unavailable`, `invalid_docker_stream`, `agent_unavailable`, `stream_lost`, `slow_consumer`, `session_expired`. Daemon error bodies and log text never leak into errors/logs/metrics.

The agent reads logs only on Linux via the Unix socket `/var/run/docker.sock`; other platforms report explicit unsupported. Old agents that cannot claim → viewer reports `agent_unavailable` after 30s; new agents against an old API get `404` on the claim route and stop the logs worker until restart, without affecting the commands/metrics/monitoring workers.

### 5.4. Granting Docker socket access to the agent (opt-in)

By default the systemd host installer grants **no** Docker access, changes no socket permission, mounts no socket. Only enable when Docker metrics are needed:

```bash
sudo ./scripts/install/install-local-agent.sh --binary /tmp/vps-agent --config /tmp/agent-config.json --enable-docker-metrics-access
```

- Fail-closed if the host lacks the `docker` group.
- Only adds `SupplementaryGroups=docker` to the unit. Docker group membership is equivalent to root (with the socket you can run a privileged container reading the host filesystem). Only enable if you accept the risk.
- To revoke: reinstall without the flag, or:

```bash
sudo systemctl disable --now vps-manager-agent
sudo ./scripts/install/install-local-agent.sh --binary /tmp/vps-agent --config /tmp/agent-config.json
sudo systemctl daemon-reload
sudo systemctl restart vps-manager-agent
```

- Check: `getent group docker`, `systemctl cat vps-manager-agent` (by default no `SupplementaryGroups=docker`). You may leave Docker metrics off on the dashboard without granting socket access.

## 6. Web terminal (disabled by default)

`ENABLE_WEB_TERMINAL=false` by default. `true` is rejected unless `APP_MODE=local`, and when enabled it requires `DASHBOARD_PUBLIC_ORIGIN` as the canonical origin. The demo terminal is only canned read-only output: no input, no socket, no stored transcript, no path to `ssh2`. The real terminal is WebSocket `WSS /api/vps/:vpsId/terminal` (optional, needs local mode), always requiring a vetted host + host-key pin, with global/dashboard/VPS limits, open/idle/lifetime timeouts, revocation polling, heartbeat, and slow-consumer handling. Do not enable a public terminal without reading [Security and Operations](Security-and-Operations).

The public pages `/`, `/pricing` (Free 0 / Plus 3 / Pro 5 USD tiers are proposals, 2/5/15 server limits unenforced, no checkout), `/enterprise`, `/security` do not link the dashboard and do not bypass the login gate.

## Sources

- [Repository](https://github.com/ArseneLupin0111/FlexServer)
- [Agent README](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/agent/README.md)
- [Demo guide](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/demo.md)
- [Security model](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/security.md)
- [SSH host key trust plan](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/ssh-host-key-trust-plan.md)
- [Docker monitoring plan](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/docker-monitoring-plan.md)
- [Postgres storage](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/postgres-timescale-storage.md)
- [Local agent upgrade runbook](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/local-agent-upgrade-operations.md)
- [VPS controller](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/vps/vps.controller.ts)
- [VPS service](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/vps/vps.service.ts)
- [VPS schemas](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/vps/vps.schemas.ts)
- [Host key pin service](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/ssh/host-key-pin.service.ts)
- [Agent controller](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/agents/agent.controller.ts)
- [Docker management service](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/docker/docker-management.service.ts)
- [Docker management schemas](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/docker/docker-management.schemas.ts)
- [Docker logs service](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/docker/docker-logs.service.ts)
- [Docker monitoring controller](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/docker/docker-monitoring.controller.ts)
- [Monitoring controller](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/monitoring/monitoring.controller.ts)
- [Agent entrypoint](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/agent/cmd/vps-agent/main.go)
- [Agent config](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/agent/internal/config/config.go)
- [Agent push client](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/agent/internal/push/client.go)
- [Local agent installer](https://github.com/ArseneLupin0111/FlexServer/blob/main/scripts/install/install-local-agent.sh)
- [One-command installer](https://github.com/ArseneLupin0111/FlexServer/blob/main/scripts/install/install.sh)
- [flexserverctl](https://github.com/ArseneLupin0111/FlexServer/blob/main/scripts/install/flexserverctl.py)
- [Create agent token](https://github.com/ArseneLupin0111/FlexServer/blob/main/scripts/agent/create-agent-token.ts)
- [Build agent](https://github.com/ArseneLupin0111/FlexServer/blob/main/scripts/agent/build-agent.mjs)
- [Root scripts](https://github.com/ArseneLupin0111/FlexServer/blob/main/package.json)
