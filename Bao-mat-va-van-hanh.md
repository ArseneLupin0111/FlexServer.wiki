# Bảo mật và vận hành

[Bắt đầu](Home) · [Cài đặt](Cai-dat) · [Cấu hình](Cau-hinh) · [Sử dụng](Su-dung) · [Kiến trúc](Kien-truc) · [Xử lý sự cố](Xu-ly-su-co)

Trang này tổng hợp mô hình an ninh, giới hạn an toàn khi chạy trên máy chủ thực tế và các quy trình vận hành được mô tả trong mã nguồn/tài liệu của FlexServer, không thay thế kiểm chứng trên hệ thống thực tế của bạn.

---

## 1. Cấu hình an toàn cho môi trường sản xuất

### Phân tách chế độ Runtime (`APP_MODE`)
- **`APP_MODE=demo`**: Dành cho giới thiệu tính năng. Hệ thống phát sinh telemetry và trạng thái giả lập; vô hiệu hóa toàn bộ kết nối SSH thật và terminal mạng. Không sử dụng demo để quản trị máy chủ thực tế.
- **`APP_MODE=local`**: Dành cho tự host và máy chủ thật. Bắt buộc có mật khẩu quản trị và cookie phiên HttpOnly hợp lệ.

### Thiết lập Reverse Proxy và HTTPS bên ngoài
API chạy trong container/môi trường nội bộ (mặc định cổng `3000`), không được công khai trực tiếp cổng API ra Internet.
- **TLS Termination**: Luôn đặt reverse proxy (nginx, Caddy, Cloudflare Tunnel, Nginx Proxy Manager) phía trước để kết thúc TLS.
- **Cấu hình biến môi trường bắt buộc khi chạy HTTPS**:
  - `DASHBOARD_COOKIE_SECURE=true`: Bắt buộc khi dashboard chạy qua HTTPS trong `APP_MODE=local`. Hệ thống sẽ từ chối khởi động nếu `DASHBOARD_PUBLIC_ORIGIN` dùng `https://` mà cookie lại là insecure.
  - `DASHBOARD_COOKIE_SAME_SITE=lax` (hoặc `strict`). Nếu chọn `none`, bắt buộc `DASHBOARD_COOKIE_SECURE=true`.
  - `DASHBOARD_SESSION_SECRET`: Bắt buộc dài **tối thiểu 32 ký tự** ngẫu nhiên; không dùng chuỗi mặc định.
  - `DASHBOARD_PUBLIC_ORIGIN`: Khai báo chính xác origin công khai (ví dụ `https://dashboard.example.test`), không có đường dẫn con, query hay dấu gạch chéo cuối.
  - `TRUST_PROXY_HOPS`: Đặt là `1` khi đứng sau 1 tầng reverse proxy để bảo đảm rate limit và audit ghi đúng IP nguồn của client thay vì IP của proxy nội bộ.

