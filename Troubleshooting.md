# Troubleshooting

[Home](Home) · [Installation](Installation) · [Configuration](Configuration) · [Usage](Usage) · [Architecture](Architecture) · [Security and Operations](Security-and-Operations)

This page lists errors described in the current source code and documentation and how to handle them safely. Error responses are designed to avoid sensitive details, but you should still review and redact tokens, passwords, private keys, and configuration file contents before sharing logs or reporting errors.

When you hit an HTTP error, record the `requestId`, status code, `code` field if present, and time of occurrence. That is enough to correlate with server-side logs.

---

## 1. API startup failures

The API validates configuration at startup and refuses to run when safety conditions are missing. Check the startup log before editing configuration files.

| Symptom | Likely cause to check | Remedy |
| --- | --- | --- |
| `DASHBOARD_SESSION_SECRET is required when APP_MODE=local` | Running `APP_MODE=local` without a dashboard session secret. | Set a random `DASHBOARD_SESSION_SECRET` at least 32 characters long. Do not use a sample string. |
| `must be at least 32 characters` | Secret is too short. | Generate a new secret long enough, then restart the API. |
| `ENABLE_WEB_TERMINAL requires APP_MODE=local` | Terminal enabled while in `demo`. | Keep `ENABLE_WEB_TERMINAL=false` in demo, or switch to local mode per [Installation](Installation). |
| `DASHBOARD_PUBLIC_ORIGIN is required when ENABLE_WEB_TERMINAL=true` | Terminal enabled without a public origin. | Set `DASHBOARD_PUBLIC_ORIGIN` as a canonical origin, for example `https://dashboard.example.test`, with no path, query, or trailing `/`. |
| `DASHBOARD_PUBLIC_ORIGIN must be a canonical origin` | Origin has the wrong format. | Fix it to scheme plus host and optional port, with no userinfo, path, or fragment. |
| `DASHBOARD_COOKIE_SAME_SITE=none requires DASHBOARD_COOKIE_SECURE=true` | `SameSite=None` cookie without Secure. | Set `DASHBOARD_COOKIE_SECURE=true` and serve over HTTPS. |
| `DASHBOARD_COOKIE_SECURE=true is required when DASHBOARD_PUBLIC_ORIGIN uses https://` | HTTPS dashboard with an insecure cookie in local mode. | Enable Secure cookies and run behind an HTTPS reverse proxy. See [Security and Operations](Security-and-Operations). |
| `SSH_HOST_KEY_PINS must be a valid JSON object` | SSH pin variable is not a JSON object. | Fix it to a JSON object, for example `{"host:22":"SHA256:..."}`. Each key value is a string or array of strings. |
| `DATABASE_URL is required when STORAGE_DRIVER=postgres` | Postgres selected without a connection URL. | Set a full `DATABASE_URL`, for example `postgres://vps_manager:...@postgres:5432/vps_manager`. |
| `release catalog is partially configured` | Only one of `AGENT_RELEASE_PUBLIC_KEY` and `AGENT_RELEASE_MANIFEST_URL` is set. | Set both together, or drop both to disable the catalog. The public key must be base64 of exactly 32 raw Ed25519 bytes. |
| `release URL host is not allowlisted` | Manifest/pointer URL uses a disallowed host. | Only use hard-coded hosts: `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`. |

Quick Compose configuration check before startup:

```bash
docker compose config --quiet
docker compose ps
docker compose logs --tail=100 api
```

---

## 2. Dashboard login and sessions

Local mode requires an HttpOnly session cookie obtained by logging in with the administrator password.

| Symptom | Likely cause to check | Remedy |
| --- | --- | --- |
| Cannot log in after changing `.env` | Secret or storage differs from when the password was set. | Set the password and run the API under the same configuration and storage. Dev: `npm run set-dashboard-password`. Built prod: `node dist/scripts/set-dashboard-password.js --stdin --skip-if-same`. |
| Cookie not stored over HTTPS | `DASHBOARD_COOKIE_SECURE=false` behind an HTTPS proxy, or `TRUST_PROXY_HOPS=0`. | Set `DASHBOARD_COOKIE_SECURE=true` and `TRUST_PROXY_HOPS=1` when behind one reverse proxy. |
| `401` calling the dashboard API | Missing or expired session cookie. | Log in again. Do not use an agent token as the dashboard cookie. |
| Unexpected session expiry | TTL expired or a recent password change revoked sessions. | Log in again. The default TTL is `DASHBOARD_SESSION_TTL_SECONDS=86400`; some production deployment templates use `28800`, so check your actual configured value. |
| `503` with `requestId` on login or mutation | Rate-limit store failure so the limiter fails closed. | Check the database when using Postgres, or restart the API process when using JSON. Do not spam login attempts. |

