# Xử lý sự cố

[Bắt đầu](Home) · [Cài đặt](Cai-dat) · [Cấu hình](Cau-hinh) · [Sử dụng](Su-dung) · [Kiến trúc](Kien-truc) · [Bảo mật và vận hành](Bao-mat-va-van-hanh)

Trang này liệt kê các lỗi được mô tả trong mã nguồn/tài liệu hiện tại và cách xử lý an toàn. Phản hồi lỗi được thiết kế để tránh chi tiết nhạy cảm, nhưng bạn vẫn nên tự rà soát và che giấu token, mật khẩu, private key hay nội dung file cấu hình trước khi chia sẻ log hoặc báo lỗi.

Khi gặp lỗi HTTP, ghi lại `requestId`, mã trạng thái, trường `code` nếu có, và thời điểm xảy ra. Đó là đủ để đối chiếu log phía server.

---

## 1. Khởi động API thất bại

API kiểm tra cấu hình lúc khởi động và từ chối chạy khi thiếu điều kiện an toàn. Kiểm tra log khởi động trước khi sửa file cấu hình.

| Triệu chứng | Nguyên nhân cần kiểm tra | Cách xử lý |
| --- | --- | --- |
| `DASHBOARD_SESSION_SECRET is required when APP_MODE=local` | Chạy `APP_MODE=local` nhưng thiếu secret phiên dashboard. | Đặt `DASHBOARD_SESSION_SECRET` ngẫu nhiên, dài ít nhất 32 ký tự. Không dùng chuỗi mẫu. |
| `must be at least 32 characters` | Secret quá ngắn. | Tạo secret mới đủ dài, khởi động lại API. |
| `ENABLE_WEB_TERMINAL requires APP_MODE=local` | Bật terminal khi đang ở `demo`. | Giữ `ENABLE_WEB_TERMINAL=false` ở demo, hoặc chuyển sang local theo [Cài đặt](Cai-dat). |
| `DASHBOARD_PUBLIC_ORIGIN is required when ENABLE_WEB_TERMINAL=true` | Bật terminal nhưng thiếu origin công khai. | Đặt `DASHBOARD_PUBLIC_ORIGIN` dạng origin chuẩn, ví dụ `https://dashboard.example.test`, không kèm path, query hay `/` cuối. |
| `DASHBOARD_PUBLIC_ORIGIN must be a canonical origin` | Origin sai định dạng. | Sửa thành scheme cộng host và cổng tùy chọn, không userinfo, path hay fragment. |
| `DASHBOARD_COOKIE_SAME_SITE=none requires DASHBOARD_COOKIE_SECURE=true` | Cookie `SameSite=None` nhưng không Secure. | Đặt `DASHBOARD_COOKIE_SECURE=true` và phục vụ qua HTTPS. |
| `DASHBOARD_COOKIE_SECURE=true is required when DASHBOARD_PUBLIC_ORIGIN uses https://` | Dashboard HTTPS nhưng cookie insecure trong local mode. | Bật Secure cookie và chạy sau reverse proxy HTTPS. Xem [Bảo mật và vận hành](Bao-mat-va-van-hanh). |
| `SSH_HOST_KEY_PINS must be a valid JSON object` | Biến pin SSH không phải JSON object. | Sửa thành object JSON, ví dụ `{"host:22":"SHA256:..."}`. Giá trị mỗi key là chuỗi hoặc mảng chuỗi. |
| `DATABASE_URL is required when STORAGE_DRIVER=postgres` | Chọn Postgres nhưng thiếu URL kết nối. | Đặt `DATABASE_URL` đầy đủ, ví dụ `postgres://vps_manager:...@postgres:5432/vps_manager`. |
| `release catalog is partially configured` | Chỉ đặt một trong hai biến `AGENT_RELEASE_PUBLIC_KEY` và `AGENT_RELEASE_MANIFEST_URL`. | Đặt cả hai cùng lúc, hoặc bỏ cả hai để tắt catalog. Khóa công khai phải là base64 của đúng 32 byte Ed25519 thô. |
| `release URL host is not allowlisted` | URL manifest/pointer không thuộc host cho phép. | Chỉ dùng host đã mã cứng: `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`. |

Kiểm tra nhanh cấu hình Compose trước khi khởi động:

```bash
docker compose config --quiet
docker compose ps
docker compose logs --tail=100 api
```

---

