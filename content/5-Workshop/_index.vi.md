---
title: "Workshop"
date: 2026-11-28
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Workshop cá nhân: Xây dựng luồng xử lý đơn hàng & Hóa đơn PDF Serverless trên AWS

### Tổng quan & Giá trị thực tế
Workshop này là **sản phẩm cá nhân do chính em tự thiết kế, lập trình, kiểm thử và triển khai thực tế** trên tài khoản AWS vùng **`ap-southeast-1` (Singapore)** thuộc dự án **AstralFood** (không sao chép workshop mẫu). Giải pháp sử dụng **06 dịch vụ AWS** (**Amazon SQS + DLQ, AWS Lambda Node.js 22.x, Amazon S3, Amazon SES, Amazon CloudWatch và AWS IAM Least Privilege**) để giải quyết bài toán hậu kỳ đơn hàng thương mại điện tử:
- **Tách tải bất đồng bộ:** API đặt đơn trả kết quả `< 50ms` nhờ đẩy sự kiện vào `astralfood-orders-queue`.
- **Xử lý song song an toàn:** Một hàm AWS Lambda hợp nhất (`astralfood-order-processor`) chạy đồng thời tạo hóa đơn PDF A4 Solar Starburst có Watermark lên S3 và gửi email HTML 6 trạng thái qua SES bằng `Promise.allSettled` + `ReportBatchItemFailures`.
- **Chịu lỗi thông minh & tối ưu chi phí:** Bỏ qua lỗi cố định SES Sandbox `MessageRejected` tránh lặp retry vô hạn, thiết lập S3 Lifecycle tối ưu chi phí lưu trữ và giám sát bằng CloudWatch Alarms.

### Minh chứng sản phẩm chạy thực tế (Live Demo & Video)
- **Web Production (CloudFront):** <https://dl2uzojz50nh6.cloudfront.net>
- **Link hóa đơn PDF Watermark sống trên S3 (HTTP 200, 6.516 bytes):** <https://astralfood-invoices-722769295479.s3.ap-southeast-1.amazonaws.com/invoices/INV-live-test-001.pdf>
- **Mã nguồn dự án:** <https://github.com/KiroYHR/astral-food/tree/main/lambda-workers/order-processor>
- **Video Demo thực tế (MP4):** [Tải xuống Video Demo](/videos/AstralFood_Live_Demo_VuHuyDuc.mp4)

<video controls poster="/fcaj-internship-report/images/proposal/architecture-serverless.png" width="100%" style="max-width:860px;border-radius:10px;border:1px solid #d1d5db;margin:10px 0 18px 0;">
  <source src="/videos/AstralFood_Live_Demo_VuHuyDuc.mp4" type="video/mp4">
  Trình duyệt không hỗ trợ phát video trực tiếp. Vui lòng tải về tại liên kết phía trên.
</video>

### Tệp đính kèm & Script triển khai (Attachments)
| Tệp đính kèm | Mô tả | Tải xuống |
| :--- | :--- | :---: |
| `astralfood-architecture.xml` | Sơ đồ kiến trúc AWS chuẩn draw.io XML (dùng AWS4 Architecture Icons) | [Tải XML](/files/astralfood-architecture.xml) |
| `astralfood-serverless-cfn.yaml` | AWS CloudFormation Template dựng trọn bộ SQS + DLQ + S3 + IAM Role + Lambda | [Tải YAML](/files/astralfood-serverless-cfn.yaml) |
| `deploy-aws.ps1` | Script PowerShell tự động đóng gói & triển khai Lambda lên AWS `ap-southeast-1` | [Tải Script](/files/deploy-aws.ps1) |
| `Dockerfile` & `docker-compose.yml` | Đóng gói Backend Node.js/TypeScript + Prisma & PostgreSQL 15 | [Dockerfile](/files/Dockerfile) / [Compose](/files/docker-compose.yml) |
| `s3-public-read-invoices-policy.json` | S3 Bucket Policy mở quyền đọc công khai riêng cho `invoices/*` | [Tải JSON](/files/s3-public-read-invoices-policy.json) |
| `s3-lifecycle-invoices.json` | S3 Lifecycle Policy chuyển hóa đơn cũ sang Standard-IA & Glacier IR | [Tải JSON](/files/s3-lifecycle-invoices.json) |
| `lambda-execution-role-policy.json` | IAM Inline Policy tối thiểu (Least Privilege) cho Lambda Execution Role | [Tải JSON](/files/lambda-execution-role-policy.json) |

### Mục lục Workshop
1. [Tổng quan kiến trúc & AWS Well-Architected](5.1-Workshop-overview/)
2. [Điều kiện tiên quyết & IAM Least Privilege](5.2-Prerequiste/)
3. [Cấu hình Amazon S3 (Public Read `invoices/*` + Lifecycle) & Amazon SES](5.3-S3-SES-Setup/)
4. [Triển khai Unified AWS Lambda, SQS Trigger & DLQ](5.4-Lambda-SQS-Deploy/)
5. [Kiểm thử E2E, Giám sát CloudWatch Alarms & Troubleshooting](5.5-Testing-Observability/)
6. [Dự toán & Tối ưu chi phí (AWS Pricing Calculator)](5.6-Cost-Optimization/)
7. [Dọn dẹp tài nguyên (Clean-up)](5.7-Cleanup/)
