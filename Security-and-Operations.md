# Security and Operations

[Home](Home) · [Installation](Installation) · [Configuration](Configuration) · [Usage](Usage) · [Architecture](Architecture) · [Troubleshooting](Troubleshooting)

This page compiles the security model, safety limits when running against real servers, and the operational procedures described in FlexServer's source code and documentation. It does not replace verification on your own system.

---

## 1. Safe configuration for production

### Separating Runtime modes (`APP_MODE`)
- **`APP_MODE=demo`**: For demonstrating features. The system generates telemetry and simulated state; all real SSH connections and the web terminal are disabled. Do not use demo mode to administer real servers.
- **`APP_MODE=local`**: For self-hosting and real servers. An administration password and a valid HttpOnly session cookie are required.

### Reverse proxy and external HTTPS setup
The API runs inside a container/internal environment (default port `3000`); the API port must not be exposed directly to the Internet.
- **TLS termination**: Always place a reverse proxy (nginx, Caddy, Cloudflare Tunnel, Nginx Proxy Manager) in front to terminate TLS.
- **Required environment variables when running HTTPS**:
  - `DASHBOARD_COOKIE_SECURE=true`: Required when the dashboard is served over HTTPS in `APP_MODE=local`. The system refuses to start if `DASHBOARD_PUBLIC_ORIGIN` uses `https://` while the cookie is insecure.
  - `DASHBOARD_COOKIE_SAME_SITE=lax` (or `strict`). If you choose `none`, `DASHBOARD_COOKIE_SECURE=true` is required.
  - `DASHBOARD_SESSION_SECRET`: Required, **at least 32 characters** of randomness; do not use a default string.
  - `DASHBOARD_PUBLIC_ORIGIN`: Declare the exact public origin (for example `https://dashboard.example.test`), with no subpath, query, or trailing slash.
  - `TRUST_PROXY_HOPS`: Set to `1` when behind a single reverse proxy tier so that rate limiting and audit records capture the real client IP rather than the internal proxy IP.

