---
title: "Bài viết 2: Quản trị chi phí AWS & 5 bẫy cháy Credit"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Quản trị chi phí AWS cho đồ án sinh viên: 5 bẫy "cháy credit" ngầm và cách giữ hệ thống Serverless dưới 1 USD/tháng

- **Tác giả (Nhóm GDTW – Thành viên 2):** Vũ Huy Đức
- **Bài đăng đã duyệt trên AWS Study Group Vietnam (29/11/2026):** <https://www.facebook.com/share/p/1CmeH7PhbR/>

![Quản trị chi phí AWS: 5 bẫy cháy Credit & Dự toán Serverless 5.000 đơn/tháng](/images/blogs/blog2-cost-optimization-aws.png)

### 5 bẫy chi phí ngầm hay gặp ở đồ án sinh viên (`ap-southeast-1`)
1. **NAT Gateway chạy nhàn rỗi (`~$32+/tháng`):** Tính phí cố định `~$0.045/giờ` dù không có lưu lượng -> xong lab VPC phải xóa NAT Gateway ngay trước khi giải phóng Elastic IP.
2. **Elastic IP gắn EC2 đang Stop (`$0.005/giờ`):** AWS tính phí mọi Public IPv4 kể cả khi tắt máy -> chỉ cấp IP tĩnh khi thật sự cần.
3. **CloudWatch Logs lưu vĩnh viễn (`Never expire`):** Mặc định không tự xóa log -> luôn chỉnh **Log Retention** về `7 – 14 ngày` ngay khi tạo Lambda để tránh vượt Free Tier 5 GB.
4. **Vòng lặp Retry vô hạn `SQS <-> Lambda`:** Khi Amazon SES Sandbox trả lỗi cố định `MessageRejected`, nếu đẩy lại vào `batchItemFailures` sẽ đốt hàng nghìn lượt gọi Lambda -> phân loại lỗi cố định, ghi `WARN [SES][SKIPPED]` và trả `batchItemFailures: []`.
5. **Mở thêm EC2 Worker chạy 24/7 cho tác vụ nền:** Tốn `$15 – $30/tháng` chỉ để chờ xuất PDF/gửi mail, trong khi **AWS Lambda + SQS** chỉ tính tiền theo mili-giây thực thi.

### Dự toán chi phí Serverless cho 5.000 đơn hàng/tháng
- **AWS Lambda (256 MB, ~1,1s/đơn), Amazon SQS & CloudWatch Logs (14 ngày):** `$0.00` *(AWS Free Tier)*.
- **Amazon S3 (PDF 6,5 KB):** `~$0.05/tháng` *(khuyến nghị bật S3 Lifecycle 90 ngày Standard-IA / 365 ngày Glacier IR khi lên Production)*.
- **Amazon SES:** `~$0.00 – $0.50/tháng`.
- **Tổng chi phí ước tính:** **`~$0.05 – $0.55 / tháng`** (tiết kiệm **> 95%** so với EC2 24/7), luôn kết hợp cảnh báo **AWS Budgets** ở ngưỡng `$5` và `$10`.
