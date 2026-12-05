# Streamora

Nền tảng học trực tuyến, cộng đồng và phát trực tiếp có tua lại. Dự án dùng **Next.js + NestJS + PostgreSQL + DynamoDB**, tổ chức theo monorepo, với giao diện tiếng Việt.

Chat workspace dùng DynamoDB; chat cuộc họp giữ trong RAM. Xem [bàn giao chat, tìm kiếm và thread hỏi đáp](backend/docs/workspace-chat-dynamodb-handoff.md) để chạy DynamoDB Local, chuyển lịch sử cũ và cấu hình AWS.

Ghi hình cuộc họp dùng IVS ghi trực tiếp vào S3; backend chỉ xử lý các chất lượng
và phụ đề sau khi bản ghi hoàn tất. Xem [cấu hình ghi hình trên AWS Console](backend/docs/recording-aws-console.md)
để dùng bucket có sẵn. Chỉ luồng thu bản ghi không cần SQS/EventBridge; các luồng cũ giữ nguyên.
Demo[(https://www.youtube.com/watch?v=QnWyH0NQgac)]

## 1. Chạy local

### Chuẩn bị

- **Node.js 22.16+**, **npm 10+**.
- PostgreSQL truy cập được qua `DATABASE_URL`; dự án kết nối trực tiếp, không cần Docker.
- DynamoDB Local trên cổng 8000 cho chat workspace (Java theo tài liệu bàn giao, không cần Docker); chạy `npm run chat:setup --workspace=@streamora/api` trước khi thử chat.
- Thực hiện các lệnh dưới đây tại **thư mục gốc repository**.

### Bước 1 — Cài đặt và tạo cấu hình

```sh
npm ci
npm run setup:env
```

`setup:env` tạo khóa ký ngẫu nhiên và các file cấu hình nếu chưa có; giữ nguyên file đã tồn tại.

| File                  | Cần cấu hình                                                                      |
| --------------------- | --------------------------------------------------------------------------------- |
| `backend/.env`        | Điền `DATABASE_URL` của PostgreSQL; kiểm tra `WEB_ORIGIN=http://127.0.0.1:3000`   |
| `frontend/.env.local` | `NEXT_PUBLIC_API_URL=http://127.0.0.1:4000/api/v1`; realtime mặc định dùng API cổng 4000 |

Dùng thống nhất hostname `127.0.0.1`. Cấu hình frontend chỉ chứa biến public; khóa ký, thông tin database và credentials storage thuộc backend. Khởi động lại dịch vụ sau khi sửa env.

### Bước 2 — Chuẩn bị database

Sau khi điền `DATABASE_URL`:

```sh
npm run db:migrate
npm run db:check
```

Migration áp dụng khi có thay đổi mới. Nếu nhóm dùng chung database, migration đã được một người áp dụng sẽ có hiệu lực cho cả nhóm; không cần chạy lại để đồng bộ dữ liệu.

### Bước 3 — Mở các dịch vụ ở terminal riêng

| Terminal | Lệnh                   | Mục đích                                              |
| -------- | ---------------------- | ----------------------------------------------------- |
| Frontend | `npm run dev`          | Giao diện tại [127.0.0.1:3000](http://127.0.0.1:3000) |
| API      | `npm run dev:api`      | Auth, nhóm, lịch học, thư viện và điều khiển upload   |

`dev:api` biên dịch rồi chạy một lần. Sau khi sửa code backend, dừng và chạy lại lệnh. Listener PUT local được API tự mở khi cần, không có lệnh chạy storage riêng.

**Bắt đầu sử dụng:** mở [Đăng ký](http://127.0.0.1:3000/register) hoặc [Đăng nhập](http://127.0.0.1:3000/login), chọn nhóm rồi mở thư viện/lịch học. Luồng demo nhiều tài khoản nằm trong [bàn giao T04](backend/docs/t04-handoff.md).

## 2. Các lệnh thường dùng

### Phát triển và kiểm tra chung

| Lệnh                     | Công dụng                                                                      |
| ------------------------ | ------------------------------------------------------------------------------ |
| `npm run typecheck`      | Kiểm tra kiểu dữ liệu toàn monorepo                                            |
| `npm run build`          | Build các workspace                                                            |
| `npm run db:status`      | Xem trạng thái migration                                                       |
| `npm run db:migrate`     | Áp dụng migration đã có                                                        |
| `npm run db:check`       | Kiểm tra kết nối và các bảng auth                                              |
| `npm run docs:api`       | Xuất OpenAPI                                                                   |
| `npm run docs:api:check` | Kiểm tra OpenAPI khớp code                                                     |
| `npm run demo:auth`      | Chạy kịch bản demo auth                                                        |
| `npm run files:import`   | Nhập file local|

## 3. Cấu trúc repository

```text
frontend/                      # Next.js — @streamora/web
  src/app/                     # Route và layout
  src/components/              # Giao diện auth, nhóm, lịch học, thư viện, workspace
  src/lib/                     # API client, phiên, upload và logic phía trình duyệt
  docs/                        # Quy ước và hướng dẫn tích hợp frontend
backend/                       # NestJS API — @streamora/api
  src/config/                  # Đọc/kiểm tra cấu hình môi trường
  src/common/                  # Guard, validation, lỗi và log dùng chung
  src/database/                # PrismaService và kết nối PostgreSQL
  src/modules/
    auth/, users/              # Tài khoản và hồ sơ
    groups/, memberships/      # Nhóm, thành viên và quyền
    class-sessions/, rooms/    # Lịch học, tham gia và phòng
    class-media/               # Token, mic/camera IVS, thu hồi và sự kiện SQS
    files/, uploads/           # Thư viện, multipart và resume
    communities/               # API cộng đồng mẫu
  prisma/                      # Schema và migration
  realtime/                    # Service Socket.IO — @streamora/realtime
  contracts/                   # Kiểu dữ liệu FE/BE — @streamora/contracts
  services/                    # Điểm nối recording
  infra/                       # Mẫu AWS, Kubernetes và observability
  scripts/                     # Setup, demo, seed và xuất OpenAPI
  test/                        # Unit, integration, browser và UI
  docs/                        # Bàn giao theo task và hợp đồng API
```
