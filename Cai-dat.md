# Cài đặt

[Bắt đầu](Home) · [Cấu hình](Cau-hinh) · [Sử dụng](Su-dung)

## Chạy thử từ mã nguồn

Yêu cầu: Git, **Node.js 22** và npm theo README. Go chỉ cần khi build host agent; Docker không bắt buộc cho cách chạy này.

```bash
git clone https://github.com/ArseneLupin0111/FlexServer.git
cd FlexServer
npm ci
npm run build
npm start
```

Cấu hình mặc định là `APP_MODE=demo`, cổng `3000`, storage JSON. Nếu đã có `.env`, kiểm tra mode và giữ `ENABLE_WEB_TERMINAL=false` trước khi chạy thử.

- Dashboard: <http://localhost:3000/vps>.
- Trang giới thiệu: <http://localhost:3000>.
- Health API: <http://localhost:3000/api/health>.

Demo không cần mật khẩu dashboard hoặc VPS thật. Dữ liệu mô phỏng không phải telemetry thực tế.

### Phát triển

Chạy hai terminal tại thư mục gốc:

```bash
npm run dev
```

```bash
npm run dev:web
```

Dùng địa chỉ Vite in ra ở terminal frontend. `npm run build` build frontend rồi API; `npm start` chạy API đã build và phục vụ frontend trong `public/`.

## Docker Compose

Yêu cầu Docker và Compose v2. Tạo `.env` tại thư mục gốc từ `.env.example`, đặt **`POSTGRES_PASSWORD` mạnh**, giữ `APP_MODE=demo` nếu đang thử nghiệm. Không đưa `.env` vào Git.

```bash
docker compose up --build -d
docker compose ps
docker compose logs --tail=100 api
```

Compose hiện có PostgreSQL/TimescaleDB, service migration chạy trước API và nginx phục vụ web.

| Địa chỉ | Vai trò |
| --- | --- |
| `http://localhost:3000/vps` | Dashboard qua nginx |
| `http://127.0.0.1:3001/api/health` | API bind loopback cho phát triển |

**Lưu ý:** web được mapping `3000:80`, không giới hạn loopback trong Compose hiện tại. Chỉ chạy thử trong mạng tin cậy hoặc firewall; không công khai demo và coi đó là deployment đã bảo vệ. Local mode cần cấu hình và mật khẩu riêng, không chỉ đổi `APP_MODE`.

```bash
docker compose down
```

Lệnh trên giữ named volumes. **`docker compose down -v` xóa volumes và dữ liệu**; không dùng để khởi động lại bình thường.

## Chuyển sang local mode từ mã nguồn

Tách storage demo khỏi dữ liệu thật. Ví dụ các giá trị không bí mật trong `.env`:

```dotenv
APP_MODE=local
ENABLE_WEB_TERMINAL=false
DATA_DIR=data-local
PRIVATE_DIR=private-local
STORAGE_DRIVER=json
```

Thêm `DASHBOARD_SESSION_SECRET` riêng, ngẫu nhiên và dài ít nhất 32 ký tự; không dùng chuỗi mẫu. Tạo mật khẩu quản trị bằng CLI trong cùng cấu hình/storage:

```bash
npm run set-dashboard-password
npm run build
npm start
```

Với HTTPS/reverse proxy, cấu hình origin, cookie và proxy theo [Cấu hình](Cau-hinh), rồi đọc [Bảo mật và vận hành](Bao-mat-va-van-hanh). Không mở terminal trong lần triển khai đầu tiên.

## Linux amd64 installer

Có installer tại [`scripts/install/install.sh`](https://github.com/ArseneLupin0111/FlexServer/blob/main/scripts/install/install.sh). Tải và đọc script trước khi chạy với quyền `sudo`; kiểm tra image/tag sẽ triển khai. Không mặc định dùng pipe từ mạng trực tiếp vào root shell.

Installer dùng các cổng/thư mục khác Compose phát triển: mặc định `/opt/vps-manager`, web `38280`, API `38281`. Script có default image `:latest`, trong khi CI publish tag theo commit SHA; cần xác nhận image/tag tồn tại, không giả định `latest` đã được phát hành. Xem [CI/CD](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/ci-cd.md) trước khi dùng trên máy thật.

## Nguồn

- [README và yêu cầu Node](https://github.com/ArseneLupin0111/FlexServer/blob/main/README.md)
- [Các npm scripts](https://github.com/ArseneLupin0111/FlexServer/blob/main/package.json)
- [Docker Compose](https://github.com/ArseneLupin0111/FlexServer/blob/main/docker-compose.yml)
- [Hướng dẫn demo](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/demo.md)