### HTTP hardening, CSP and rate limiting
- **Security headers**: The backend uses Helmet, removes `x-powered-by`, applies a strict Content Security Policy (`default-src 'self'`, `frame-ancestors 'none'`, with a Google Fonts exception for the frontend), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: DENY`.
- **Static assets**: Only files from the `public/` directory are served. Never statically expose the `data/`, `private/`, `packages/api/` or `packages/web/` directories.
- **Rate limiting**:
  - With `STORAGE_DRIVER=json`: A fixed-window counter is managed in the API process's RAM.
  - With `STORAGE_DRIVER=postgres`: The `rate_limit_buckets` table records counters atomically per IP across instances. When the storage layer fails, the limiter **fails closed** and returns HTTP 503 with a `requestId`.
  - Sensitive endpoints (`/api/vps/*`, `/api/agent/*`, login) have independent rate-limit counters. The agent metrics ingest path is granted a 5× multiplier over the normal quota.

---

## 2. SSH host key pinning policy

FlexServer enforces strict SSH server identity verification to counter Man-in-the-Middle (MitM) attacks.

```
Create a new VPS
   │
   ▼
Backend checks the Host Key Pin
   ├── Valid pin exists ───────────► Continue Provision Key
   └── No pin (Strict mode) ──► Returns HTTP 409 (SSH_HOST_KEY_TRUST_REQUIRED)
                                            │
                                            ▼
                                  Frontend opens the dialog
                                  "Trust SSH host key?"
                                            │
                                            ▼
                                  User confirmation
                                            │
                                            ▼
                                  POST /api/vps/:id/ssh/host-key/trust
                                  (Backend re-scans & stores the Pin)
                                            │
                                            ▼
                                  Perform Provision Key
```

### Pin policy and resolution order (`sshHostKeyPolicy`)
- The system default is `SSH_HOST_KEY_POLICY=strict`. Never lower it to `permissive` in production.
- Pin resolution priority:
  1. Database: By `vps_id` in the `ssh_host_key_pins` table.
  2. Database: By the `host:port` pair.
  3. Environment variable: `SSH_HOST_KEY_PINS['<vpsId>']`.
  4. Environment variable: `SSH_HOST_KEY_PINS['<host:port>']`.
- **Trusted key pinning procedure (TOFU)**:
  - When no pin exists, the API returns the structured error `SSH_HOST_KEY_TRUST_REQUIRED` (HTTP 409) containing the fingerprint and preferred key type (`ssh-ed25519` > `ecdsa` > `rsa`).
  - Compare the fingerprint against the VPS provider's console or a trusted out-of-band channel. `ssh-keyscan` results obtained over an untrusted network cannot authenticate themselves and carry MITM risk, so they must not be relied on alone.
  - When trust is confirmed (`POST /api/vps/:id/ssh/host-key/trust`), the backend re-scans the target server, compares the submitted fingerprint, and stores it in the database.
- **Blocking internal network access**:
  - The system automatically blocks any SSH destination pointing at `localhost`, link-local addresses, or cloud metadata (`169.254.0.0/16`, `fe80::/10`).
  - Private network ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`) are blocked by default unless `ALLOW_PRIVATE_NETWORK_TARGETS=true` is explicitly enabled in `APP_MODE=local`.
- **Key and secret management**:
  - VPS passwords are only accepted in the request body (`provision-key` required, `install-agent` optional) and processed in memory; they are never stored in the database, JSON files, cookies, or logs, nor returned via the API. See [Usage](Usage) for the key provisioning/installation flow.
  - SSH private keys (`id_ed25519`) are stored at `private/keys/<vpsId>/id_ed25519` with strict read permissions (`0600`) and are never sent back to the browser.

---

## 3. Docker permissions and real-time log constraints

FlexServer separates container monitoring from container control to minimize security risk.

### Immutable principles about the Docker socket
1. **The API and Dashboard never touch the Docker socket**: Never mount `/var/run/docker.sock` into either the NestJS API container or the Nginx web container.
2. **Only the Go Agent on the target server opens the socket**: The agent connects only to the local `/var/run/docker.sock` through a strict allowlist mechanism.

### The Docker group is equivalent to root
- When installing the host agent with the script, the agent **does not** have Docker socket access by default.
- The `--enable-docker-metrics-access` option adds `SupplementaryGroups=docker` to the agent's systemd unit.
- **Security warning**: Joining the `docker` group is equivalent to root privileges on the system (a process with Docker socket access can launch a privileged container to overwrite the host filesystem). Only enable this flag when you accept the risk and genuinely need to collect Docker metrics.

### Security constraints of real-time container logs
- **On-demand read (In-RAM, ephemeral)**:
  - The live log stream (`GET /api/vps/:id/docker/management/logs/stream`) exists only while a user is actively viewing it.
  - All log content travels over a dedicated SSE channel, held temporarily in RAM, and is **never written to the database, storage files, or the audit log table**.
- **Capacity and connection limits**:
  - A fixed tail of the last 200 lines (`tail=200`) is read when viewing opens; scrolling back through full history is not supported.
  - A maximum of 4 concurrent log streams per VPS and 32 streams per API instance.
  - Each log line is capped at 4 KiB UTF-8; each transported batch is capped at 100 lines and 32 KiB of JSON.
  - The browser buffer holds at most 2,000 lines or 1 MiB of text, automatically trimming old lines with a notice.
  - Viewing sessions have a hard maximum lifetime of 2 hours; if the connection is lost for 10 seconds the stream terminates itself (`stream_lost`).

---

## 4. Backup, volume and database notes

### The critical difference between `down` and `down -v`
When operating with Docker Compose:
- `docker compose down`: Stops and removes containers and the internal network; **data in the named volumes (`vps-manager-postgres`, `vps-manager-data`, `vps-manager-private`) is preserved**.
- `docker compose down -v`: **DELETES ALL NAMED VOLUMES AND THE DATABASE DATA**. Never use the `-v` flag when restarting a production service.

### Backup recommendations
Periodic backups should be established for:
1. The `private/keys/` directory: Contains SSH private keys managed by the system. Losing this directory means losing SSH access to every provisioned VPS.
2. The PostgreSQL / TimescaleDB database: Back up the database with `pg_dump` before each update.
3. The `data/` directory (when running JSON storage): Back up the configuration files and VPS catalog.

### PostgreSQL and TimescaleDB administration
- Connection configuration:
  ```env
  STORAGE_DRIVER=postgres
  DATABASE_URL=postgres://vps_manager:<password>@postgres:5432/vps_manager
  DB_POOL_MAX=10
  DB_SSL=false
  ```
- **Password note**: `POSTGRES_PASSWORD` is only used by the PostgreSQL container the first time the volume is initialized. Changing the value in the `.env` file or GitHub Secret afterwards will not automatically change the password inside the database.
- **DB password rotation**:
  1. Log into the database and run: `ALTER USER vps_manager WITH PASSWORD 'new_password';`.
  2. Update `DATABASE_URL` and `POSTGRES_PASSWORD` in the server's `.env` configuration file.
  3. Restart the API service.
- **TimescaleDB is optional**: The system works well on plain PostgreSQL 16. The TimescaleDB extension is an optional optimization for the `metric_samples` table. If the DB account lacks permission to create extensions, just run the core migrations (`npm run migrate:db`) without the `--include-optional` flag.

---

## 5. Local Agent / Updater upgrade limits and procedures

The agent upgrade mechanism on the hosting server (host systemd agent) is designed around pull-only principles with an independent Ed25519 signature.

### Safety boundaries
- **Deploying API/Web does not upgrade the Agent automatically**: Updating the API container or web interface **never** changes or restarts the agent binary on the host. The API has no access to host systemd.
- **No background auto-update feature**: Upgrades only happen upon a request generated from the dashboard or a manual action by an administrator.

### Signing model and release verification
- Ed25519 key pair: The `AGENT_RELEASE_SIGNING_KEY` private key lives only in the protected CI/CD environment (`release` environment) and must never be committed to source code, images, or servers.
- The API and host updater are configured with the corresponding public key:
  - `AGENT_RELEASE_PUBLIC_KEY`: Ed25519 public key (base64 of exactly 32 raw bytes).
  - `AGENT_RELEASE_MANIFEST_URL`: Pointer URL for the stable channel version (HTTPS is required, restricted to allowed hosts: `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`).
  - **Fail-closed**: If only one of the two variables above is configured, the API refuses to start.
- The release manifest file clearly separates `component: "agent"` from `component: "updater"` artifacts. The updater only accepts instructions to swap in binaries whose signature has been verified; it does not accept arbitrary shell command execution.

### Safely switching the backend URL with `flexserverctl`
When changing the backend address the agent and updater connect to, do not re-run the install script; use the dedicated `flexserverctl` CLI tool:

```bash
# Check the URL first (does not change the system)
flexserverctl validate-url https://dashboard.example.test

# Test first with a dry-run
sudo flexserverctl set-backend https://dashboard.example.test --dry-run

# Perform the official URL switch
sudo flexserverctl set-backend https://dashboard.example.test
```

- **Safety mechanisms of `flexserverctl`**:
  - Checks connectivity to `<URL>/api/health` before writing config files.
  - Automatically creates a backup `<config>.flexserverctl.bak` (permissions `0600`).
  - Runs the agent process once (`-once -host-only`) in a temporary directory before activating.
  - On failure, it automatically restores the previous configuration and restarts the service.

### Runbook notes on the Production Gate
- The runbook records a backend URL switch confirmed via heartbeat; this is a statement from the documentation, not verification on your system.
- **Limits to note**: The production gate for automated migration of fully-formed binaries (binary-upgrade production gate) and the fault-injection scenarios for upgrades are still in staging; the current system does not yet commit to fully automatic self-recovery if a hardware or network issue occurs mid-way while writing the binary. Administrators should always verify the heartbeat and the new build ID in the dashboard before finalizing maintenance.

---

## References

- [System security model](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/security.md)
- [Agent operations and upgrade procedures](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/local-agent-upgrade-operations.md)
- [PostgreSQL and TimescaleDB storage](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/postgres-timescale-storage.md)
- [Docker Monitoring and Logs implementation plan](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/docker-monitoring-plan.md)
- [Web Terminal SSH security plan](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/web-terminal-implementation-plan.md)
- [CI/CD configuration and production deployment](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/ci-cd.md)
