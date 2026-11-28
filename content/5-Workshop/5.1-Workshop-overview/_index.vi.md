---
title: "Tổng quan kiến trúc"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Tổng quan kiến trúc & Nguyên tắc AWS Well-Architected

### 1. Sơ đồ kiến trúc chuẩn AWS (AWS Architecture Diagram)
*(Tải file sơ đồ gốc draw.io XML chuẩn AWS4 Icons tại [astralfood-architecture.xml](/files/astralfood-architecture.xml))*

![Kiến trúc xử lý đơn hàng và AWS Serverless](/images/proposal/architecture-serverless.png)

### 2. Luồng dữ liệu & Vòng đời đơn hàng (Data Flow)
![Vòng đời 6 trạng thái đơn hàng AstralFood](/images/proposal/order-lifecycle.png)

### 3. Lý do lựa chọn các dịch vụ AWS
| Dịch vụ AWS | Vai trò trong Workshop | Lý do lựa chọn |
| :--- | :--- | :--- |
| **Amazon SQS (+ DLQ)** | Hàng đợi trung gian & hàng đợi thư chết (`maxReceiveCount=3`) | Tách tải Backend `< 50ms`, chống mất đơn khi tăng đột biến, tự động cô lập message lỗi vào DLQ. |
| **AWS Lambda (Node.js 22.x)** | Worker hợp nhất `astralfood-order-processor` (256 MB, 30s) | Serverless trả tiền theo mili-giây, tự mở rộng (auto-scaling), gộp 1 consumer tránh xung đột Competing Consumers. |
| **Amazon S3** | Lưu hóa đơn PDF Watermark (`invoices/INV-*.pdf`) | Độ bền 99,999999999% (11 số 9), chi phí cực thấp, hỗ trợ Bucket Policy khóa chặt phạm vi và Lifecycle tự chuyển tầng lưu trữ. |
| **Amazon SES** | Gửi email HTML xác nhận 6 trạng thái đơn | Dịch vụ gửi email chuẩn doanh nghiệp tích hợp trực tiếp AWS SDK v3, chi phí $0,10/1.000 email. |
| **AWS IAM** | Role `astralfood-order-processor-role` | Phân quyền **Least Privilege** không cần Access Key tĩnh trong code. |
| **Amazon CloudWatch** | Nhật ký, chỉ số hiệu năng & cảnh báo lỗi (Alarms) | Giám sát thời gian chạy (~1,1s), phát hiện sớm lỗi Lambda hoặc thông điệp rơi vào DLQ. |

### 4. Tuân thủ 6 trụ cột AWS Well-Architected Framework
1. **Operational Excellence:** Hạ tầng khai báo bằng mã ([astralfood-serverless-cfn.yaml](/files/astralfood-serverless-cfn.yaml)) & script `deploy-aws.ps1`, kiểm thử tự động `5/5 PASS`.
2. **Security:** IAM Least Privilege, khóa 100% ACL trên S3, không hard-code bí mật trong Git, chống XSS bằng `escapeHtml`.
3. **Reliability:** `Promise.allSettled` cô lập lỗi PDF/Email, `ReportBatchItemFailures` chỉ retry bản ghi lỗi tạm thời, DLQ chặn vòng lặp vô hạn.
4. **Performance Efficiency:** Tách bất đồng bộ giữ API `< 50ms`, tối ưu bộ nhớ Lambda `256 MB` chạy xong trong ~1,1 giây.
5. **Cost Optimization:** Tận dụng tối đa AWS Free Tier, Serverless pay-per-use và S3 Lifecycle Policy.
6. **Sustainability:** Không duy trì máy chủ nhàn rỗi (zero idle compute) cho tác vụ xuất PDF và gửi email.
