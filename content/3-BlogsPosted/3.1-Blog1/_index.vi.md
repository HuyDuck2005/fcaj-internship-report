---
title: "Bài viết 1: 1 SQS → 1 Unified Lambda"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## Tối ưu kiến trúc Event-Driven Serverless: Từ 2 Lambda tách rời sang 1 Unified Lambda với `Promise.allSettled`

Khi xây dựng luồng xử lý hậu kỳ cho nền tảng đặt đồ ăn **AstralFood**, mỗi đơn hàng cần thực hiện hai tác vụ độc lập: **tạo hóa đơn PDF lưu Amazon S3** và **gửi email thông báo qua Amazon SES**.

### Vấn đề của mô hình 1 SQS → 2 Lambda tách rời
- **Amazon SQS** hoạt động theo cơ chế *Competing Consumers*: mỗi thông điệp chỉ được giao cho **1 consumer duy nhất**.
- Nếu gắn cả `invoice-generator` và `notification-sender` vào cùng hàng đợi `astralfood-orders-queue`, mỗi đơn hàng sẽ bị chia ngẫu nhiên — có đơn chỉ tạo PDF mà không có email, hoặc ngược lại.

### Giải pháp hợp nhất với `Promise.allSettled` & `ReportBatchItemFailures`
- Hợp nhất thành một hàm Lambda duy nhất (`astralfood-order-processor`, Runtime **Node.js 22.x**), tách rõ mô-đun `normalizeOrder.js`, `invoiceService.js` và `notificationService.js`.
- Dùng `Promise.allSettled([processInvoice(orderData), processNotification(orderData)])` để hai tác vụ chạy song song và cô lập lỗi: nếu một nhánh lỗi tạm thời, nhánh còn lại vẫn hoàn tất.
- Bật **Report batch item failures** trên SQS Trigger để chỉ trả `itemIdentifier` của đúng bản ghi gặp lỗi tạm thời.

- **Bài đăng đã duyệt trên AWS Study Group Vietnam:** <https://www.facebook.com/groups/awsstudygroupfcj/posts/2353307685434190/>
- **Tài liệu gốc trong dự án:** `docs/BAO_CAO_KIEN_TRUC_SERVERLESS_TV2.md` tại <https://github.com/KiroYHR/astral-food>
