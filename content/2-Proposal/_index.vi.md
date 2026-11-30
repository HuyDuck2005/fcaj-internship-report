---
title: "Bản đề xuất"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## AstralFood – Hệ thống Quản lý Đơn hàng & Hóa đơn Serverless trên AWS

## 1. Tóm tắt điều hành
**AstralFood** là nền tảng đặt đồ ăn trực tuyến và thương mại điện tử đa kênh được xây dựng theo kiến trúc Cloud-Native trên vùng **AWS `ap-southeast-1` (Singapore)**, phục vụ ba nhóm người dùng: Khách hàng, Chủ quán và Quản trị viên. Trong phạm vi phân hệ Thành viên 2, giải pháp tập trung xây dựng Order Engine chuẩn giao dịch **ACID (PostgreSQL/Prisma)**, dịch vụ thống kê doanh thu thời gian thực và luồng xử lý hậu kỳ không máy chủ (**1 Amazon SQS Queue → 1 AWS Lambda hợp nhất chạy song song `Promise.allSettled` → Amazon S3 xuất hóa đơn PDF có Watermark & Amazon SES gửi email tự động**).

## 2. Tuyên bố vấn đề
### Vấn đề hiện tại
- Nếu Backend vừa ghi đơn hàng vừa dựng file PDF và gửi email đồng bộ trong cùng yêu cầu HTTP, thời gian phản hồi kéo dài 2–4 giây và dễ timeout khi lưu lượng tăng cao.
- Gắn 2 Lambda tách rời vào cùng 1 SQS Queue gây hiện tượng cạnh tranh tiêu thụ message (competing consumers), làm đơn hàng bị thiếu PDF hoặc thiếu email.
- S3 Bucket hóa đơn chưa mở quyền đọc công khai riêng cho thư mục `invoices/*` khiến khách mở link PDF bị `403 Forbidden`; Amazon SES ở chế độ Sandbox từ chối email chưa xác minh (`MessageRejected`) có thể gây vòng lặp retry vô hạn trên SQS nếu không phân loại lỗi.

### Giải pháp
- **Phân rã qua Amazon SQS (`astralfood-orders-queue`):** API `POST /api/v1/orders` xác thực JWT, tính giá gốc phía máy chủ trong `prisma.$transaction`, đẩy sự kiện `ORDER_CREATED` lên SQS (`< 50ms`) và phản hồi ngay HTTP 201.
- **Hợp nhất 1 AWS Lambda Worker (`astralfood-order-processor`, Node.js 22.x):** Chạy song song `Promise.allSettled([processInvoice, processNotification])` kèm `ReportBatchItemFailures`.
- **Hóa đơn PDF Watermark trên Amazon S3 & Email SES an toàn:** Tự động vẽ hóa đơn PDF A4 Solar Starburst kèm Watermark thương hiệu và con dấu điện tử lưu tại `astralfood-invoices-<account-id>/invoices/INV-{orderId}.pdf` (mở Bucket Policy `PublicReadInvoicesOnly` riêng trên `invoices/*`, vẫn khóa toàn bộ ACL); gửi email HTML 6 trạng thái chống XSS qua Amazon SES và dùng hàm `isNonRetryableSesError` bỏ qua lỗi cố định `MessageRejected` để tránh vòng lặp retry.

### Lợi ích và hiệu quả đầu tư (ROI)
- Phản hồi API đặt đơn siêu tốc `< 50ms`, bảo đảm toàn vẹn dữ liệu tài chính chuẩn ACID và tự động hóa 100% xuất hóa đơn + thông báo email 6 trạng thái.
- Chi phí vận hành phân hệ Serverless ở quy mô thực tập/demo gần như **$0,05 – $0,55/tháng** (nằm gọn trong AWS Free Tier và 200 USD AWS credit), tự động mở rộng theo tải mà không tốn tiền thuê server chạy không tải.

## 3. Kiến trúc giải pháp

*(Tải bản vẽ gốc **draw.io XML** chuẩn bộ icon AWS4 chính thức tại: [astralfood-architecture.xml](/files/astralfood-architecture.xml))*

![Kiến trúc xử lý đơn hàng và AWS Event-Driven Serverless](/images/proposal/architecture-serverless.png)

![Vòng đời trạng thái đơn hàng và các điểm phát sự kiện SQS](/images/proposal/order-lifecycle.png)

![Mẫu hóa đơn PDF điện tử AstralFood có Watermark](/images/proposal/invoice-watermark-preview.png)

