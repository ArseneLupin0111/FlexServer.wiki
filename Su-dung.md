# Sử dụng

Hướng dẫn vận hành hằng ngày: khám phá ở chế độ demo, sau đó chuyển sang local để quản lý VPS thật. Đọc kèm [Cài đặt](Cai-dat), [Cấu hình](Cau-hinh) và [Bảo mật và vận hành](Bao-mat-va-van-hanh) trước khi chạm vào hạ tầng thật.

> Quy ước: `APP_MODE=demo` là dữ liệu mô phỏng, `APP_MODE=local` là hạ tầng thật. Đổi mode không migrate dữ liệu và không biến bản ghi demo thành VPS thật.

## 1. Demo và VPS thật khác nhau thế nào

### Demo: khám phá UI, không SSH thật

- Mở `http://localhost:3000/vps`. Không cần mật khẩu dashboard, không cần SSH.
- Backend trả server, chỉ số tài nguyên, lịch sử metric, job, audit và output terminal mô phỏng từ fixture.
- Mọi mutation thật đều bị chặn. SSH thật và terminal mạng thật bị tắt.
- Docker monitoring cần snapshot agent thật; phần preview ở landing chỉ là minh họa tĩnh.
- Log Docker realtime ở demo trả `logsSupported: false` kèm lý do rõ ràng, không giả lập nguồn.

Dùng demo để học layout `/vps`, Jobs, Metrics, Terminal, Audit, Settings.

### Local: quy trình VPS thật

```text
Đăng nhập dashboard (cookie HttpOnly)
→ tạo bản ghi VPS
→ Trust Host Key (backend quét lại)
→ provision-key (mật khẩu chỉ trong body)
→ tạo token agent
→ agent push metrics / SSE cập nhật
→ bật Docker monitoring / xem logs / thao tác quản lý (nếu cần)
```

Local yêu cầu mật khẩu quản trị và session secret. Xem [Cấu hình](Cau-hinh) để đặt `DASHBOARD_SESSION_SECRET` và [Bảo mật và vận hành](Bao-mat-va-van-hanh) trước khi public dashboard qua HTTPS.

## 2. Thêm VPS và thiết lập SSH trust

### 2.1. Tạo bản ghi

Dashboard hoặc API:

```http
POST /api/vps
```

Body theo `createVpsSchema` (strict, thừa trường bị từ chối):

| Trường | Ràng buộc |
| --- | --- |
| `name` | bắt buộc, 1–120 ký tự |
| `host` | bắt buộc, 1–255 ký tự |
| `port` | 1–65535, mặc định `22` |
| `username` | bắt buộc, 1–64 ký tự |
| `displayName` | tùy chọn, 1–80 ký tự |
| `provider`, `tags` (tối đa 20, mỗi tag 1–40), `status` (`unknown`/`healthy`/`warning`/`unreachable`), `notes` (tối đa 1000) | tùy chọn |
| `password` | schema tạo cho phép trường tùy chọn 1–4096 ký tự, nhưng `create` không lưu/không dùng; mật khẩu thật sự chỉ dùng ở `provision-key` (bắt buộc) và `install-agent` (tùy chọn) |

Ví dụ:

```json
{
  "name": "hetzner-01",
  "host": "203.0.113.20",
  "port": 22,
  "username": "root"
}
```

Các endpoint liên quan:

```http
GET /api/vps
GET /api/vps/:id
PATCH /api/vps/:id
DELETE /api/vps/:id
```

Lưu ý: bản ghi `kind: "local"` hoặc `managedBy: "system"` là host do hệ thống quản lý. Với host này chỉ được patch hai cờ Docker (`dockerMetricsEnabled`, `dockerManagementEnabled`), ít nhất một cờ phải có mặt. Không dùng các endpoint SSH/agent thủ công cho host local.

Đổi `host`/`port` sẽ thu hồi trust cũ (`revokeTrust`), phải trust lại.

### 2.2. SSH host key trust (mặc định `strict`)

