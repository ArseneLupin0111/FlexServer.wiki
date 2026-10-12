# FlexServer Wiki

Tài liệu tiếng Việt cho **FlexServer by FlexTechnology** — dashboard tự host để giám sát và vận hành nhiều VPS, gồm API NestJS, giao diện React và Go host agent tùy chọn.

## Bắt đầu

1. [Cài đặt](Cai-dat): chạy thử từ mã nguồn hoặc Docker Compose.
2. [Cấu hình](Cau-hinh): chọn demo/local, storage và xác thực.
3. [Sử dụng](Su-dung): thêm VPS, thiết lập SSH trust, agent và Docker.
4. [Bảo mật và vận hành](Bao-mat-va-van-hanh): đọc trước khi kết nối hạ tầng thật hoặc công khai dashboard.

## Tra cứu

| Trang | Nội dung |
| --- | --- |
| [Kiến trúc](Kien-truc) | Thành phần, luồng dữ liệu và lưu trữ |
| [Xử lý sự cố](Xu-ly-su-co) | Khởi động, đăng nhập, SSH, agent, Docker và terminal |
| [Changelog](https://github.com/ArseneLupin0111/FlexServer/blob/main/CHANGELOG.md) | Lịch sử thay đổi trong repository chính |

## Phạm vi và giới hạn

- **Demo** mô phỏng dữ liệu; không mở kết nối SSH thật. Dashboard ở `/vps`; `/` là trang giới thiệu.
- **Local** dành cho hạ tầng thật, yêu cầu mật khẩu quản trị và session secret. Dùng storage riêng; đổi mode không biến bản ghi demo thành VPS thật.
- Web terminal tắt mặc định. Docker monitoring, logs và thao tác quản lý có điều kiện quyền/capability riêng; không mặc định cấp quyền Docker cho agent.
- Các mức giá trên trang giới thiệu là đề xuất, không phải hợp đồng dịch vụ hoặc bằng chứng đã triển khai billing.
- Repository hiện chưa có `LICENSE`; không mặc định xem đây là phần mềm có giấy phép mã nguồn mở.

Wiki được biên soạn ngày **12/10/2026**, đối chiếu mã nguồn tại commit [`92608b7`](https://github.com/ArseneLupin0111/FlexServer/tree/92608b77ab0336aa912010ba2c1f067286fa6974). Một số tài liệu/scripts còn dùng tên repository cũ; các liên kết trong Wiki dùng repository hiện tại.

## Nguồn và hỗ trợ

- [Repository](https://github.com/ArseneLupin0111/FlexServer)
- [README](https://github.com/ArseneLupin0111/FlexServer/blob/main/README.md)
- [Báo lỗi / đề xuất tính năng](https://github.com/ArseneLupin0111/FlexServer/issues) — không gửi token, mật khẩu, private key hoặc chi tiết lỗ hổng vào issue công khai.