Do not store passwords in `localStorage`, `sessionStorage`, IndexedDB, or static files. Enter passwords only through the UI or via stdin piped into the password-setting script.

---

## 3. SSH, host policy, and host key trust

### 3.1. Demo and basic permissions

| Symptom | Implemented code | Remedy |
| --- | --- | --- |
| `Mutations are disabled in demo mode` | `DemoMutationBlockedError` | This is a simulated demo. Switch to local mode with separate storage for real operations. |
| `Real SSH is disabled in demo mode` | `DemoSshDisabledError` | Same cause as above. Do not try to force SSH in demo. |
| `VPS not found` with HTTP `404` | `VpsNotFoundError` | Double-check the VPS ID. Switching modes does not turn demo records into real VPSs. |

### 3.2. Host blocked by policy, HTTP `403`

The backend blocks before opening an SSH connection:

- Hostname `localhost`, IPv4 `127.0.0.0/8`, `0.0.0.0/8`, IPv6 loopback/unspecified.
- Metadata/link-local: `169.254.0.0/16`, `fe80::/10`.
- Private networks `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, ULA `fc00::/7`, unless local mode explicitly enables `ALLOW_PRIVATE_NETWORK_TARGETS=true`.
- Host formats containing `@`, `/`, `%`, brackets `[]`, or `host:port` style.
- DNS resolution failure, no records, or any resolved address falling into a blocked group.

Remedy:

1. Use a public IP or a hostname resolving to a public IP.
2. If the real VPS sits in a private network, enable `ALLOW_PRIVATE_NETWORK_TARGETS=true` only in `APP_MODE=local` and understand the SSRF risk.
3. Check the SSH port and DNS from the machine running the API, not just from your laptop.

### 3.3. Host key trust required, HTTP `409`

When in `strict` mode without a pin, `provision-key` returns:

```json
{
  "error": {
    "message": "SSH host key trust is required before provisioning",
    "error": "SSH_HOST_KEY_TRUST_REQUIRED",
    "vpsId": "vps_xxx",
    "host": "203.0.113.10",
    "port": 22,
    "fingerprint": "SHA256:...",
    "keyType": "ssh-ed25519"
  }
}
```

Correct remedy:

1. Compare the fingerprint against the VPS provider console or a trusted out-of-band channel. `ssh-keyscan` results obtained over an untrusted network cannot authenticate themselves and carry MITM risk, so do not rely on them alone for trust.
2. Call scan and trust:
   - `POST /api/vps/:id/ssh/host-key/scan`
   - `POST /api/vps/:id/ssh/host-key/trust` with the just-compared fingerprint.
   - The backend re-scans and stores only on match.
3. Retry `provision-key` (password required) or `install-agent` (password optional). The password is only processed in memory for that request and is never persisted.
4. If the real host key changes, revoke the old pin with `DELETE /api/vps/:id/ssh/host-key/trust` and repeat the procedure.

Pin precedence: DB by `vps_id`, DB by `host:port`, env by `vpsId`, env by `host:port`. DB pins also store the key type to constrain ssh2 algorithms; env-only pins still verify the fingerprint but do not constrain the algorithm.

### 3.4. Scan or provision failures, HTTP `502`

| Symptom | Implemented code | Remedy |
| --- | --- | --- |
| `SSH host key scan failed...` | `SshHostKeyScanFailedError` | Check the host, SSH port, firewall, and connectivity from the API. Scan uses `ssh-keyscan` with a 10-second timeout; the returned error is truncated with no raw output. |
| `SSH operation failed` | `SshOperationError` | Check the user, provisioned key, host policy, and server log with `requestId`. Do not send private keys or passwords when reporting errors. |

---

## 4. Agent metrics and Docker

### 4.1. Agent authentication, HTTP `401` and `409`

- Agent tokens look like `vma_<credentialId>_<secret>`, printed once when running the token creation script. The server stores only the SHA-256 hash; a lost secret cannot be recovered.
- A revoked token returns `401`. Use the credential revocation script with the correct scope; updater scope and agent scope are independent.
- A local updater credential cannot be used for metrics ingest and vice versa.
- `409` on duplicate agent install: `Agent install is already in progress for this VPS`. Wait for the current job to finish; do not create a new job.

Create a token for an existing VPS:

```bash
npm run create-agent-token -- -- --vps-id <vps_id>
```

Guard the token like a password, transfer it to the host over a secure channel, and place it in the agent configuration file with restrictive permissions.

### 4.2. No new metrics samples

Check in order:

1. Whether the agent heartbeat is fresh. A stale or `unknown` heartbeat does not prove the agent is running a current build.
2. Whether `dockerMetricsEnabled` is enabled for that VPS. When this flag is off, ingest skips the Docker branch.
3. Whether the source time is within the acceptance window. Docker timestamps outside `-10 minutes/+2 minutes` are rejected.
4. Whether the agent identity changed. A reset/reinstall creates a new `agentInstanceId`; old history is orphaned by instance, and old container alerts are resolved with an administrative reason rather than merged by name.
5. Payload too large: the JSON parser is limited to 1 MB and returns `400` with code `body_too_large` (by design, no generic 500 error is used for this case).
6. JSON mode hitting the `32 MiB` cap refuses new history writes but still updates the latest status.

### 4.3. Docker start/stop/restart operations

Default `dockerManagementEnabled=false`. Only three actions are allowed: `start`, `stop`, `restart` for the correct VPS, correct instance, and correct obfuscated container key.

| Symptom | Likely cause to check | Remedy |
| --- | --- | --- |
| `Docker management is disabled`, HTTP `403` | Flag not enabled for the VPS. | Enable `dockerManagementEnabled` for a non-system VPS in local mode, deploy an agent with a command worker, then retry. |
| `Docker management is unavailable` | System VPS (`managedBy: system`). | Docker management does not apply to system records. |
| `Confirmation expired`, HTTP `403` | `confirmedAt` skewed by more than 5 minutes. | Re-confirm the operation in the UI and send it immediately. |
| `Docker management operation conflict`, HTTP `409` | Operation claim/result conflict. | Read the operation status by ID; do not resend with a new idempotency key. |
| Agent claim returns `null` | Empty queue or policy disallows it. | This is intentional to avoid leaking policy state. Check capability, target, and agent version in the dashboard. |

The API never opens the Docker socket. Only the Linux agent is allowed to call the Docker Engine.

### 4.4. Real-time container logs

Logs are read-only while viewing, over dedicated SSE, never entering the database, monitoring, or audit. Fixed tail of 200 lines; reconnecting is a new subscription and re-reads the newest 200 lines.

| Safe code in `docker.logs.closed` | Operational meaning |
| --- | --- |
| `agent_unavailable` | After 30 seconds without a claim/`ready` from the agent. Check the Linux agent, Docker socket permissions, and the correct `agentInstanceId`/`containerKey`. |
| `stream_lost` | After going live, 10 seconds without a batch/heartbeat. Check the Docker daemon and the agent-to-API network. |
| `expired` | Hard 2-hour lifetime expired. Open a new subscription. |
| `session_expired` | Dashboard session expired or logged out. Log in again. |
| `slow_consumer` | Browser cannot keep up with SSE. Close extra tabs and reduce viewing streams. |
| `container_not_found`, `target_mismatch` | Target is no longer in the current inventory snapshot. Reload the target list. |
| `daemon_unreachable`, `logs_unavailable`, `invalid_docker_stream` | Daemon unreachable or Docker stream invalid. Check the Docker Engine on the host; do not forward daemon error bodies outward. |

Hard-coded limits: at most 4 streams per VPS, 32 streams per API instance; each line at most 4 KiB; each batch at most 100 lines and 32 KiB JSON; the viewer keeps at most 2,000 lines or 1 MiB before trimming old lines with a notice. Policy and session are rechecked every 15 seconds.

Common HTTP codes:

- `429 too_many_streams_for_vps`: more than 4 streams on the VPS.
- `404/410`: subscription does not exist or is already closed.
- `409 sequence_mismatch`: agent sent the wrong batch sequence; do not blindly retry the same batch.
- `400 body_too_large`: body chunks/result exceed 32 KiB.

Check host socket permissions when the agent reports Docker unsupported:

```bash
getent group docker
systemctl cat vps-manager-agent
```

The default unit does not contain `SupplementaryGroups=docker`. Add it only when accepting the Docker-group-equals-root risk.

---

## 5. Web terminal

The web terminal is off by default (`ENABLE_WEB_TERMINAL=false`). When enabled, it requires `APP_MODE=local`, a canonical `DASHBOARD_PUBLIC_ORIGIN`, a valid session cookie, an exact Origin match, a trusted host key pin, and an available managed key. The browser only sends `vpsId`, input, resize, and disconnect; host, port, user, and key are decided by the server.

| Terminal error code | Retryable | Remedy |
| --- | --- | --- |
| `TERMINAL_DISABLED` | No | Enable the terminal flag only after passing the staging gate. The safe default is off. |
| `SESSION_UNAUTHORIZED`, `SESSION_EXPIRED` | No | Log back into the dashboard. Session revocation closes the terminal with reason `session_expired`. |
| `VPS_NOT_FOUND`, `VPS_NOT_ELIGIBLE` | No | Verify the VPS exists and is eligible for the terminal. |
| `KEY_UNAVAILABLE` | No | Check the provisioned key and that the key file is still readable server-side. |
| `SSH_FAILURE` | Yes | Check SSH, host key pin, network, and server log. Do not send keystrokes or output when reporting errors. |
| `LIMIT_EXCEEDED` | Yes | Limits hit: global 10, per dashboard session 3, per VPS 2, pending 10. Close excess sessions. |
| `PROTOCOL_ERROR` | No | Client sent a malformed protocol frame. Reload the matching UI version. |
| `INTERNAL_ERROR` | Yes | Capture the `requestId`/timestamp and check the API log. |

Hard-coded session limits: 10-second open timeout, 15-minute idle timeout, 2-hour absolute lifetime, 5-second revocation poll, 30-second heartbeat, 1 MiB output buffer, 64 KiB input, 10-second slow-consumer timeout. Reconnects always create a new shell and never replay input. Terminal audit records only lifecycle metadata, never keystrokes, commands, output, or credentials.

For emergency blocking, set `ENABLE_WEB_TERMINAL=false` and restart the API to refuse new upgrades. The implementation docs also list staging steps such as WSS checks, Origin, session revocation, host-key mismatch, output-flood, and post-restart cleanup; do not treat the terminal as production-ready merely because the code exists.

---

## 6. Database, migration, and storage

### 6.1. Choosing the driver and migration

- `STORAGE_DRIVER=json` is the default for dev/demo. File writes use atomic replacement via a temporary file and private mode.
- `STORAGE_DRIVER=postgres` requires `DATABASE_URL`. Compose runs the `migrate` service once before the API; the API waits for migration to finish before starting.
- Run the core migration:

```bash
STORAGE_DRIVER=postgres DATABASE_URL=postgres://... npm run migrate:db
```

- Run the optional Timescale migration only when the DB user may create extensions:

```bash
STORAGE_DRIVER=postgres DATABASE_URL=postgres://... npm run migrate:db -- --include-optional
```

The optional command creates the `timescaledb` extension and the `metric_samples` hypertable. Without permission, the core migration still works on plain PostgreSQL 16; ask a DBA to run equivalent SQL or skip Timescale.

### 6.2. Common database errors

| Symptom | Remedy |
| --- | --- |
| API fails to start due to missing `DATABASE_URL` | Set the full URL in `.env` or the environment, keeping the password URL-safe. |
| `--include-optional` reports an extension permission error | Re-run the core migration without the flag; confirm Timescale is an optional optimization, not required. |
| Changed `POSTGRES_PASSWORD` but the API reports a wrong password | The container password is only used at first volume initialization. Run `ALTER USER vps_manager WITH PASSWORD '...';`, update the secret and `.env`, then redeploy in a maintenance window. |
| Duplicate `metric_samples` samples | Deduped by `(vps_id, collected_at, effective_at)`; this is intentional behavior, not data loss. |
| Stale `metric_latest.sample_id` after retention | This field is best-effort metadata, not a foreign key; `metric_latest` already stores a full copy of the newest values. |
| Suspected token leak in the DB | The design stores no raw agent tokens in Postgres, only hashes. Audit metadata is redacted before persistence. If a secret appears in logs/exports, revoke and rotate immediately. |

### 6.3. Volumes and backups

- `docker compose down` preserves named volumes. Only `docker compose down -v` deletes volumes and all data.
- Periodically back up `private/keys/`, the Postgres database, and the `data/` directory when using JSON.
- The server-side `.env` file contains secrets, has `600` permissions, and is loaded via `env_file`. Do not commit `.env` and do not paste it into public issues.

---

## 7. Agent/updater upgrades and `flexserverctl`

Deploying API/web does not upgrade the host agent. Binary upgrades are a separate pull-only flow with an Ed25519-signed manifest.

### Checks before creating an upgrade job

1. Compare the version/build ID and heartbeat staleness on the local VPS card against the target release. A stale or `unknown` heartbeat does not prove the agent is current.
2. Check updater status and compatibility before opening the confirmation dialog.
3. Confirm only one job. A dashboard refresh must reuse the existing job, not create a new job.
4. Success requires a fresh heartbeat carrying the correct target build ID, from the correct VPS after restart. `systemctl is-active` alone or a changed binary hash is not enough. Additionally check `vps-manager-agent -version`, the Docker source sequence, and at least two new chart samples.
5. On rollback, a fresh heartbeat carrying the old build ID is required. `rollback_unverified` status means the host is uncertain: stop creating new jobs, keep the backup and journal, and verify manually.

Host-side check commands, printing no credentials or config contents:

```bash
systemctl status vps-updater.service vps-updater-apply.path vps-manager-agent.service
journalctl -u vps-updater.service -u vps-updater-apply.service --since '30 minutes ago'
```

If the updater is not installed, follow the manual instructions using the signed manifest in a maintenance window: verify the signature and SHA-256 offline first, keep the old binary and config, restart the unit, confirm the fresh heartbeat, otherwise restore the old binary.

Verify the manifest offline:

```bash
node scripts/release/verify-manifest.mjs \
  --manifest /path/to/manifest.json \
  --pubkey-env AGENT_RELEASE_PUBLIC_KEY
