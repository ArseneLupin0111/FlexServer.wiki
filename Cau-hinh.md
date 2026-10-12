# Cấu hình

[Bắt đầu](Home) · [Cài đặt](Cai-dat) · [Bảo mật](Bao-mat-va-van-hanh)

API đọc biến môi trường và `.env`. Tham chiếu đầy đủ: [`.env.example`](https://github.com/ArseneLupin0111/FlexServer/blob/main/.env.example) và [parser cấu hình](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/config/app-config.ts). Với Compose, chỉ các biến được khai báo trong `environment` của service mới được chuyển vào container; không giả định mọi biến trong `.env` đều tự xuất hiện trong API.

## Runtime và storage

| Biến | Mặc định / yêu cầu | Ý nghĩa |
| --- | --- | --- |
| `PORT` | `3000` | Cổng API |
| `APP_MODE` | `demo` | `demo` mô phỏng; `local` cho hạ tầng thật |
| `DATA_DIR` | `data` | Dữ liệu ứng dụng |
| `PRIVATE_DIR` | `private` | Dữ liệu nhạy cảm/private key; không public |
| `STORAGE_DRIVER` | `json` | `json` hoặc `postgres` |
| `DATABASE_URL` | Bắt buộc với Postgres | Connection string, giữ bí mật |
| `DB_SSL` | `false` | Bật TLS cho database; cấu hình hiện tại dùng `rejectUnauthorized=false`, không bảo đảm xác minh certificate |
| `DB_POOL_MAX` | `10` | Giới hạn connection pool |
| `POSTGRES_PASSWORD` | Bắt buộc trong Compose | Mật khẩu DB và đầu vào tạo connection string |
| `LOCAL_AGENT_ENABLED` | `true` trong local | Collector metrics trong process |

Đổi mode không migrate dữ liệu demo sang hạ tầng thật. Dùng thư mục/DB riêng. Docker Compose chọn Postgres dù source run mặc định JSON. Migration cần chạy trước khi API dùng Postgres:

```bash
npm run migrate:db
```

Chạy với `STORAGE_DRIVER=postgres` và `DATABASE_URL` đúng cấu hình. Optional Timescale migration:

```bash
npm run migrate:db -- --include-optional
```

Không phải thao tác tự động chuyển dữ liệu JSON sang Postgres. Xem [storage guide](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/postgres-timescale-storage.md) trước khi thay driver.

## Xác thực dashboard

| Biến | Mặc định / yêu cầu |
| --- | --- |
| `DASHBOARD_SESSION_SECRET` | Bắt buộc trong local, ít nhất 32 ký tự |
| `DASHBOARD_SESSION_TTL_SECONDS` | `86400` giây |
| `DASHBOARD_PUBLIC_ORIGIN` | Origin chuẩn `https://dashboard.example.test`; bắt buộc khi bật terminal |
| `DASHBOARD_COOKIE_SECURE` | `false` cho phát triển; đặt `true` với HTTPS |
| `DASHBOARD_COOKIE_SAME_SITE` | `lax`; `none` bắt buộc Secure |
| `TRUST_PROXY_HOPS` | `0`; đặt đúng số trusted proxy, không tin mọi proxy |

Origin chỉ chứa scheme + host + port nếu có; không path, query, fragment, credentials hoặc dấu `/` cuối. Nếu public origin là HTTPS trong local mode, cookie phải Secure.

Mật khẩu admin **không đặt qua biến môi trường API**; dùng `npm run set-dashboard-password`. `DASHBOARD_ADMIN_PASSWORD` là secret cho quy trình bootstrap CI/CD, không phải biến đăng nhập runtime thông thường.

## SSH và terminal

| Biến | Mặc định / mục đích |
| --- | --- |
| `ALLOW_PRIVATE_NETWORK_TARGETS` | `false`; opt-in mục tiêu private trong local mode |
| `SSH_HOST_KEY_POLICY` | `strict`; không giảm policy để bỏ qua lỗi trust |
| `SSH_HOST_KEY_PINS` | JSON map từ VPS ID hoặc `host:port` tới fingerprint |
| `ENABLE_WEB_TERMINAL` | `false` |
| `TERMINAL_GLOBAL_LIMIT` | `10` |
| `TERMINAL_DASHBOARD_LIMIT` | `3` |
| `TERMINAL_VPS_LIMIT` | `2` |
| `TERMINAL_PENDING_LIMIT` | `10` |
| `TERMINAL_OPEN_TIMEOUT_MS` | `10000` |
| `TERMINAL_IDLE_TIMEOUT_MS` | `900000` |
| `TERMINAL_LIFETIME_MS` | `7200000` |

Terminal thật cần local mode, xác thực, origin đúng, SSH target hợp lệ và host-key pin đã trust. Chỉ bật sau khi kiểm tra HTTPS/WSS và reverse proxy. Các giới hạn buffer, heartbeat và revocation được mô tả trong `.env.example`.

## Rate limits và retention

| Biến | Mặc định |
| --- | --- |
| `RATE_LIMIT_WINDOW_MS` / `RATE_LIMIT_MAX` | `60000` ms / `120` |
| `DOCKER_ALERT_ACK_RATE_LIMIT_WINDOW_MS` / `DOCKER_ALERT_ACK_RATE_LIMIT_MAX` | `60000` ms / `30` |
| `JOB_HISTORY_LIMIT` | `1000` jobs với JSON |
| `AUDIT_HISTORY_LIMIT` | `5000` events với JSON |
| `METRIC_WINDOW_LIMIT` | `120` samples/VPS window |
| `DOCKER_MAINTENANCE_INTERVAL_SECONDS` | `21600` |
| `DOCKER_ROLLUP_RETENTION_DAYS` | `30` |
| `DOCKER_RESOLVED_ALERT_RETENTION_DAYS` | `30`; không prune alert đang mở |

## Release catalog cho agent

`AGENT_RELEASE_PUBLIC_KEY` và `AGENT_RELEASE_MANIFEST_URL` là cặp opt-in. Cả hai bỏ trống thì catalog không khả dụng; chỉ đặt một biến làm startup thất bại. Public key là Ed25519 base64 của 32 raw bytes — **không phải signing private key**. Manifest dùng HTTPS trên các GitHub hosts được allowlist. `AGENT_RELEASE_TTL_SECONDS` mặc định `300`.

Cấu hình catalog không có nghĩa agent tự cập nhật hoặc upgrade đã được xác nhận an toàn ở mọi production host. Đọc [runbook upgrade](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/local-agent-upgrade-operations.md).

## Nguồn

- [Environment reference](https://github.com/ArseneLupin0111/FlexServer/blob/main/.env.example)
- [Config parser](https://github.com/ArseneLupin0111/FlexServer/blob/main/packages/api/src/config/app-config.ts)
- [Compose environment](https://github.com/ArseneLupin0111/FlexServer/blob/main/docker-compose.yml)
- [Storage và migration](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/postgres-timescale-storage.md)