Mặc định `SSH_HOST_KEY_POLICY=strict`. Khi `provision-key` mà chưa có pin, backend tự quét host key và trả lỗi có cấu trúc mã `SSH_HOST_KEY_TRUST_REQUIRED` kèm `vpsId`, `host`, `port`, `fingerprint`, `keyType`. Dashboard hiển thị dialog “Trust SSH host key?” để bạn đối chiếu fingerprint với console nhà cung cấp hoặc fingerprint đáng tin có sẵn ngoài băng tần (out-of-band); riêng kết quả `ssh-keyscan` tự chạy không đủ để xác thực vì vẫn có thể bị MITM.

Luồng đúng:

```http
POST /api/vps/:id/ssh/host-key/scan
POST /api/vps/:id/ssh/host-key/trust
DELETE /api/vps/:id/ssh/host-key/trust
```

Scan trả về danh sách key quét được (loại key, khóa base64, fingerprint `SHA256:...`). Trust yêu cầu:

```json
{
  "fingerprint": "SHA256:...",
  "keyType": "ssh-ed25519"
}
```

Backend **quét lại tại thời điểm trust**, so khớp fingerprint gửi lên với kết quả quét hiện tại, khớp mới lưu pin. `keyType` lưu theo kết quả scan (quyết định thuật toán `ssh2` được phép thương lượng), không tin hint của client một cách mù quáng. Không bao giờ tự trust key lạ một cách im lặng.

Thứ tự phân giải pin:

1. DB theo `vps_id`
2. DB theo `host:port`
3. Env `SSH_HOST_KEY_PINS[vpsId]`
4. Env `host:port`

Pin env là cấu hình nâng cao tương thích ngược; pin DB do người dùng trust qua UI. Thu hồi trust:

```http
DELETE /api/vps/:id/ssh/host-key/trust
```

→ trả `204` khi thành công.

Chi tiết triển khai: quét dùng `spawn('ssh-keyscan', ['-T', '10', '-p', port, target])`, kiểm tra host policy trước khi quét (kể cả chống DNS-rebinding bằng cách quét địa chỉ đã kiểm duyệt), IPv6 bọc ngoặc vuông, fail-closed khi không parse được key. Ưu tiên chọn key `ed25519 → ecdsa → rsa` một cách deterministic, không phụ thuộc thứ tự output.

Chính sách host chặn metadata/link-local, localhost và mạng private, trừ khi local mode cho phép tường minh bằng `ALLOW_PRIVATE_NETWORK_TARGETS`. Terminal luôn yêu cầu pin đã resolve (thiếu vetted host hoặc pin là từ chối).

### 2.3. Provision và verify key

Mật khẩu được dùng ở body `provision-key` (bắt buộc) và body `install-agent` (tùy chọn). Trường `password` trong schema tạo VPS nếu gửi cũng không được lưu/không có tác dụng; schema cập nhật (`PATCH`) đã lược bỏ `password`. Không lưu ở `localStorage`/`sessionStorage`/IndexedDB/cookie/asset public/file JSON backend/log/response. Private key nằm dưới `private/keys/`, không hiển thị trên dashboard và không trả qua API.

```http
POST /api/vps/:id/provision-key
```

```json
{ "password": "mật-khẩu-dùng-một-lần" }
```

Backend đảm bảo có keypair cho VPS, đẩy public key lên server qua SSH đã pin, đánh dấu `markKeyProvisioned`, ghi audit `vps.key.provision`. Thất bại ghi audit `failure` và ném lỗi tiếp.

Kiểm tra lại key đã provision:

```http
POST /api/vps/:id/verify-key
```

→ `{ "data": { "ok": true } }`, kèm audit `vps.key.verify`.

Nếu gặp sự cố kết nối, xem [Xử lý sự cố](Xu-ly-su-co).

## 3. Cài agent thu metrics

Agent là binary Go nhẹ, chạy trên VPS, thu thập định kỳ và push về backend. Thu thập đầy đủ cần Linux (nền tảng khác trả `ErrUnsupported` cho phần thu thập qua procfs).