## 2. Đăng nhập dashboard và phiên

Local mode yêu cầu cookie phiên HttpOnly lấy từ đăng nhập bằng mật khẩu quản trị.

| Triệu chứng | Nguyên nhân cần kiểm tra | Cách xử lý |
| --- | --- | --- |
| Không đăng nhập được sau khi đổi `.env` | Secret hoặc storage khác với lúc đặt mật khẩu. | Đặt mật khẩu và chạy API trong cùng cấu hình và storage. Dev: `npm run set-dashboard-password`. Prod đã build: `node dist/scripts/set-dashboard-password.js --stdin --skip-if-same`. |
| Cookie không được lưu qua HTTPS | `DASHBOARD_COOKIE_SECURE=false` sau proxy HTTPS, hoặc `TRUST_PROXY_HOPS=0`. | Đặt `DASHBOARD_COOKIE_SECURE=true` và `TRUST_PROXY_HOPS=1` khi sau một reverse proxy. |
| `401` khi gọi API dashboard | Thiếu hoặc hết hạn cookie phiên. | Đăng nhập lại. Đừng dùng token agent làm cookie dashboard. |
| Phiên hết hạn bất ngờ | Hết TTL hoặc mật khẩu vừa đổi làm thu hồi phiên. | Đăng nhập lại. TTL mặc định `DASHBOARD_SESSION_TTL_SECONDS=86400`; một số template triển khai production dùng `28800`, hãy kiểm tra giá trị cấu hình thực tế của bạn. |
| `503` kèm `requestId` khi đăng nhập hoặc gọi mutation | Kho lưu trữ rate-limit lỗi nên limiter fail-closed. | Kiểm tra database nếu dùng Postgres, hoặc khởi động lại tiến trình API nếu dùng JSON. Không thử spam đăng nhập. |

Không lưu mật khẩu vào `localStorage`, `sessionStorage`, IndexedDB hay file tĩnh. Mật khẩu chỉ nhập qua UI hoặc pipe stdin vào script đặt mật khẩu.

---

## 3. SSH, host policy và trust host key

### 3.1. Demo và quyền cơ bản

| Triệu chứng | Mã đã triển khai | Cách xử lý |
| --- | --- | --- |
| `Mutations are disabled in demo mode` | `DemoMutationBlockedError` | Đây là demo mô phỏng. Chuyển sang local mode với storage riêng để thao tác thật. |
| `Real SSH is disabled in demo mode` | `DemoSshDisabledError` | Cùng nguyên nhân trên. Không cố ép SSH trong demo. |
| `VPS not found` kèm HTTP `404` | `VpsNotFoundError` | Kiểm tra lại ID VPS. Đổi mode không mang bản ghi demo thành VPS thật. |

### 3.2. Host bị chặn bởi policy, HTTP `403`

Backend chặn trước khi kết nối SSH:

