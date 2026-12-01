# Three-Tier Web Application trên AWS (EC2 + RDS + S3)

Triển khai kiến trúc **ba tầng** trên AWS: tầng trình bày, tầng ứng dụng và tầng dữ liệu
chạy tách biệt, đặt trong VPC riêng và chỉ mở đúng cổng cần thiết giữa các tầng.

## Kiến trúc

```
Internet
   │
   ▼
┌──────────────────────┐   VPC
│  EC2 — Frontend      │   public subnet
│  nginx + static JS   │
└──────────┬───────────┘
           │ HTTP (chỉ từ SG frontend)
           ▼
┌──────────────────────┐
│  EC2 — Backend       │   private subnet
│  FastAPI (Python)    │
└─────┬──────────┬─────┘
      │          │
      ▼          ▼
┌───────────┐  ┌──────────────┐
│ RDS MySQL │  │  S3 bucket   │
│ (private) │  │  lưu ảnh     │
└───────────┘  └──────────────┘
```

## Thành phần

| Tầng | Công nghệ | Vai trò |
|---|---|---|
| Presentation | nginx, HTML/CSS/JS thuần | Phục vụ giao diện, reverse-proxy sang backend |
| Application | FastAPI, Python | REST API, xử lý upload, ký URL S3 |
| Data | RDS MySQL | Lưu metadata bản ghi |
| Object storage | S3 | Lưu file ảnh người dùng tải lên |

Cả hai tầng đều đóng gói bằng **Docker** kèm `docker-compose` để chạy lại được ở local.

## Điểm đáng chú ý

- **Phân tách subnet**: backend và RDS nằm trong private subnet, không có đường ra Internet trực tiếp.
- **Security Group theo chuỗi**: SG của backend chỉ nhận traffic từ SG của frontend, SG của RDS chỉ nhận từ SG backend — không mở `0.0.0.0/0` cho tầng trong.
- **Không hardcode credential**: backend đọc cấu hình từ biến môi trường; truy cập S3 qua IAM role gắn vào EC2 thay vì access key.
- **`backend-url.sh`**: script sinh cấu hình endpoint cho frontend lúc khởi động container, nên đổi IP backend không cần build lại image.

## Chạy thử ở local

```bash
# Tầng dữ liệu + ứng dụng
cd backend
cp .env.example .env        # điền DB_HOST, DB_USER, DB_PASSWORD, S3_BUCKET...
docker compose up -d

# Tầng trình bày
cd ../frontend
cp .env.example .env        # điền BACKEND_URL
docker compose up -d
```

Khởi tạo schema: `db/init.sql`.

## Minh chứng triển khai

Ảnh chụp các bước dựng hạ tầng thật trên AWS nằm trong [`sample-images/`](sample-images/):
tạo VPC, EC2 frontend, EC2 backend, RDS MySQL, S3 bucket, cấu hình Security Group và kết quả kiểm thử.

## Ghi chú

File `.env` thật không được commit (xem `.gitignore`). Chỉ `.env.example` được đưa lên
làm mẫu cấu hình.