### 3.1. Build

```bash
npm run build:agent
```

Lệnh này build cả `vps-agent` và `vps-updater` cho `linux/amd64`, đặt tại `packages/agent/dist/vps-agent-linux-amd64` (và `vps-updater-linux-amd64`). Build thủ công từ thư mục agent:

```bash
cd packages/agent
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o dist/vps-agent-linux-amd64 ./cmd/vps-agent
```

Yêu cầu Go 1.21+ theo README agent (image builder dùng bản mới hơn; làm theo README khi build tay).

### 3.2. Tạo token

Tạo bản ghi VPS trước, rồi sinh token hiển thị một lần cho đúng VPS đó:

```bash
npm run create-agent-token -- -- --vps-id <vps_id>
```

Ví dụ:

```bash
npm run create-agent-token -- -- --vps-id vps_123
```

Lệnh in JSON gồm `vpsId`, `credentialId`, `token` dạng `vma_<credentialId>_<secret>` và `configExample` để copy. Raw token chỉ in một lần; server chỉ lưu hash SHA-256. Với test local, `backendUrl` có thể là `http://localhost:3000`.

### 3.3. File config

Tạo file JSON:

```json
{
  "backendUrl": "https://your-backend.example.com",
  "vpsId": "vps_123",
  "token": "vma_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "intervalSeconds": 15,
  "requestTimeoutSeconds": 10
}
```

| Trường | Ràng buộc (mã nguồn `config.go` enforce) |
| --- | --- |
| `backendUrl` | URL tuyệt đối bắt buộc, scheme `http`/`https`. `http` chỉ cho loopback (`localhost`, `127.0.0.1`, `::1`), còn lại phải `https` |
| `vpsId` | bắt buộc, non-empty |
| `token` | bắt buộc, non-empty, không bao giờ log |
| `intervalSeconds` | `>= 1` |
| `requestTimeoutSeconds` | `> 0` |
| `statePath` | tùy chọn, đường dẫn state file |

`Config.String()` luôn redact token. Chuỗi dạng `vma_...` trong body lỗi backend cũng bị redact. Lỗi `401`/`403` và `400`/`404` là fatal, không retry. TLS không bao giờ skip verify. `vpsId` không gửi trong payload push; backend suy ra từ token.

### 3.4. Chạy

Chạy thử một lần (test/debug):

```bash
vps-agent -config /path/to/config.json -once
```

Ví dụ binary vừa build:

```bash
./vps-agent -config ./config.json -once
```

Chạy liên tục:

```bash
vps-agent -config /path/to/config.json
```

Agent thu thập mỗi `intervalSeconds`, push lỗi thì retry với exponential backoff + jitter. `SIGINT`/`SIGTERM` shutdown graceful. Xem version:

```bash
vps-agent -version
```

Cờ nâng cao (đọc `main.go` trước khi dùng): `-state <path>` ghi đè state file, `-host-only` (bắt buộc kèm `-once`) chỉ push host metrics, bỏ qua Docker durable state.

Kiểm tra end-to-end thủ công:

1. Khởi động app.
2. Tạo VPS, ghi lại `id`.
3. Sinh token theo mục 3.2.
4. Lưu `configExample` ra file JSON trên VPS/VM Linux.
5. Chạy một push `-once`.
6. Kiểm tra backend có sample:

```bash
curl http://localhost:3000/api/metrics
```

7. Mở trang Metrics; luồng SSE cập nhật từ metrics do agent đẩy về.

Thu thập host gồm: CPU (`/proc/stat`, % theo delta), Memory (`/proc/meminfo`, % used), Disk (`statfs("/")`, % root), Load (`/proc/loadavg`, load 1 phút), Network Rx/Tx (`/proc/net/dev`, bytes/s, bỏ loopback), Uptime (`/proc/uptime`, giây).

### 3.5. Cài systemd trên host local

Cài agent binary + config thành service systemd (cần root):

