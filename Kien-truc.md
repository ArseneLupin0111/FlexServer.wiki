# Kiến trúc

FlexServer là monorepo npm workspaces: API NestJS (`packages/api`), dashboard React Vite (`packages/web`), Go host agent riêng (`packages/agent`). Trang này giải thích thành phần, luồng dữ liệu và lưu trữ ở mức cần để vận hành và debug. Hướng dẫn dùng hằng ngày ở [Sử dụng](Su-dung); cài đặt và biến môi trường ở [Cài đặt](Cai-dat) và [Cấu hình](Cau-hinh).

## 1. Tổng quan runtime

```mermaid
flowchart LR
  Browser["React dashboard<br/>packages/web"] <-->|REST + SSE + WSS| API["NestJS API<br/>packages/api<br/>Express + Helmet + rate-limit"]
  Agent["Go agent<br/>packages/agent<br/>Linux host"] -->|POST /api/agent/metrics<br/>bearer vma_*| API
  Agent -->|claim/result<br/>commands + logs| API
  API -->|ssh2 + ssh-keyscan| VPS["VPS remote<br/>SSH"]
  Agent -->|Unix socket<br/>allowlist GET| Docker["Docker Engine<br/>/var/run/docker.sock"]
  API --> Store[("JSON files data/<br/>hoặc PostgreSQL")]
```

- Backend khởi động từ `packages/api/src/server.ts`: đọc `PORT` (mặc định `3000`), gọi `createNestApp()`, `app.listen(port)`.
- `createNestApp` (`packages/api/src/app.ts`) tạo Express server, tắt `x-powered-by`, giữ query parser kiểu Express 4 (`extended`), trust proxy theo `TRUST_PROXY_HOPS`, gắn request-ID, Helmet (CSP `default-src 'self'`, `frame-ancestors 'none'`, kèm allow Google Fonts), rate-limit cho mutation + login (store in-memory khi JSON/demo, bảng `rate_limit_buckets` khi Postgres; lỗi store là fail-closed `503`), serve tĩnh từ `public/` (`index.html`), parser JSON `1mb`, filter lỗi chuẩn, rồi mount NestJS qua `ExpressAdapter`.
- SPA fallback chỉ cho đúng route client đã đăng ký: `/`, `/vps/*`, `/pricing`, `/enterprise`, `/security`. `data/`, `private/`, `packages/api/`, `packages/web/` không bao giờ serve tĩnh.
- `createAppModule` (`packages/api/src/app.module.ts`) wire controller/service bằng dependency injection, chọn repository theo `STORAGE_DRIVER`.
- WebSocket terminal gắn sau `nestApp.init()` (`attachTerminalWebSocket`), service quản session và closer riêng.

## 2. Backend modules

| Module | Mã nguồn | Trách nhiệm |
| --- | --- | --- |
| Config | `packages/api/src/config/app-config.ts` | Parse `APP_MODE`, terminal flags, private-network flags, thư mục storage, retention, SSH policy |
| VPS | `packages/api/src/vps/` | CRUD metadata VPS, provision/verify key, install/uninstall/upgrade/restart agent, rotate credential, SSH trust endpoints |
| SSH | `packages/api/src/ssh/` | `ssh2` wrapper + gate demo/host-policy, `ssh-keyscan` scan, pin resolve, verifier + ràng buộc thuật toán key |
| Agent ingest | `packages/api/src/agents/agent.controller.ts`, `agent.service.ts` | Verify bearer token, ingest `POST /api/agent/metrics`, hàng đợi lệnh, claim/result Docker management |
| Dashboard | `packages/api/src/dashboard/` | `GET /api/dashboard` overview (demo overview data + jobs/metrics/audit/terminal/settings) |
| Jobs / Metrics / Audit | `packages/api/src/jobs`, `metrics`, `audit` | Primitive vận hành, giới hạn lịch sử cấu hình được |
| Monitoring SSE | `packages/api/src/monitoring/` | Stream global `GET /api/monitoring/stream`, scoped `stream/:vpsId`, và `GET /api/vps/:id/monitoring/stream` |
| Docker monitoring | `packages/api/src/docker/docker-monitoring.*` | Latest + history/events/alerts/storage/rollups, ingest v2 atomic, retention/maintenance |
| Docker management | `packages/api/src/docker/docker-management.*` | Capability, actions `start/stop/restart` có confirm, claim/result cho agent |
| Docker logs | `packages/api/src/docker/docker-logs.*` | Broker ephemeral trong RAM, subscription/viewer 1-1, SSE riêng |
| Terminal | `packages/api/src/terminal/` | Session WebSocket, giới hạn global/dashboard/VPS, timeout, heartbeat, slow-consumer |
| Auth/session | `packages/api/src/auth/` | Login/logout/`me`, `DashboardSessionGuard`, `OriginGuard`, cookie HttpOnly |
| Local upgrade | `packages/api/src/local-upgrade/`, `release/` | Job upgrade agent local, manifest Ed25519, catalog release, credential scoped updater |
| Persistence | `packages/api/src/persistence/` | Interface repository + hai implementation JSON/Postgres, chọn qua `createRepositories` |