- Tên `localhost`, IPv4 `127.0.0.0/8`, `0.0.0.0/8`, IPv6 loopback/unspecified.
- Metadata/link-local: `169.254.0.0/16`, `fe80::/10`.
- Mạng riêng tư `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, ULA `fc00::/7`, trừ khi local mode bật tường minh `ALLOW_PRIVATE_NETWORK_TARGETS=true`.
- Định dạng host chứa `@`, `/`, `%`, ngoặc `[]`, hoặc kiểu `host:port`.
- DNS phân giải thất bại, không có bản ghi, hoặc bất kỳ địa chỉ phân giải nào thuộc nhóm bị chặn.

Cách xử lý:

1. Dùng IP công khai hoặc hostname phân giải ra IP công khai.
2. Nếu VPS thật nằm trong mạng riêng, chỉ bật `ALLOW_PRIVATE_NETWORK_TARGETS=true` trong `APP_MODE=local` và hiểu rõ rủi ro SSRF.
3. Kiểm tra cổng SSH và DNS từ chính máy chạy API, không chỉ từ laptop.

### 3.3. Yêu cầu trust host key, HTTP `409`

Khi ở `strict` mà chưa có pin, `provision-key` trả về:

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

Cách xử lý đúng:

1. Đối chiếu fingerprint với console của nhà cung cấp VPS hoặc kênh out-of-band đáng tin cậy. Kết quả `ssh-keyscan` qua mạng chưa tin cậy không tự xác thực được và có nguy cơ MITM, nên không dùng một mình để tin cậy.
2. Gọi quét và tin cậy:
   - `POST /api/vps/:id/ssh/host-key/scan`
   - `POST /api/vps/:id/ssh/host-key/trust` với fingerprint vừa đối chiếu.
   - Backend quét lại và chỉ lưu khi khớp.
3. Thử lại `provision-key` (mật khẩu bắt buộc) hoặc `install-agent` (mật khẩu tùy chọn). Mật khẩu chỉ xử lý trong bộ nhớ của request đó, không lưu persistent.
4. Nếu đổi host key thật, thu hồi pin cũ bằng `DELETE /api/vps/:id/ssh/host-key/trust` rồi làm lại quy trình.

Thứ tự pin được dùng: DB theo `vps_id`, DB theo `host:port`, env theo `vpsId`, env theo `host:port`. Pin qua DB còn lưu loại khóa để giới hạn thuật toán ssh2; pin chỉ qua env thì vẫn kiểm fingerprint nhưng không giới hạn thuật toán.

### 3.4. Quét hoặc provision thất bại, HTTP `502`

| Triệu chứng | Mã đã triển khai | Cách xử lý |
| --- | --- | --- |
| `SSH host key scan failed...` | `SshHostKeyScanFailedError` | Kiểm tra host, cổng SSH, firewall và khả năng kết nối từ API. Scan dùng `ssh-keyscan` với timeout 10 giây; lỗi trả về được rút gọn, không kèm output thô. |
| `SSH operation failed` | `SshOperationError` | Kiểm tra user, key đã provision, host policy và log server kèm `requestId`. Không gửi private key hay mật khẩu khi báo lỗi. |

---

## 4. Agent metrics và Docker

### 4.1. Xác thực agent, HTTP `401` và `409`

- Token agent có dạng `vma_<credentialId>_<secret>`, in ra một lần khi chạy script tạo token. Server chỉ lưu hash SHA-256, không lấy lại secret đã mất.
- Token bị thu hồi trả về `401`. Dùng script thu hồi credential với scope đúng; scope updater và scope agent độc lập nhau.
- Credential updater cục bộ không dùng được cho ingest metrics và ngược lại.
- `409` khi cài đặt agent trùng lặp: `Agent install is already in progress for this VPS`. Chờ job hiện tại xong, đừng tạo job mới.

Tạo token cho VPS đã tồn tại:

```bash
npm run create-agent-token -- -- --vps-id <vps_id>
```

Bảo quản token như mật khẩu, truyền qua kênh an toàn tới host, đặt vào file cấu hình agent với quyền hạn chế.

### 4.2. Metrics không có mẫu mới

Kiểm tra theo thứ tự:

1. Heartbeat agent có mới không. Heartbeat cũ hoặc `unknown` không chứng minh agent đang chạy bản mới.
2. `dockerMetricsEnabled` đã bật cho VPS đó chưa. Tắt cờ này thì ingest bỏ qua nhánh Docker.
3. Thời gian nguồn có trong cửa sổ chấp nhận không. Timestamp Docker ngoài khoảng `-10 phút/+2 phút` bị từ chối.
4. Identity agent có đổi không. Reset/cài lại tạo `agentInstanceId` mới; lịch sử cũ bị mồ côi theo instance, cảnh báo container cũ được resolved với lý do hành chính chứ không nhập chung theo tên.
5. Payload quá lớn: parser JSON giới hạn 1 MB, trả `400` với code `body_too_large` (thiết kế không dùng lỗi 500 chung cho trường hợp này).
6. JSON mode chạm trần `32 MiB` sẽ từ chối ghi lịch sử mới nhưng vẫn cập nhật trạng thái latest.

### 4.3. Thao tác Docker start/stop/restart

Mặc định `dockerManagementEnabled=false`. Chỉ ba action được phép: `start`, `stop`, `restart` cho đúng VPS, đúng instance và đúng container key mờ.

| Triệu chứng | Nguyên nhân cần kiểm tra | Cách xử lý |
| --- | --- | --- |
| `Docker management is disabled`, HTTP `403` | Chưa bật cờ cho VPS. | Bật `dockerManagementEnabled` cho VPS non-system trong local mode, triển khai agent có command worker rồi thử lại. |
| `Docker management is unavailable` | VPS hệ thống (`managedBy: system`). | Không áp dụng quản lý Docker cho bản ghi hệ thống. |
| `Confirmation expired`, HTTP `403` | `confirmedAt` lệch quá 5 phút. | Xác nhận lại thao tác trong UI rồi gửi ngay. |
| `Docker management operation conflict`, HTTP `409` | Tranh chấp claim/kết quả operation. | Đọc trạng thái operation theo ID, không gửi trùng với idempotency key mới. |
| Agent claim trả `null` | Hàng đợi trống hoặc policy không cho phép. | Đây là hành vi cố ý để không lộ trạng thái policy. Kiểm tra capability, target và phiên bản agent phía dashboard. |

API không bao giờ mở Docker socket. Agent Linux mới là bên duy nhất được phép gọi Docker Engine.

### 4.4. Realtime container logs

Logs chỉ đọc khi đang xem, qua SSE riêng, không vào database, monitoring hay audit. Tail cố định 200 dòng; kết nối lại là subscription mới và đọc lại 200 dòng mới nhất.

| Mã an toàn trong `docker.logs.closed` | Ý nghĩa vận hành |
| --- | --- |
| `agent_unavailable` | Sau 30 giây không có claim/`ready` từ agent. Kiểm tra agent Linux, quyền socket Docker, đúng `agentInstanceId`/`containerKey`. |
| `stream_lost` | Sau khi live mà 10 giây không có batch/heartbeat. Kiểm tra daemon Docker và mạng agent tới API. |
| `expired` | Hết thời hạn cứng 2 giờ. Mở subscription mới. |
| `session_expired` | Phiên dashboard hết hạn hoặc đăng xuất. Đăng nhập lại. |
| `slow_consumer` | Browser không đọc kịp SSE. Đóng tab thừa, giảm số luồng xem. |
| `container_not_found`, `target_mismatch` | Target không còn trong inventory snapshot hiện tại. Tải lại danh sách target. |
| `daemon_unreachable`, `logs_unavailable`, `invalid_docker_stream` | Daemon không reachable hoặc stream Docker không hợp lệ. Kiểm tra Docker Engine trên host, không gửi body lỗi daemon ra ngoài. |

Giới hạn đã mã hoá: tối đa 4 stream trên một VPS, 32 stream trên một instance API; mỗi dòng tối đa 4 KiB; mỗi batch tối đa 100 dòng và 32 KiB JSON; viewer giữ tối đa 2.000 dòng hoặc 1 MiB rồi cắt dòng cũ có thông báo. Policy và session được kiểm tra lại mỗi 15 giây.

Mã HTTP thường gặp:

- `429 too_many_streams_for_vps`: vượt 4 stream trên VPS.
- `404/410`: subscription không tồn tại hoặc đã đóng.
- `409 sequence_mismatch`: agent gửi sai sequence batch; không retry mù cùng batch.
- `400 body_too_large`: body chunks/result vượt 32 KiB.

Kiểm tra quyền socket host khi agent báo không hỗ trợ Docker:

```bash
getent group docker
systemctl cat vps-manager-agent
```

Unit mặc định không chứa `SupplementaryGroups=docker`. Chỉ thêm khi chấp nhận rủi ro nhóm Docker tương đương root.

---

## 5. Web terminal

Terminal web tắt mặc định (`ENABLE_WEB_TERMINAL=false`). Khi bật, yêu cầu `APP_MODE=local`, `DASHBOARD_PUBLIC_ORIGIN` chuẩn, cookie phiên hợp lệ, Origin khớp chính xác, pin host key đã tin cậy và managed key khả dụng. Trình duyệt chỉ gửi `vpsId`, input, resize và disconnect; host, port, user và key do server quyết.

| Mã lỗi terminal | Có thử lại | Cách xử lý |
| --- | --- | --- |
| `TERMINAL_DISABLED` | Không | Bật cờ terminal sau khi qua cổng staging. Mặc định an toàn là tắt. |
| `SESSION_UNAUTHORIZED`, `SESSION_EXPIRED` | Không | Đăng nhập lại dashboard. Thu hồi phiên sẽ đóng terminal với lý do `session_expired`. |
| `VPS_NOT_FOUND`, `VPS_NOT_ELIGIBLE` | Không | Kiểm tra VPS tồn tại và đủ điều kiện terminal. |
| `KEY_UNAVAILABLE` | Không | Kiểm tra key đã provision và file key còn đọc được phía server. |
| `SSH_FAILURE` | Có | Kiểm tra SSH, host key pin, mạng và log server. Không gửi keystroke hay output khi báo lỗi. |
| `LIMIT_EXCEEDED` | Có | Đã chạm giới hạn: global 10, mỗi phiên dashboard 3, mỗi VPS 2, pending 10. Đóng phiên thừa. |
| `PROTOCOL_ERROR` | Không | Client gửi frame sai protocol. Tải lại UI đúng phiên bản. |
| `INTERNAL_ERROR` | Có | Lấy `requestId`/thời điểm và kiểm tra log API. |

Giới hạn phiên đã mã hoá: timeout mở 10 giây, idle 15 phút, thời hạn tuyệt đối 2 giờ, poll thu hồi 5 giây, heartbeat 30 giây, đệm output 1 MiB, input 64 KiB, slow-consumer 10 giây. Kết nối lại luôn tạo shell mới, không phát lại input. Audit terminal chỉ ghi metadata vòng đời, không ghi phím, lệnh, output hay credential.

Khi cần chặn khẩn, đặt `ENABLE_WEB_TERMINAL=false` và khởi động lại API để từ chối upgrade mới. Tài liệu triển khai còn nêu các bước staging như kiểm tra WSS, Origin, thu hồi phiên, host-key mismatch, output-flood và dọn dẹp sau restart; đừng coi terminal là sẵn sàng production chỉ vì code đã có.

---

## 6. Database, migration và storage

### 6.1. Chọn driver và migration

- `STORAGE_DRIVER=json` là mặc định cho dev/demo. Ghi file dùng thay thế nguyên tử qua file tạm và mode riêng tư.
- `STORAGE_DRIVER=postgres` yêu cầu `DATABASE_URL`. Compose chạy service `migrate` một lần trước API; API chờ migrate xong mới khởi động.
- Chạy core migration:

```bash
STORAGE_DRIVER=postgres DATABASE_URL=postgres://... npm run migrate:db
```

- Chỉ chạy migration Timescale tùy chọn khi DB user có quyền tạo extension:

```bash
STORAGE_DRIVER=postgres DATABASE_URL=postgres://... npm run migrate:db -- --include-optional
```

Câu lệnh tùy chọn tạo extension `timescaledb` và hypertable `metric_samples`. Nếu thiếu quyền, core migration vẫn dùng được trên PostgreSQL 16 thuần túy; nhờ DBA chạy SQL tương đương hoặc bỏ qua Timescale.

### 6.2. Lỗi database thường gặp

| Triệu chứng | Cách xử lý |
| --- | --- |
| API không khởi động vì thiếu `DATABASE_URL` | Đặt URL đầy đủ trong `.env` hoặc môi trường, giữ URL-safe cho mật khẩu. |
| `--include-optional` báo lỗi quyền extension | Chạy lại core migration không kèm cờ; xác nhận Timescale là tối ưu tùy chọn, không bắt buộc. |
| Đổi `POSTGRES_PASSWORD` nhưng API báo sai password | Password container chỉ dùng lúc khởi tạo volume lần đầu. Chạy `ALTER USER vps_manager WITH PASSWORD '...';`, cập nhật secret và `.env`, rồi redeploy trong cửa sổ bảo trì. |
| `metric_samples` trùng mẫu | Dedupe theo `(vps_id, collected_at, effective_at)`; đây là hành vi cố ý, không phải mất dữ liệu. |
| `metric_latest.sample_id` cũ sau retention | Trường này là metadata best-effort, không phải foreign key; `metric_latest` đã lưu bản sao đầy đủ giá trị mới nhất. |
| Nghi ngờ rò rỉ token trong DB | Thiết kế không lưu raw agent token trong Postgres, chỉ lưu hash. Audit metadata đã redact trước khi persist. Nếu thấy secret trong log/export, thu hồi ngay và xoay vòng. |

### 6.3. Volume và backup

- `docker compose down` giữ named volumes. Chỉ `docker compose down -v` mới xóa volumes và toàn bộ dữ liệu.
- Sao lưu định kỳ `private/keys/`, database Postgres và thư mục `data/` khi dùng JSON.
- File `.env` phía server chứa secret, quyền `600`, nạp qua `env_file`. Không commit `.env`, không dán vào issue công khai.

---

## 7. Nâng cấp agent/updater và `flexserverctl`

Deploy API/web không nâng cấp host agent. Nâng cấp nhị phân là luồng pull-only riêng, có ký manifest Ed25519.

### Kiểm tra trước khi tạo job nâng cấp

1. So sánh version/build ID và độ cũ heartbeat trên thẻ VPS local với release đích. Heartbeat cũ hoặc `unknown` không chứng minh agent đang mới.
2. Kiểm tra trạng thái updater và tương thích trước khi mở dialog xác nhận.
3. Chỉ xác nhận một job. Refresh dashboard phải tái dùng job hiện có, không tạo job mới.
4. Thành công cần heartbeat mới mang đúng build ID đích, từ đúng VPS sau restart. Chỉ `systemctl is-active` hoặc hash binary đổi là chưa đủ. Kiểm tra thêm `vps-manager-agent -version`, sequence nguồn Docker và ít nhất hai mẫu chart mới.
5. Khi rollback, cần heartbeat mới mang build ID cũ. Trạng thái `rollback_unverified` nghĩa là host chưa chắc chắn: dừng tạo job mới, giữ backup và journal, kiểm tra thủ công.

Lệnh kiểm tra trên host, không in credential hay nội dung config:

```bash
systemctl status vps-updater.service vps-updater-apply.path vps-manager-agent.service
journalctl -u vps-updater.service -u vps-updater-apply.service --since '30 minutes ago'
```

Nếu updater chưa cài, làm theo hướng dẫn manual dùng manifest đã ký trong cửa sổ bảo trì: verify chữ ký và SHA-256 ngoại tuyến trước, giữ binary và config cũ, restart unit, xác nhận heartbeat mới, ngược lại khôi phục binary cũ.

Verify manifest ngoại tuyến:

```bash
node scripts/release/verify-manifest.mjs \
  --manifest /path/to/manifest.json \
  --pubkey-env AGENT_RELEASE_PUBLIC_KEY