```bash
sudo ./scripts/install/install-local-agent.sh --binary /tmp/vps-agent --config /tmp/agent-config.json
```

Tùy chọn (xem `--help` là chuẩn):

```text
--binary <path>       Đường dẫn binary agent (bắt buộc)
--config <path>       File config JSON (bắt buộc khi install)
--service-name <name> Tên service (mặc định: vps-manager-agent)
--service-user <user> User chạy service (mặc định: vps-manager-agent)
--enable-docker-metrics-access  Thêm group docker vào unit (xem mục 5)
--dry-run             Chỉ in việc sẽ làm, không ghi gì
--uninstall           Dừng, disable, xóa agent
--install-cli         Cài thêm flexserverctl (mặc định bật)
--skip-cli            Không cài flexserverctl
--cli-source <path>   Nguồn flexserverctl.py
--cli-dest <path>     Nơi cài CLI (mặc định: /usr/local/bin/flexserverctl)
--help                In trợ giúp
```

Script cài binary vào `/usr/local/bin/vps-manager-agent` (`root:root 0755`), tạo user/group hệ thống không shell, cài config vào `/etc/vps-manager-agent/config.json` (`root:vps-manager-agent 0640`), ghi unit systemd hardened, `daemon-reload` + enable + start/restart. Gỡ:

```bash
sudo ./scripts/install/install-local-agent.sh --uninstall
```

Xem trạng thái/log:

```bash
sudo systemctl status vps-manager-agent
sudo journalctl -u vps-manager-agent -f
```

Cài agent không bao giờ cài/upgrades updater. Nâng cấp binary agent/updater là quy trình thủ công có ký manifest, xem [Bảo mật và vận hành](Bao-mat-va-van-hanh).

### 3.6. `flexserverctl` đổi backend URL

CLI cài kèm agent (`/usr/local/bin/flexserverctl`, cần `python3`):

```bash
flexserverctl help
flexserverctl validate-url https://api.example.com
flexserverctl validate-url https://api.example.com --updater
sudo flexserverctl set-backend https://api.example.com --dry-run
sudo flexserverctl set-backend https://api.example.com
flexserverctl set-backend https://api.example.com --mode user
```

- `validate-url` không có side-effect (exit `0` hợp lệ, `1` không hợp lệ). `--updater` áp rule `https`-only cho `apiBase`.
- `set-backend` giữ nguyên token `vma_...`, không in token, không log nội dung config. Probe `GET <url>/api/health` (`{"ok": true}`) trước khi ghi. `--mode auto` (mặc định) chọn `systemd` khi chạy root có systemd agent, ngược lại `user` khi có `~/.vps-manager-agent`.
- Systemd mode ghi `backendUrl` trong `/etc/vps-manager-agent/config.json` và `apiBase` trong `/etc/vps-updater/config.json` (nếu updater tồn tại). User mode ghi `~/.vps-manager-agent/config.json`.
- Không dùng lại `install.sh --backend-url` để repoint agent đã cài: flag đó chỉ đặt giá trị cho config mới, không sửa config hiện có.

### 3.7. Cài agent remote qua SSH (dashboard)

```http
POST /api/vps/:id/install-agent
POST /api/vps/:id/uninstall-agent
POST /api/vps/:id/upgrade-agent
POST /api/vps/:id/restart-agent
POST /api/vps/:id/rotate-agent
```

`install-agent` nhận `{ "password": "..." }` tùy chọn, trả `{ jobId, state }` ngay; job nền dùng SSH key đã provision để cài, sau đó thu hồi credential và dọn state khi gỡ. `upgrade-agent`/`restart-agent` là job có lease/fencing, dashboard refresh phải tái dùng job hiện có thay vì tạo job mới.

## 4. Metrics, Jobs, Audit và luồng realtime

Dashboard đọc qua REST + SSE. Các endpoint dashboard (đều sau session + origin guard):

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