Route chính (xem controller để có prefix đủ):

- Dashboard/auth/health: `GET /api/dashboard`, `POST /api/auth/login|logout`, `GET /api/auth/me`, `GET /api/health`.
- VPS: `GET/POST /api/vps`, `GET/PATCH/DELETE /api/vps/:id`, `POST :id/provision-key|verify-key|install-agent|uninstall-agent|upgrade-agent|restart-agent|rotate-agent`, `GET :id/jobs|metrics|audit`, `GET :id/monitoring/stream`, `POST :id/ssh/host-key/scan|trust`, `DELETE :id/ssh/host-key/trust`.
- Agent: `POST /api/agent/metrics`, `POST /api/agent/commands/claim|result`, `POST /api/agent/docker-management/:vpsId/:operationId/claim|result`, `POST /api/agent/logs/claim`, `POST /api/agent/logs/:subscriptionId/chunks|result`.
- Docker dashboard: `GET /api/vps/:id/docker/history|containers/current|events|storage|rollups|alerts`, `POST alerts/:alertId/acknowledge`, `GET /api/vps/:id/docker/management/capability`, `POST/GET actions`, `GET logs/stream`.
- Monitoring SSE: `GET /api/monitoring/stream`, `GET /api/monitoring/stream/:vpsId`.

## 3. Frontend

`packages/web` là app Vite React, dùng primitive kiểu shadcn + token Tailwind.

- `src/App.tsx`: route public `/`, `/pricing`, `/enterprise`, `/security`; còn lại vào `DashboardApp` (gate login ở local mode).
- Dashboard list `/vps` + tạo `/vps/new`; workspace theo VPS (`VpsWorkspaceLayout` + các page Overview/Metrics/Jobs/Docker/Container/Terminal/Audit/Settings).
- `DashboardContext` giữ overview/servers/jobs/metrics/audit + Docker metrics; `VpsWorkspaceContext` giữ state theo VPS.
- `lib/live-api.ts`: `subscribeMonitoring` đọc envelope SSE `schemaVersion: 1`, EventSource reconnect, không có `Last-Event-ID` replay; refetch REST sau invalidation.
- Docker detail (`/vps/:vpsId/docker`) là route đã có, hiển thị retained-vs-total rõ ràng và link từ panel; không tạo route Docker cạnh tranh thứ hai.
- Trang public không link dashboard và không bypass gate đăng nhập.

## 4. Lưu trữ: JSON và PostgreSQL

Chọn qua `STORAGE_DRIVER` (`json` mặc định cho local/demo dev, `postgres` cho production). `createRepositories` (`packages/api/src/persistence/repositories/create-repositories.ts`) trả cùng một `RepositorySet` cho cả hai driver: `vps`, `audit`, `jobs`, `metrics`, `agent`, `sessions`, `adminCredential`, `hostKeyPins`, `dockerMonitoring`, `dockerManagement`, `localUpgrades` (+ `pool` khi Postgres).

JSON mode (single-process, atomic file replace):

