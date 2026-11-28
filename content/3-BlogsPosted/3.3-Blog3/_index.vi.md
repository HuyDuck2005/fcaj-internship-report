---
title: "Bài viết 3: Chặn lặp SES & PDF Watermark"
date: 2026-11-27
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Chặn vòng lặp retry Amazon SES Sandbox (`MessageRejected`) và tạo hóa đơn PDF có Watermark bằng PDFKit

### 1. Bài học từ CloudWatch Logs: Phân loại lỗi tạm thời vs lỗi cố định
Khi chạy thật trên AWS, các đơn thử nghiệm cũ gửi tới địa chỉ `customer@gmail.com` (chưa xác minh trong SES Sandbox) bị SES trả lỗi `MessageRejected`. Nếu đẩy lỗi này vào `batchItemFailures`, SQS sẽ retry lặp lại vô hạn.

**Cách xử lý:** Bổ sung hàm `isNonRetryableSesError(err)` kiểm tra mã `MessageRejected` hoặc chuỗi `Email address is not verified`, ghi cảnh báo `[SES][SKIPPED]` lên CloudWatch và trả về `batchItemFailures: []` (trong khi các lỗi mạng/throttling tạm thời vẫn được SQS retry bình thường).

### 2. Nâng cấp hóa đơn PDF điện tử có Watermark không cần thư viện nặng
Sử dụng trực tiếp đồ họa vector của **PDFKit** trên AWS Lambda (`invoiceService.js`) để vẽ banner chuyển sắc Solar Starburst, logo ngôi sao 8 cánh, bảng món ăn sọc nền, con dấu điện tử `PAID / COMPLETED` và **Watermark chéo mờ `ASTRALFOOD`** trên mọi trang (kích thước gọn chỉ ~6,5 KB).

![Mẫu hóa đơn PDF có Watermark](/images/proposal/invoice-watermark-preview.png)

- **Mã nguồn thực tế:** `lambda-workers/order-processor/` tại <https://github.com/KiroYHR/astral-food>
