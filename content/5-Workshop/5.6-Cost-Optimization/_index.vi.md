---
title: "Dự toán & Tối ưu chi phí"
date: 2026-11-28
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Dự toán chi phí (AWS Pricing Calculator) & Chiến lược tối ưu

### 1. Bảng dự toán chi phí chi tiết tại vùng `ap-southeast-1` (Singapore)
*(Ước tính theo **AWS Pricing Calculator** cho 3 kịch bản tải thực tế của phân hệ Serverless TV2)*

| Dịch vụ AWS | Quy mô Thực tập / Dev (5.000 đơn/tháng) | Quy mô Startup (50.000 đơn/tháng) | Quy mô Mở rộng (500.000 đơn/tháng) |
| :--- | :---: | :---: | :---: |
| **AWS Lambda** (256 MB, ~1,1s/đơn) | $0,00 *(Free Tier 1M req & 400k GB-s)* | $0,00 *(Free Tier)* | $2,10 |
| **Amazon SQS (+ DLQ)** (2 req/đơn) | $0,00 *(Free Tier 1M req)* | $0,00 *(Free Tier)* | $0,40 |
| **Amazon S3** (PDF 6,5 KB + PUT/GET) | ~$0,05 | ~$0,30 | ~$2,80 |
| **Amazon SES** ($0,10 / 1.000 email) | ~$0,50 *(hoặc $0,00 khi test)* | $5,00 | $47,50 |
| **Amazon CloudWatch** (Logs + 1 Alarm) | $0,00 *(Free Tier 5 GB & 10 Alarms)* | $0,00 *(Free Tier)* | $0,50 |
| **Tổng chi phí ước tính / tháng** | **~$0,05 – $0,55 / tháng** | **~$5,30 / tháng** | **~$53,30 / tháng** |

### 2. Chiến lược tối ưu chi phí vận hành (Cost Optimization)
1. **Kiến trúc Serverless Pay-per-use:** Loại bỏ hoàn toàn chi phí máy chủ chờ (EC2 idle ~$15–$30/tháng) cho tác vụ xuất PDF và gửi email.
2. **Tối ưu cấu hình bộ nhớ Lambda (`256 MB`):** Cân bằng giữa tốc độ render PDFKit (~1,1s) và đơn giá GB-second.
3. **S3 Lifecycle Policy ([s3-lifecycle-invoices.json](/files/s3-lifecycle-invoices.json)):** Tự động chuyển hóa đơn cũ trên 90 ngày sang `STANDARD_IA` (giảm ~45% phí lưu trữ) và trên 365 ngày sang `GLACIER_IR` (giảm ~80%).
4. **Chặn vòng lặp Retry SQS (`isNonRetryableSesError`):** Triệt tiêu hàng nghìn lượt gọi Lambda & ghi CloudWatch Logs lãng phí khi gặp email chưa xác minh trên SES Sandbox.
5. **AWS Budgets & Dọn dẹp sau thực hành:** Đặt cảnh báo ngân sách 5 USD và dọn sạch tài nguyên thử nghiệm theo mục [5.7 Dọn dẹp tài nguyên](../5.7-Cleanup/).