| File | Nội dung |
| --- | --- |
| `data/vps.json` | Metadata VPS (`kind` mặc định `remote`, `managedBy` mặc định `user`, hai cờ Docker mặc định `false`) |
| `data/agents.json` | Credential hash + state agent (latest Docker là projection tương thích, v2 source of truth nằm ở docker-monitoring) |
| `data/metrics.json` | Sample host metrics |
| `data/jobs.json` / `data/audit.json` | Job + audit (metadata redact secret trước persist) |
| `data/sessions.json` / `data/admin-credential.json` | Session cookie + admin credential |
| `data/host-key-pins.json` | Pin SSH đã trust (`vpsId`, `host`, `port`, `fingerprint`, `keyType`, `trustedAt`) |
| `data/docker-monitoring.json` | Latest + history/events/storage/alerts v2 (giới hạn `dockerJsonMaxBytes` 32 MiB, rewrite bảo trì 8 MiB; đầy thì từ chối ghi history/event mới nhưng latest vẫn update) |
| `data/docker-management.json` | State operation quản lý bounded (TTL 5 phút) |

Key material nằm dưới `private/` (ví dụ `private/keys/`), mode file hạn chế, không serve tĩnh.

PostgreSQL mode:

- `DATABASE_URL` bắt buộc khi `STORAGE_DRIVER=postgres`; pool `DB_POOL_MAX` (mặc định `10`), `DB_SSL` tùy chọn.
- Bảng `vps`, credential/state agent, jobs, audit, `metric_samples` + `metric_latest`, `ssh_host_key_pins` (upsert theo `vps_id`), `agent_docker_metrics` (latest một dòng/VPS, upsert giữ `collected_at` mới nhất), các bảng Docker Phase 1 (history/samples/events/storage/alerts/watermark) là bảng Postgres thường, không bắt buộc hypertable.
- Docker v2 ingest là một unit nguyên tử: một transaction Postgres commit latest + samples + events + storage + alert transitions + event watermark; JSON commit một mutation atomic. Không sửa migration cũ (ví dụ `009_docker_metrics.sql` immutable); thay đổi mới dùng migration số tiếp theo.
- Compose chạy service `migrate` one-shot cho core migration trước khi API start (`depends_on: migrate: service_completed_successfully`). Migration Timescale tùy chọn (`--include-optional`, `create_hypertable('metric_samples', 'effective_at')`) chỉ khi DB user có quyền extension; plain PostgreSQL vẫn được hỗ trợ đầy đủ. CI verify cả `timescale/timescaledb:2.17.2-pg16` và `postgres:16`.
- Không bao giờ lưu raw agent token; chỉ hash SHA-256. `metric_samples.effective_at = receivedAt ?? collectedAt`; `metric_latest.sample_id` là metadata best-effort. Không có Redis/Prometheus/event broker bắt buộc.

Chính sách retention/bảo trì mặc định (đều cấu hình được trong trần validate): raw host/container Docker 7 ngày, rollup giờ 30 ngày, event Docker 14 ngày + cap/VPS, alert resolved 30 ngày, latest một dòng/VPS; JSON maintenance rewrite tối đa 8 MiB hoặc 2s mỗi pass, Postgres tối đa 5000 dòng hoặc 2s, tối đa 500 raw/VPS/pass, resume bằng keyset.

## 5. Luồng metrics host

```mermaid
flowchart TB
  Collect["Agent Collector<br/>procfs: stat/meminfo/statfs/loadavg/net-dev/uptime"] --> Push["push.Client<br/>retry backoff + jitter"]
  Push -->|POST /api/agent/metrics<br/>Authorization: Bearer vma_*| Ingest["AgentController.ingestMetrics<br/>verify token → bind vpsId"]
  Ingest --> Validate["Zod strict<br/>Docker schema v1/v2 + timestamp window"]
  Validate --> Repo["Agent/Metric/DockerMonitoring repo<br/>JSON atomic hoặc Postgres txn"]
  Repo --> SSE["MonitoringService<br/>snapshot + metrics.updated<br/>envelope v1, poll 5s"]
  SSE --> UI["DashboardContext<br/>Overview/Servers/Metrics/Docker panel"]
  Repo --> REST["GET /api/metrics<br/>GET /api/vps/:id/metrics<br/>GET /api/dashboard"]
```

