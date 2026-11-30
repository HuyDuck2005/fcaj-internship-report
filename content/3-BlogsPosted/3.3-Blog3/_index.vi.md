---
title: "Bài viết 3 (TV1 – Trần Lê Gia Huy): Bọc HTTPS cho Backend EC2 bằng CloudFront"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Frontend HTTPS (CloudFront), Backend EC2 HTTP: Bọc HTTPS cho API bằng CloudFront

- **Tác giả (Nhóm GDTW – Thành viên 1):** Trần Lê Gia Huy
- **Bài đăng đã duyệt trên AWS Study Group Vietnam (28/11/2026):** <https://www.facebook.com/groups/awsstudygroupfcj/posts/2352492748849017/>

![Bọc HTTPS cho Backend EC2 bằng Amazon CloudFront Custom Origin](/images/blogs/blog-tv1-cloudfront-ec2-https.jpg)

### Tổng quan bài toán
Đưa Frontend React lên **Amazon CloudFront (HTTPS)** rồi gọi sang Backend Node.js trên **Amazon EC2 (HTTP cổng 8000)** sẽ bị trình duyệt chặn ngay lỗi **Mixed Content**. Trong dự án **AstralFood** tại FCAJ (`ap-southeast-1`), thay vì dựng Application Load Balancer (ALB) tốn cố định ~$18.4/tháng (chưa tính LCU và tên miền vì ACM không cấp chứng chỉ public cho IP hay `*.compute.amazonaws.com`), nhóm đặt thêm một **CloudFront Distribution** trước EC2 để bọc HTTPS miễn phí (hoặc gộp qua Behavior `/api/*` để chạy Same-Origin, tránh CORS).

### Cấu hình cốt lõi (Custom Origin → EC2 Public DNS)
- **Origin Protocol Policy:** `HTTP only` (nhập đúng cổng ứng dụng, ví dụ `8000`).
- **Viewer Protocol Policy:** `Redirect HTTP to HTTPS`.
- **Allowed HTTP Methods:** Bật đầy đủ `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`.
- **Cache Policy:** `Managed-CachingDisabled`.
- **Origin Request Policy:** `Managed-AllViewer` (hoặc `Managed-AllViewerExceptHostHeader` nếu đứng sau Nginx).
- *Lưu ý:* CloudFront chỉ nhận domain name, không nhận IP trực tiếp. Có thể gắn Elastic IP cho EC2 để giữ cố định Public DNS (lưu ý Elastic IP gắn trên EC2 đang Stop vẫn bị tính phí Public IPv4 `$0.005/giờ`).

### 4 bẫy kỹ thuật thực tế & cách khắc phục
1. **Mất header `Authorization` (API trả 401):** Tắt cache không tự động chuyển tiếp JWT; CloudFront cũng cấm thêm lẻ `Authorization` vào Custom Origin Request Policy -> ghép `Managed-CachingDisabled` + `Managed-AllViewer`.
2. **Quên đổi Cache Policy mặc định (`CachingOptimized`):** CloudFront sẽ cache JSON của API `GET`, khiến user đặt đơn xong gọi lại vẫn thấy dữ liệu cũ hoặc lộ dữ liệu chéo giữa người dùng.
3. **Lỗi CORS và `502` / `504`:**
   - CORS lỗi dù Backend đã bật `cors()`: do quên bật method `OPTIONS` hoặc không forward header `Origin`.
   - `502 Bad Gateway`: sai port Origin hoặc app Express đang tắt/crash.
   - `504 Gateway Timeout`: Security Group chưa mở port hoặc API nặng (ví dụ gọi AI) vượt quá ngưỡng timeout mặc định 30s của CloudFront.
4. **Mở Security Group `0.0.0.0/0` cho cổng 8000 (lộ IP EC2 bypass CloudFront/WAF):**
   - Siết lớp mạng bằng Managed Prefix List `com.amazonaws.global.cloudfront.origin-facing` *(lưu ý chiếm 55/60 rule mặc định của Security Group)*.
   - Chặn distribution từ tài khoản AWS khác bằng cách chèn Custom Origin Header bí mật (`X-Origin-Verify`) và kiểm tra tại middleware Backend (sai/thiếu trả ngay `403`).

### Kiểm thử nhanh sau khi triển khai
- **Check HTTPS & không cache:** `curl -i https://<cf-domain>/api/v1/health` -> đạt `HTTP/2 200` và `x-cache: Miss from cloudfront`.
- **Check CORS & JWT:** Gửi `OPTIONS` kèm `Origin` + `Access-Control-Request-Headers: Authorization`, sau đó test `GET` kèm Bearer token.
- **Check chặn gọi trực tiếp:** Gọi `http://<ec2-ip>:8000` -> phải timeout (Security Group chặn) hoặc trả `403` (middleware chặn).

### Giới hạn & Lộ trình lên Production
Phù hợp tối ưu chi phí cho đồ án sinh viên (tận dụng Always Free 1 TB & 10 triệu request/tháng của CloudFront), nhưng có 2 giới hạn: chặng `CloudFront -> EC2` vẫn là HTTP (chưa end-to-end TLS) và 1 EC2 ở Public Subnet là Single Point of Failure. Khi lên Production cần chuyển sang **Private Subnet + ALB gắn chứng chỉ ACM (Custom Domain) + Auto Scaling + WAF**.

### Tài liệu AWS tham khảo
- [CloudFront Custom Origins (EC2)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html)
- [Managed Origin Request Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html)
- [Managed Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html)
- [CloudFront Managed Prefix List](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/LocationsOfEdgeServers.html)