```

Bootstrapping the updater requires a signed manifest and exactly one pubkey source, selecting the correct `component: "updater"` entry for the OS/arch, checking size, SHA-256, and the `<version>+<buildId>` identity before writing files or units:

```bash
sudo ./scripts/install/install-updater.sh \
  --binary ./vps-updater-linux-amd64 \
  --config ./updater-config.json \
  --manifest ./manifest.json \
  --pubkey-file /path/to/release-pub.b64
```

### Switching the backend with `flexserverctl`

Do not re-run `install.sh --backend-url` to change the backend URL for an installed agent; that flag only sets defaults for new configs. Use:

```bash
flexserverctl help
flexserverctl validate-url https://dashboard.example.test
sudo flexserverctl set-backend https://dashboard.example.test --dry-run
sudo flexserverctl set-backend https://dashboard.example.test
```

- `--dry-run` does not write files, does not stop/start services, prints `dry-run: no changes applied`, and exits 0.
- `validate-url` has no side effects. The `--updater` variant applies strict HTTPS rules to `apiBase`.
- The migration target must be HTTPS; an old loopback value is not a valid target. The CLI checks `GET <url>/api/health`, requiring HTTP 200 and `{"ok": true}` before writing.
- On failure, the config is restored byte-for-byte from `<config>.flexserverctl.bak`, and the old loop is restarted if it was running. A `restored` result means a successful rollback; `rollback-failed` needs manual intervention and keeping the `.bak` file.
- The CLI runs on Linux only. There are no `--yes` or `--force` flags.

---

## References

- [Security model](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/security.md)
- [Local agent upgrade runbook](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/local-agent-upgrade-operations.md)
- [Postgres/Timescale storage](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/postgres-timescale-storage.md)
- [CI/CD and deployment](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/ci-cd.md)
- [Docker monitoring and logs plan](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/docker-monitoring-plan.md)
- [Web Terminal plan](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/web-terminal-implementation-plan.md)
- [Application configuration](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/config/app-config.ts)
- [API error mapping](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/common/filters/api-exception.filter.ts)
- [SSH host policy](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/ssh/ssh-host-policy.ts)
- [Docker logs service](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/docker/docker-logs.service.ts)