- Agent (`cmd/vps-agent/main.go`, `internal/run/run.go`): `-config <path>` bắt buộc; `-once` thu+push một lần; `-state` ghi đè state; `-host-only` (kèm `-once`) chỉ host metrics; `-version` in identity `version+buildId`. Mặc định state ở `~/.vps-manager-agent/state.json` (fallback `/var/lib/vps-manager-agent/state.json`).
- Collector không owner metrics thứ hai: command worker và logs worker chạy goroutine riêng, không bao giờ delay vòng thu thập.
- Server trả runtime config sau mỗi push thành công (`dockerMetricsEnabled` bắt buộc + capability `history/containerHistory/events/storage` tùy chọn); agent học cờ Docker từ đó. Nhánh Docker v1/v2 sai nhận `400` thì push client retry một lần không Docker và tắt thu Docker.
- Lỗi xác thực `401`/`403` và `400`/`404` là fatal, không retry; `409` là conflict CAS/identity, Runner xử pending-batch chứ không retry mù. Token không log; `vpsId` suy ra từ credential, không tin payload.
- Trình duyệt nhận `monitoring.snapshot` (overview + servers + jobs + metrics + audit + dockerMetrics) rồi `metrics.updated` định kỳ; Docker Phase 1 dùng invalidation nhỏ + REST refetch thay vì nhồi history vào snapshot. Khoảng trống là `null`, không nội suy.

## 6. Luồng SSH và host-key trust

```mermaid
flowchart TB
  Create["POST /api/vps<br/>tạo bản ghi"] --> Prov["POST /api/vps/:id/provision-key<br/>password trong body"]
  Prov --> Pin{"Pin đã có?<br/>DB vps_id → DB host:port → env vpsId → env host:port"}
  Pin -->|chưa| Scan["ssh-keyscan -T 10 -p port target<br/>sau check host policy"]
  Scan --> Err["409 SSH_HOST_KEY_TRUST_REQUIRED<br/>fingerprint + keyType ưu tiên"]
  Err --> UI["Dialog Trust Host Key<br/>đối chiếu console NCC/fingerprint out-of-band;<br/>ssh-keyscan riêng không đủ xác thực"]
  UI -->|đồng ý| Trust["POST .../ssh/host-key/trust<br/>backend quét lại + so khớp"]
  Trust --> Prov2["Retry provision-key<br/>ssh2 + hostVerifier + pin"]
  Pin -->|rồi| Prov2
  Prov2 --> Verify["POST .../verify-key<br/>+ audit vps.key.*"]
```

- Demo mode ném lỗi trước mọi call SSH provider thật.
- `HostKeyPinService.scanHostKey`: check policy bất đồng bộ + resolve địa chỉ vetted trước, quét đúng địa chỉ vetted (chống DNS-rebinding TOCTOU), IPv6 bọc `[]`, timeout `ssh-keyscan -T 10` + kill switch 15s, parse `host key-type base64`, fingerprint SHA-256, dedupe, fail-closed khi rỗng.
- `trustKey`: quét lại, tìm fingerprint khớp tuyệt đối trong kết quả hiện tại, lưu `keyType` từ scan (không tin hint client), `upsert` theo `vpsId`.
- `SshService`: resolve fingerprints tin cậy, dựng `hostVerifier` so pin (`vpsId` trước, `host:port` sau), ràng buộc `serverHostKeyAlgorithms` theo đúng key type đã trust nên `ssh2` không bao giờ thương lượng key type chưa pin. Terminal bắt buộc `requireHostKeyPin` + vetted host.
- Đổi `host`/`port` thu hồi trust cũ. Mật khẩu provision không persist/log/trả về; private key chỉ ở `private/keys/`.

## 7. Luồng Docker monitoring / management / logs