```

Bootstrap updater yêu cầu manifest đã ký và đúng một nguồn pubkey, chọn đúng entry `component: "updater"` theo OS/arch, kiểm tra size, SHA-256 và identity `<version>+<buildId>` trước khi ghi file hay unit:

```bash
sudo ./scripts/install/install-updater.sh \
  --binary ./vps-updater-linux-amd64 \
  --config ./updater-config.json \
  --manifest ./manifest.json \
  --pubkey-file /path/to/release-pub.b64
```

### Chuyển backend bằng `flexserverctl`

Không chạy lại `install.sh --backend-url` để đổi URL backend cho agent đã cài; cờ đó chỉ đặt default cho config mới. Dùng:

```bash
flexserverctl help
flexserverctl validate-url https://dashboard.example.test
sudo flexserverctl set-backend https://dashboard.example.test --dry-run
sudo flexserverctl set-backend https://dashboard.example.test
```

- `--dry-run` không ghi file, không dừng/khởi động service, in `dry-run: no changes applied` và thoát 0.
- `validate-url` không có side-effect. Biến thể `--updater` áp rule HTTPS nghiêm ngặt cho `apiBase`.
- Migration target phải là HTTPS; giá trị loopback cũ không phải target hợp lệ. CLI kiểm tra `GET <url>/api/health` yêu cầu HTTP 200 và `{"ok": true}` trước khi ghi.
- Thất bại thì config được khôi phục byte-for-byte từ `<config>.flexserverctl.bak`, vòng lặp cũ được khởi động lại nếu đang chạy. Kết quả `restored` là rollback thành công; `rollback-failed` cần can thiệp thủ công và giữ file `.bak`.
- CLI chỉ chạy trên Linux. Không có cờ `--yes` hay `--force`.

---

## Nguồn tham khảo

- [Mô hình bảo mật](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/security.md)
- [Runbook nâng cấp local agent](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/local-agent-upgrade-operations.md)
- [Lưu trữ Postgres/Timescale](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/postgres-timescale-storage.md)
- [CI/CD và triển khai](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/ci-cd.md)
- [Kế hoạch Docker monitoring và logs](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/docker-monitoring-plan.md)
- [Kế hoạch Web Terminal](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/web-terminal-implementation-plan.md)
- [Cấu hình ứng dụng](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/config/app-config.ts)
- [Ánh xạ lỗi API](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/common/filters/api-exception.filter.ts)
- [Chính sách host SSH](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/ssh/ssh-host-policy.ts)
- [Dịch vụ Docker logs](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/docker/docker-logs.service.ts)