- `GET /api/health` giữ contract `{ "ok": true }` (+ telemetry bảo trì khi có).
- `metrics.updated` / `monitoring.snapshot` là envelope SSE `schemaVersion: 1`. Không có `Last-Event-ID` replay; client dùng EventSource reconnect + REST refetch.
- Khoảng trống metric trả `null`, không nội suy.
- Agent ingest qua `POST /api/agent/metrics` (bearer token, credential bind theo `vpsId`). Server trả runtime config (`dockerMetricsEnabled` bắt buộc + capability Docker tùy chọn); agent học cờ Docker từ response thành công. Nhánh Docker sai version nhận `400` thì agent retry một lần không Docker và tắt thu Docker.
- Jobs/Audit/Metrics là primitive JSON-backed (MVP) với giới hạn lịch sử cấu hình được (`JOB_HISTORY_LIMIT`, `AUDIT_HISTORY_LIMIT`, `METRIC_WINDOW_LIMIT`).

## 5. Docker: monitoring, thao tác quản lý và logs

Ba mảng độc lập, đừng nhầm:

| Mảng | Mặc định | Cần gì |
| --- | --- | --- |
| Monitoring (read-only: inventory/metrics/events/alerts/storage) | `dockerMetricsEnabled=false` | Agent v2 + snapshot + quyền socket trên host |
| Thao tác quản lý (`start`/`stop`/`restart`) | `dockerManagementEnabled=false` | Agent có command worker + target discovery + confirm |
| Logs realtime read-only | Không toggle mới; cho phép với VPS non-system ở local mode | Viewer mở subscription + agent claim + target thuộc inventory hiện tại |

Bật/tắt trên VPS:

```http
PATCH /api/vps/:id
```

```json
{ "dockerMetricsEnabled": true }
```

```json
{ "dockerManagementEnabled": true }
```

Tắt monitoring (`true → false`) dọn lịch sử monitoring theo policy `monitoring_disabled`; tắt management không tắt stream logs read-only đang được phép và không cho phép thêm action nào.

### 5.1. Monitoring read-only

Chỉ Go agent được mở `/var/run/docker.sock`. API NestJS và web không bao giờ nhận/mount/proxy/dial socket. Agent chỉ gọi allowlist GET cố định: `/version`, `/containers/json?all=1&size=false`, `/containers/{id}/stats?stream=false`, `/events` với filter/thời gian bounded, `/system/df` (và đúng hai path logs khi có viewer, xem 5.3). Không có helper request generic nhận path từ API/UI.

Không bao giờ thu/persist: env, label tùy ý, mount source/dest/nội dung, command/entrypoint/args, secret, Docker config/secret, payload inspect. Chỉ giữ: ID public mờ, tên hiển thị bounded, image ref bounded, state/status bounded, thời gian tạo, health suy ra được, counter tài nguyên số.

- `containerTotal`/`containerRunning` là tổng authoritative trên `/containers/json`; `containers` chỉ là subset tối đa 20 mẫu (xoay deterministic, ưu tiên running/unhealthy/đổi state). UI/API không được trình bày subset như toàn bộ inventory.
- Storage overview là aggregate sanitize theo ngữ nghĩa `GET /system/df` (tổng + reclaimable/active cho images/containers/volumes/build cache), không tên object/volume/mount/layer/cache record.
- Event vận hành lưu ở repository/table bounded riêng, không phải `AuditEvent`, không ghi vào `data/audit.json`/bảng audit. Ack alert của user có thể sinh audit low-volume; event daemon thì không.
- Query bounded, phân trang keyset, tối đa 30 ngày:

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

Mặc định/tối đa: history `100`/`500`, events `50`/`200`, alerts `50`/`200`. SSE Docker là invalidation nhỏ (`docker.latest.updated`, `docker.events.available`, `docker.alerts.updated`), tối đa một loại mỗi VPS mỗi tick 5s, frame tối đa 32 KiB; vượt là `refresh_required` rồi REST refetch.

Nếu agent cũ chỉ gửi schema v1, API báo capability thay vì bịa identity lịch sử container.

### 5.2. Thao tác quản lý (có confirm)