```mermaid
flowchart TB
  Socket["Docker Engine<br/>/var/run/docker.sock<br/>Linux-only"] --> AgDocker["Agent Docker collector<br/>budget 5s, allowlist GET"]
  AgDocker -->|v1/v2 + snapshotId<br/>instance/containerKey<br/>watermark/batchId| Ingest["POST /api/agent/metrics<br/>validate + ingest unit atomic"]
  Ingest --> MonRepo[("DockerMonitoring repo<br/>latest + samples + events<br/>+ storage + alerts")]
  MonRepo --> MonREST["REST history/events<br/>alerts/storage/rollups<br/>keyset + 30 ngày"]
  MonRepo --> Inv["SSE invalidation<br/>docker.latest/events/alerts<br/>≤32 KiB"]
  UI2["Dashboard Docker page<br/>REST refetch"] <--> MonREST
  UI2 <--> Inv
  UIAct["POST management/actions<br/>confirm + idempotencyKey"] --> Queue[("DockerManagement repo<br/>TTL 5p")]
  AgCmd["Agent command worker<br/>claim → docker control → result"] <--> Queue
  Viewer["GET logs/stream<br/>?agentInstanceId&containerKey"] --> Broker[("DockerLogsService<br/>RAM-only, 4/VPS 32/instance")]
  AgLogs["Agent logs worker<br/>json + logs?tail=200&follow=1"] <--> Broker
```

- Chỉ agent dial socket; API/web không nhận/mount/proxy/dial. Thu thập Docker budget toàn cục 5s, list totals trước cap 20, stats tuần tự, rotate deterministic, degrade trung thực khi hết budget.
- Identity: `agentInstanceId` 32 ký tự từ HMAC installation key 256-bit (file root-owned `0600`); `containerKey` mờ ổn định trong một instance; API trust instance như claim đã xác thực bind `vpsId`, không phải credential. Reset/reinstall là transition có ghi nhận, orphan history/alert instance cũ thay vì join theo tên.
- Event dùng fixed window `[since, until]` + watermark durable + digest biên + batch pending duy nhất + CAS `fromWatermark`; API trả `committed/already_committed/replay_ignored`, conflict `409` không ghi nửa vời.
- Management: capability `supported` chỉ khi non-system + `dockerManagementEnabled=true`; action strict `{action, target:{containerKey, agentInstanceId?}, confirmation:{confirmed:true}, idempotencyKey}`; agent claim bằng credential bind `vpsId` + `x-agent-instance`, báo receipt bounded, uncertain không replay.
- Logs: viewer 1-1 với subscription, tail cố định 200, một dòng 4 KiB, batch 100 dòng/32 KiB, heartbeat 1s, claim+ready 30s, idle-live 10s, lifetime 2h, revalidate 15s, viewer giữ 2000 dòng/1 MiB, reconnect là subscription mới. Xem giới hạn đầy đủ ở [Sử dụng](Su-dung).

## 8. Triển khai và tiến trình liên quan

- `Dockerfile` build web vào `public/`, compile API vào `dist/`, chạy non-root, expose `3000`, health `/api/health`. `docker-compose.yml` demo dùng Postgres + migrate + volume `data`/`private`; `down` giữ volume, `down -v` xóa.
- Installer one-command (`scripts/install/install.sh`, mặc định `/opt/vps-manager`, web `38280`, API `38281`) sinh `.env` + compose web+API, pull/start, chờ health, đặt dashboard password, trích binary agent từ container API, bootstrap credential, cài systemd agent + `flexserverctl`. Không hứa image `:latest` tồn tại nếu CI chỉ publish `:sha` — kiểm tra tag trước khi cài.
- Nginx/reverse proxy: `proxy_pass /api/` tới API, WSS terminal timeout dài (~1h), SSE (~3h), header CSP/`nosniff`/`Referrer-Policy`/`X-Frame-Options`/`Permissions-Policy` khớp backend.
- CI publish image theo digest commit, deploy theo digest; production gate nâng cấp binary agent + fault-injection staging chưa verified theo tài liệu hiện tại — không xem là đã chứng minh.

## Nguồn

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