### An toàn HTTP, CSP và Rate Limiting
- **Tiêu đề bảo mật**: Backend sử dụng Helmet, gỡ bỏ `x-powered-by`, áp dụng Content Security Policy nghiêm ngặt (`default-src 'self'`, `frame-ancestors 'none'`, ngoại lệ Google Fonts cho frontend), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: DENY`.
- **Tài nguyên tĩnh**: Chỉ phục vụ file từ thư mục `public/`. Tuyệt đối không mở tĩnh thư mục `data/`, `private/`, `packages/api/` hay `packages/web/`.
- **Rate Limiting**:
  - Khi dùng `STORAGE_DRIVER=json`: Quản lý bộ đếm cửa sổ cố định trong RAM tiến trình API.
  - Khi dùng `STORAGE_DRIVER=postgres`: Bảng `rate_limit_buckets` ghi nhận nguyên tử theo IP qua các instance. Khi tầng lưu trữ lỗi, bộ giới hạn sẽ **fail-closed** và trả về HTTP 503 kèm `requestId`.
  - Các endpoint nhạy cảm (`/api/vps/*`, `/api/agent/*`, đăng nhập) có bộ đếm rate-limit độc lập. Luồng nạp metrics của agent được cấp hệ số nhân gấp 5 lần so với hạn ngạch thông thường.

---

## 2. Chính sách pin khóa SSH host key

FlexServer thực thi xác thực danh tính máy chủ SSH nghiêm ngặt nhằm chống tấn công Man-in-the-Middle (MitM).

```
Tạo VPS mới
   │
   ▼
Backend kiểm tra Host Key Pin
   ├── Đã có Pin hợp lệ ───────────► Tiếp tục Provision Key
   └── Chưa có Pin (Strict mode) ──► Trả về HTTP 409 (SSH_HOST_KEY_TRUST_REQUIRED)
                                            │
                                            ▼
                                  Frontend mở hộp thoại
                                  "Trust SSH host key?"
                                            │
                                            ▼
                                  Xác nhận từ người dùng
                                            │
                                            ▼
                                  POST /api/vps/:id/ssh/host-key/trust
                                  (Backend quét lại & lưu Pin)
                                            │
                                            ▼
                                  Thực hiện Provision Key
```

### Chính sách và thứ tự giải quyết Pin (`sshHostKeyPolicy`)
- Mặc định hệ thống là `SSH_HOST_KEY_POLICY=strict`. Tuyệt đối không hạ xuống `permissive` trên môi trường sản xuất.
- Thứ tự ưu tiên giải quyết pin:
  1. Database: Theo `vps_id` trong bảng `ssh_host_key_pins`.
  2. Database: Theo cặp `host:port`.
  3. Biến môi trường: `SSH_HOST_KEY_PINS['<vpsId>']`.
  4. Biến môi trường: `SSH_HOST_KEY_PINS['<host:port>']`.
- **Quy trình ghim khóa tin cậy (TOFU)**:
  - Khi chưa có pin, API trả về lỗi cấu trúc `SSH_HOST_KEY_TRUST_REQUIRED` (mã HTTP 409) chứa fingerprint và loại khóa được ưu tiên (`ssh-ed25519` > `ecdsa` > `rsa`).
  - Đối chiếu fingerprint với console của nhà cung cấp VPS hoặc kênh out-of-band đáng tin cậy. Kết quả `ssh-keyscan` qua mạng chưa tin cậy không tự xác thực được và có nguy cơ MITM, nên không dùng một mình để tin cậy.
  - Khi nhấn tin cậy (`POST /api/vps/:id/ssh/host-key/trust`), backend sẽ quét lại máy chủ đích, đối chiếu fingerprint gửi lên và lưu vào cơ sở dữ liệu.
- **Chặn truy cập mạng nội bộ**:
  - Hệ thống tự động chặn mọi đích SSH hướng tới `localhost`, địa chỉ link-local/cloud metadata (`169.254.0.0/16`, `fe80::/10`).
  - Dải mạng riêng tư (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`) bị chặn mặc định trừ khi bật tường minh `ALLOW_PRIVATE_NETWORK_TARGETS=true` trong `APP_MODE=local`.
- **Quản lý khóa và bí mật**:
  - Mật khẩu VPS chỉ được nhận trong body yêu cầu (`provision-key` bắt buộc, `install-agent` tùy chọn) và xử lý trong bộ nhớ; không lưu vào database, file JSON, cookies, logs hay trả về qua API. Chi tiết luồng tạo/cài đặt xem [Sử dụng](Su-dung).
  - Khóa riêng SSH (`id_ed25519`) được lưu tại `private/keys/<vpsId>/id_ed25519` với quyền đọc nghiêm ngặt (`0600`), không bao giờ gửi về trình duyệt.

---

## 3. Quyền hạn Docker và ràng buộc Logs thời gian thực

FlexServer tách biệt quyền hạn giám sát và điều khiển container để giảm thiểu tối đa rủi ro an ninh.

### Nguyên tắc bất biến về Docker Socket
1. **API và Dashboard không bao giờ chạm socket Docker**: Tuyệt đối không gắn `/var/run/docker.sock` vào container NestJS API hay Nginx web.
2. **Chỉ Go Agent trên máy chủ đích mới mở socket**: Agent chỉ kết nối tới `/var/run/docker.sock` cục bộ qua cơ chế danh sách trắng (allowlist) chặt chẽ.

### Nhóm Docker tương đương Root
- Khi cài đặt host agent bằng script, mặc định agent **không** có quyền truy cập Docker socket.
- Tùy chọn `--enable-docker-metrics-access` sẽ bổ sung `SupplementaryGroups=docker` vào systemd unit của agent.
- **Cảnh báo an ninh**: Việc tham gia nhóm `docker` tương đương với quyền root trên hệ thống (một tiến trình có quyền truy cập socket Docker có thể khởi tạo container đặc quyền để ghi đè filesystem của host). Chỉ kích hoạt cờ này khi chấp nhận rủi ro và thực sự cần thu thập metrics Docker.

### Ràng buộc bảo mật của Realtime Container Logs
- **Chỉ đọc theo yêu cầu (In-RAM, Ephemeral)**:
  - Luồng xem log trực tiếp (`GET /api/vps/:id/docker/management/logs/stream`) chỉ tồn tại khi có người dùng đang mở xem.
  - Toàn bộ nội dung log truyền qua SSE chuyên biệt, lưu tạm thời trong RAM, **không bao giờ ghi vào database, file lưu trữ hay bảng audit log**.
- **Giới hạn dung lượng và kết nối**:
  - Cố định đọc 200 dòng cuối (`tail=200`) khi mở xem; không hỗ trợ đọc lùi toàn bộ lịch sử.
  - Tối đa 4 luồng log đồng thời trên 1 VPS và 32 luồng trên toàn bộ instance API.
  - Mỗi dòng log giới hạn tối đa 4 KiB UTF-8; mỗi batch truyền tải tối đa 100 dòng và 32 KiB JSON.
  - Bộ đệm phía trình duyệt tối đa 2.000 dòng hoặc 1 MiB văn bản, tự động cắt bỏ dòng cũ kèm thông báo.
  - Phiên xem có thời hạn cứng tối đa 2 giờ; nếu mất kết nối 10 giây sẽ tự ngắt (`stream_lost`).

---

## 4. Lưu ý Backup, Volume và Cơ sở dữ liệu

### Khác biệt sống còn giữa `down` và `down -v`
Khi vận hành bằng Docker Compose:
- `docker compose down`: Dừng và gỡ container, mạng nội bộ; **giữ nguyên dữ liệu** trong các named volume (`vps-manager-postgres`, `vps-manager-data`, `vps-manager-private`).
- `docker compose down -v`: **XÓA TOÀN BỘ NAMED VOLUMES VÀ DỮ LIỆU CỦA DATABASE**. Tuyệt đối không dùng cờ `-v` khi khởi động lại dịch vụ sản xuất.

### Khuyến cáo sao lưu
Cần thiết lập sao lưu định kỳ cho:
1. Thư mục `private/keys/`: Chứa các private key SSH do hệ thống quản lý. Mất thư mục này đồng nghĩa với việc mất quyền kết nối SSH tới các VPS đã provision key.
2. Cơ sở dữ liệu PostgreSQL / TimescaleDB: Sao lưu cơ sở dữ liệu bằng `pg_dump` trước mỗi lần cập nhật.
3. Thư mục `data/` (nếu chạy storage JSON): Sao lưu các file cấu hình và danh mục VPS.

### Quản trị PostgreSQL và TimescaleDB
- Cấu hình kết nối:
  ```env
  STORAGE_DRIVER=postgres
  DATABASE_URL=postgres://vps_manager:<password>@postgres:5432/vps_manager
  DB_POOL_MAX=10
  DB_SSL=false
  ```
- **Lưu ý mật khẩu**: `POSTGRES_PASSWORD` chỉ được container PostgreSQL sử dụng trong lần đầu khởi tạo volume. Đổi giá trị trong file `.env` hoặc GitHub Secret sau đó sẽ không tự động đổi mật khẩu bên trong cơ sở dữ liệu.
- **Xoay vòng mật khẩu DB**:
  1. Đăng nhập database và thực thi: `ALTER USER vps_manager WITH PASSWORD 'mat_khau_moi';`.
  2. Cập nhật `DATABASE_URL` và `POSTGRES_PASSWORD` trong file cấu hình `.env` của máy chủ.
  3. Khởi động lại dịch vụ API.
- **TimescaleDB tùy chọn**: Hệ thống hoạt động tốt trên PostgreSQL 16 thuần túy. Tiện ích mở rộng TimescaleDB là tùy chọn tối ưu hóa cho bảng `metric_samples`. Nếu tài khoản DB không có quyền tạo extension, chỉ cần chạy core migrations (`npm run migrate:db`) mà không cần cờ `--include-optional`.

---

## 5. Giới hạn và quy trình nâng cấp Local Agent / Updater

Cơ chế nâng cấp agent trên máy chủ lưu trữ (host systemd agent) được thiết kế theo nguyên tắc pull-only, ký số Ed25519 độc lập.

### Ranh giới an toàn
- **Deploy API/Web không tự động nâng cấp Agent**: Việc cập nhật container API hoặc giao diện web **không bao giờ** thay đổi hay khởi động lại binary agent trên host. API không có quyền truy cập systemd của host.
- **Không có tính năng Auto-update chạy ngầm**: Quá trình nâng cấp chỉ diễn ra khi có yêu cầu được tạo từ dashboard hoặc thao tác thủ công của quản trị viên.

### Mô hình ký số và xác thực phát hành
- Cặp khóa Ed25519: Khóa riêng `AGENT_RELEASE_SIGNING_KEY` chỉ nằm trong môi trường bảo vệ của CI/CD (`release` environment), tuyệt đối không đưa vào mã nguồn, image hay server.
- API và host updater được cấu hình với khóa công khai tương ứng:
  - `AGENT_RELEASE_PUBLIC_KEY`: Khóa công khai Ed25519 (base64 của đúng 32 bytes thô).
  - `AGENT_RELEASE_MANIFEST_URL`: URL con trỏ phiên bản kênh stable (bắt buộc dùng HTTPS, thuộc các host được phép: `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`).
  - **Fail-closed**: Nếu chỉ cấu hình 1 trong 2 biến trên, API sẽ từ chối khởi động.
- File manifest phát hành phân tách rõ ràng artifact của `component: "agent"` và `component: "updater"`. Updater chỉ nhận lệnh hoán đổi binary đã được ký số hợp lệ; không chấp nhận thực thi lệnh shell tùy ý.

### Chuyển đổi URL Backend an toàn bằng `flexserverctl`
Khi thay đổi địa chỉ backend mà agent và updater kết nối về, không chạy lại script cài đặt mà sử dụng công cụ CLI chuyên dụng `flexserverctl`:
```bash
# Kiểm tra URL trước (không thay đổi hệ thống)
flexserverctl validate-url https://dashboard.example.test

# Thử nghiệm trước bằng dry-run
sudo flexserverctl set-backend https://dashboard.example.test --dry-run

# Thực hiện chuyển đổi URL chính thức
sudo flexserverctl set-backend https://dashboard.example.test
```
- **Cơ chế an toàn của `flexserverctl`**:
  - Kiểm tra kết nối tới `<URL>/api/health` trước khi ghi file cấu hình.
  - Tự động tạo bản sao lưu `<config>.flexserverctl.bak` (quyền `0600`).
  - Chạy thử tiến trình agent một lần (`-once -host-only`) vào thư mục tạm trước khi kích hoạt.
  - Nếu gặp sự cố, tự động khôi phục nguyên trạng cấu hình cũ và khởi động lại dịch vụ.

### Ghi nhận từ runbook về Production Gate
- Runbook ghi nhận trường hợp chuyển đổi URL backend (ví dụ `https://dashboard.example.test`) được xác nhận qua heartbeat; đây là mô tả từ tài liệu, không phải kiểm chứng trên hệ thống của bạn.
- **Giới hạn cần lưu ý**: Cổng kiểm thử tự động nâng cấp nhị phân hoàn chỉnh (binary-upgrade production gate) và kịch bản chèn lỗi nâng cấp (fault-injection) vẫn đang trong giai đoạn kiểm nghiệm trên môi trường staging; hệ thống hiện tại chưa cam kết bảo đảm tự phục hồi hoàn toàn tự động nếu xảy ra sự cố phần cứng hoặc mạng giữa chừng khi ghi binary. Quản trị viên luôn cần kiểm tra nhịp tim (`heartbeat`) và phiên bản build ID mới trên giao diện trước khi hoàn tất bảo trì.

---

## Nguồn tham khảo

- [Mô hình bảo mật hệ thống](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/security.md)
- [Quy trình vận hành và nâng cấp Agent](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/local-agent-upgrade-operations.md)
- [Lưu trữ PostgreSQL và TimescaleDB](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/postgres-timescale-storage.md)
- [Kế hoạch triển khai Docker Monitoring và Logs](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/docker-monitoring-plan.md)
- [Kế hoạch bảo mật Web Terminal SSH](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/web-terminal-implementation-plan.md)
- [Cấu hình CI/CD và triển khai sản xuất](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/ci-cd.md)