Kiểm tra capability:

```http
GET /api/vps/:id/docker/management/capability
```

→ `{ supported, reason, actions: ["start","stop","restart"], logsSupported, maxLogLines: 200, targets }`. `supported` chỉ `true` khi VPS non-system và `dockerManagementEnabled === true`. System VPS luôn `false`.

Tạo action (dashboard phải confirm):

```http
POST /api/vps/:id/docker/management/actions
```

```json
{
  "action": "restart",
  "target": { "containerKey": "<opaque-32>", "agentInstanceId": "<opaque-32>" },
  "confirmation": { "confirmed": true },
  "idempotencyKey": "<opaque-tối-đa-64>"
}
```

`action` chỉ `start`/`stop`/`restart`. `containerKey` là ID mờ ổn định trong một `agentInstanceId`, không lộ raw Docker ID. `idempotencyKey` khớp regex `[A-Za-z0-9._~-]+`. Theo dõi:

```http
GET /api/vps/:id/docker/management/actions/:operationId
```

Agent nhận việc qua hàng đợi lệnh có xác thực (`POST /api/agent/commands/claim`, `POST /api/agent/commands/result`, và `POST /api/agent/docker-management/:vpsId/:operationId/claim|result` với credential bind đúng `vpsId` + header `x-agent-instance`). Worker claim độc lập với vòng metrics nên lệnh chậm không chặn thu thập. Kết quả `ok`/`exitCode`/`message` bounded; outcome uncertain được báo mà không replay mutation. API lưu state operation bounded ở JSON/Postgres, TTL 5 phút, và không bao giờ mở Docker socket.

Triển khai agent có command worker trước khi bật management cho VPS. Management capability/target discovery vẫn có khi monitoring tắt; dữ liệu monitoring vẫn do `dockerMetricsEnabled` điều khiển.

### 5.3. Logs realtime (ephemeral, không persist)

Logs là ngoại lệ hẹp cho phép đọc nội dung: chỉ khi có viewer, chỉ trong RAM, không bao giờ ghi vào jobs/audit/storage/monitoring/SSE monitoring/`data/`/Postgres.

Mở stream (cả hai query đều BẮT BUỘC, không có `tail`/`cursor`/`follow`; tail cố định 200):

```http
GET /api/vps/:id/docker/management/logs/stream?agentInstanceId=<id>&containerKey=<key>
```

Mỗi kết nối hợp lệ tạo một subscription ephemeral trong RAM; chính kết nối đó là viewer duy nhất. Chính sách check trước khi ghi SSE header: session dashboard + origin, VPS tồn tại, `logsSupported` (VPS non-system ở local mode), target thuộc inventory hiện tại (`listCurrentContainers`) đúng cặp `agentInstanceId`/`containerKey`. Lỗi policy trả JSON thường, không phải SSE.

Giới hạn đã khóa hai phía (API + agent, fail-closed, key lạ bị từ chối):