### Dịch vụ AWS sử dụng
- **Amazon CloudFront & Amazon S3 (Web):** Phân phối HTTPS cho giao diện React/Vite (`https://dl2uzojz50nh6.cloudfront.net`).
- **Amazon EC2 & Amazon RDS (PostgreSQL):** Vận hành Backend Express/TypeScript/Prisma và lưu trữ 6 bảng dữ liệu chuẩn ACID.
- **Amazon SQS (`astralfood-orders-queue`):** Hàng đợi tiếp nhận sự kiện `ORDER_CREATED` và `ORDER_STATUS_UPDATED`, bật `ReportBatchItemFailures`.
- **AWS Lambda (`astralfood-order-processor`):** Hàm hợp nhất Node.js 22.x (`256 MB`, timeout `30s`) chạy song song tạo PDF và gửi email.
- **Amazon S3 (`astralfood-invoices-<account-id>`):** Lưu hóa đơn PDF tại `invoices/INV-{orderId}.pdf`, mở Public Read duy nhất trên `invoices/*`.
- **Amazon SES:** Gửi email thông báo 6 trạng thái từ identity đã xác minh (`vuhuyduc1234dn@gmail.com`).
- **AWS IAM & CloudWatch Logs:** Execution Role `astralfood-order-processor-role` theo nguyên tắc Least Privilege (chỉ 3 nhóm quyền SQS/S3/SES) và giám sát log thực thi.

## 4. Triển khai kỹ thuật
1. **Chuẩn hóa API Contract & DB (Tuần 6–8):** Thống nhất 5 điểm API Contract, 5 bảng PostgreSQL (`users`, `stores`, `products`, `orders`, `order_items`) và quy trình Git Monorepo (`feat/tv2-orders-serverless`).
2. **Backend Order Engine & Analytics (Tuần 8–9):** Lập trình giao dịch ACID, JWT + RBAC, dịch vụ thống kê doanh thu & Top 5 món bán chạy thật từ PostgreSQL (`15/15` API test PASS).
3. **Unified Lambda & Deploy AWS (Tuần 10):** Gộp 1 Lambda chạy `Promise.allSettled`, viết `5/5` unit test PASS, kịch bản `deploy-aws.ps1`, triển khai thật ngày 25/11/2026.
4. **Hoàn thiện từ CloudWatch Logs (27/11/2026):** Mở S3 Public Read `invoices/*` (HTTP 200), chặn vòng lặp SES `MessageRejected` và nâng cấp hóa đơn PDF có Watermark (`f3a2641`).

## 5. Lộ trình & Mốc triển khai
- **Tháng 1 (21/09 – 17/10/2026):** Hoàn thành lab nền tảng IAM, S3, EC2, VPC, RDS, CloudWatch, Lambda; nhận 200 USD credit.
- **Tháng 2 (19/10 – 14/11/2026):** Hoàn thành API Gateway, DynamoDB, ELB, Auto Scaling, CloudFront, CloudTrail, CloudFormation; khởi tạo AstralFood.
- **Tháng 3 (16/11 – 21/12/2026):** Hoàn thiện Backend & Serverless, hợp nhất PR #12, deploy & kiểm thử thật trên AWS (25–27/11), kiểm thử E2E nghiệm thu.

## 6. Ước tính ngân sách (vùng `ap-southeast-1`)

| Dịch vụ AWS | Mức sử dụng dự kiến | Chi phí ước tính |
| :--- | :--- | :--- |
| AWS Lambda | 5.000 lượt/tháng, 256 MB, ~1,1s | 0,00 USD (trong Free Tier 1M req) |
| Amazon SQS | 10.000 request/tháng | 0,00 USD (trong Free Tier 1M req) |
| Amazon S3 (Invoices) | ~1 GB lưu trữ PDF + 5.000 PUT/GET | ~0,05 USD/tháng |
| Amazon SES | 5.000 email/tháng | 0,00 – 0,50 USD/tháng |
| Amazon CloudWatch Logs | < 0,5 GB/tháng | 0,00 USD (trong Free Tier 5 GB) |
| **Tổng ước tính TV2** | Quy mô thực tập / thử nghiệm | **~0,05 – 0,55 USD/tháng** |

## 7. Đánh giá rủi ro & Giảm thiểu

| Rủi ro | Mức độ / Xác suất | Giải pháp giảm thiểu |
| :--- | :-: | :--- |
| Vòng lặp retry SQS do SES Sandbox (`MessageRejected`) | Cao / Đã xử lý | Bắt riêng lỗi `MessageRejected` qua `isNonRetryableSesError`, trả `batchItemFailures: []` |
| Link PDF S3 bị `403 Forbidden` hoặc lộ bucket | Trung bình / Thấp | Giữ khóa ACL, chỉ mở `s3:GetObject` trên đúng đường dẫn `invoices/*` |
| Rò rỉ AWS Access Key / `.env` lên Git | Cao / Thấp | Chặn `.env` và `.zip` trong `.gitignore`; dùng IAM Execution Role cho Lambda |
| Sửa giá / số lượng đơn từ phía client | Trung bình / Trung bình | Tính tổng tiền trực tiếp từ bảng `products` trong `prisma.$transaction` |

## 8. Kết quả thực tế đã đạt được
- Triển khai sống 100% trên AWS `ap-southeast-1` (Account `722769295479`), đạt **15/15 API test PASS** và **5/5 Lambda unit test PASS**.
- Hóa đơn PDF Watermark tải công khai **HTTP 200** (`6.516 bytes`), email xác nhận gửi thật qua `amazonses.com` và kiểm thử email chưa verify trả `batchItemFailures: []`.
- Kho mã nguồn: <https://github.com/KiroYHR/astral-food>