- Tối đa 4 stream/VPS, 32 stream/instance API.
- Một subscription = đúng một request Docker: `GET /containers/{id}/json` (đọc `Config.Tty`, tối đa 256 KiB) rồi một `GET /containers/{id}/logs?stdout=1&stderr=1&tail=200&timestamps=1&follow=1`. Không snapshot-rồi-follow, không tự reconnect nguồn trong một subscription.
- Một dòng tối đa 4 KiB UTF-8 (cắt ở biên rune, báo `truncated=true` một lần). Một batch tối đa 100 dòng và 32 KiB JSON serialize. Sequence từ 1, tăng mỗi batch/heartbeat; `lines: []` là heartbeat mỗi giây để container im lặng vẫn chứng minh liveness.
- Phía agent: tối đa 4 nguồn follow đồng thời, claim mỗi giây khi còn slot, một upload in-flight để batch không reorder, hàng đợi 4 batch, đầy thì fail stream (`stream_lost`) chứ không buffer vô hạn hay drop im lặng.
- Phía browser: giữ tối đa 2000 dòng hoặc 1 MiB text, bỏ cũ nhất kèm notice, gom render tối đa 1 lần/100ms.
- Claim + `ready` phải tới trong 30s sau khi viewer mở, không thì `agent_unavailable`. Live rồi mà 10s không batch/heartbeat là `stream_lost`. Tuổi thọ cứng 2h (`expired`); reconnect là subscription mới, Docker phục vụ lại 200 dòng mới nhất, khoảng mất giữa chừng cố ý không replay để tránh duplicate/backfill ngầm. Revalidate policy/session mỗi 15s; hết session là `session_expired`; `res.write()` false là `slow_consumer`.
- SSE browser: `docker.logs.state` (`waiting`/`live`), `docker.logs.lines` (`stdout`/`stderr`/`combined`, TTY-only mới `combined`), `docker.logs.closed` (`completed`/`failed`/`expired` + `errorCode`). EventSource browser không tự reconnect; `onerror` đóng ngay, hiện nút reconnect.
- Mã lỗi an toàn duy nhất: `container_not_found`, `target_mismatch`, `daemon_unreachable`, `logs_unavailable`, `invalid_docker_stream`, `agent_unavailable`, `stream_lost`, `slow_consumer`, `session_expired`. Body lỗi daemon và text log không bao giờ lọt vào error/log/metric.

Agent đọc log chỉ trên Linux qua Unix socket `/var/run/docker.sock`; nền tảng khác báo unsupported rõ ràng. Agent cũ không claim được → viewer báo `agent_unavailable` sau 30s; agent mới gặp API cũ nhận `404` ở route claim và dừng logs worker tới khi restart, không ảnh hưởng commands/metrics/monitoring worker.

### 5.4. Cấp quyền Docker socket cho agent (opt-in)

Mặc định installer host systemd **không** cấp Docker access, không đổi permission socket, không mount socket. Chỉ bật khi cần metrics Docker:

```bash
sudo ./scripts/install/install-local-agent.sh --binary /tmp/vps-agent --config /tmp/agent-config.json --enable-docker-metrics-access
```

- Fail-closed nếu host thiếu group `docker`.
- Chỉ thêm `SupplementaryGroups=docker` vào unit. Tư cách thành viên group Docker tương đương root (có socket là có thể chạy privileged container đọc filesystem host). Chỉ bật khi chấp nhận rủi ro.
- Thu hồi: cài lại không kèm flag, hoặc:

```bash
sudo systemctl disable --now vps-manager-agent
sudo ./scripts/install/install-local-agent.sh --binary /tmp/vps-agent --config /tmp/agent-config.json
sudo systemctl daemon-reload
sudo systemctl restart vps-manager-agent
```

- Kiểm tra: `getent group docker`, `systemctl cat vps-manager-agent` (mặc định không có `SupplementaryGroups=docker`). Có thể để Docker metrics tắt trên dashboard mà không cấp quyền socket.

## 6. Web terminal (tắt mặc định)

`ENABLE_WEB_TERMINAL=false` mặc định. `true` bị từ chối trừ khi `APP_MODE=local`, và khi bật yêu cầu `DASHBOARD_PUBLIC_ORIGIN` là origin canonical. Demo terminal chỉ là canned output read-only: không input, không socket, không lưu transcript, không đường tới `ssh2`. Terminal thật là WebSocket `WSS /api/vps/:vpsId/terminal` (tùy chọn, cần local-mode), luôn yêu cầu vetted host + pin host key, kèm giới hạn global/dashboard/VPS, timeout mở/idle/lifetime, poll thu hồi, heartbeat và slow-consumer. Không bật terminal public nếu chưa đọc [Bảo mật và vận hành](Bao-mat-va-van-hanh).

Trang public `/`, `/pricing` (mức giá Free 0 / Plus 3 / Pro 5 USD là đề xuất, giới hạn 2/5/15 server chưa enforce, chưa checkout), `/enterprise`, `/security` không link dashboard và không bypass gate đăng nhập.

## Nguồn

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
