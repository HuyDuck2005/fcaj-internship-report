---
title: "Bài viết 4 (TV3 – Hà Quang Huy): 5 bài học đưa Multi-Tenant Frontend lên AWS"
date: 2026-11-28
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

## Từ Local Mock lên Production AWS (S3 + CloudFront + WAF + SES + SQS/Lambda): 5 bài học thực tế khi làm nền tảng Multi-Tenant

- **Tác giả (Nhóm GDTW – Thành viên 3):** Hà Quang Huy
- **Bài đăng đã duyệt trên AWS Study Group Vietnam (28/11/2026):** <https://www.facebook.com/groups/awsstudygroupfcj/posts/2352518148846477/>

![Kiến trúc đa tầng Multi-Tenant của AstralFood trên AWS](/images/blogs/blog-tv3-multitenant-architecture.jpg)

### Tổng quan
Trong dự án **AstralFood** (nền tảng đặt đồ ăn trực tuyến Multi-Tenant gồm 3 phân hệ **Khách hàng, Chủ quán, Quản trị viên**), phần Frontend sử dụng **React 19 + TypeScript + Vite** và triển khai qua **Amazon S3 + CloudFront**. Khi chuyển từ dữ liệu Mock local lên Production API thật trên AWS, 5 bài học thực tế sau đã giúp hệ thống vận hành mượt mà và ổn định:

### 1. S3 + CloudFront cho React SPA: Lỗi F5 `403/404` & dính cache cũ
- **Nguyên nhân:** Khi bấm `F5` ở đường dẫn con như `/merchant` hay `/orders`, CloudFront chuyển nguyên path xuống S3 khiến S3 báo không tìm thấy object (`403/404`).
- **Cách xử lý:** Cấu hình **Custom Error Responses** trên CloudFront ánh xạ mã `403` và `404` về `/index.html` với HTTP `200 OK` để React Router điều hướng phía trình duyệt.
- **Tách Distribution & Invalidation:** Nên tách riêng CloudFront cho Frontend và Backend API (tránh lỗi 403/404 thật từ API bị rewrite thành HTML). Sau mỗi lần đẩy `dist/` mới lên S3, chạy CloudFront Invalidation `/*` *(chỉ tính là 1 path trong hạn mức 1.000 path miễn phí/tháng)*.

### 2. Bỏ Base64, chuyển sang Upload ảnh trực tiếp lên S3 bằng Presigned URL
- Thay vì chuyển ảnh món ăn/logo thành chuỗi Base64 gây phình payload **~33%** và đè nặng lên EC2 + RDS (`db.t4g.micro`), Frontend gọi API xin **Presigned URL** (có xác thực JWT), dùng `HTTP PUT` đẩy ảnh thẳng lên S3 rồi lưu URL sạch vào RDS.
- **2 lỗi `403` thường gặp:** Quên bật CORS cho method `PUT` trên S3 bucket từ domain CloudFront, hoặc `Content-Type` khi trình duyệt gửi `PUT` không khớp với `Content-Type` đã ký ở Backend (`403 SignatureDoesNotMatch`).

![Luồng S3 Presigned URL, xác thực SES Sandbox & xử lý đơn bất đồng bộ](/images/blogs/blog-tv3-presigned-ses-flows.jpg)

### 3. Tối ưu trải nghiệm người dùng khi chạy Amazon SES Sandbox
- Ở môi trường thực tập, Amazon SES chạy chế độ Sandbox (chỉ gửi tới email đã xác minh). Giao diện hiển thị màn hình hướng dẫn kèm banner trạng thái (`SesVerificationBanner`), kết hợp sự kiện `focus` / `visibilitychange` và polling 4 giây để tự động mở khóa ngay khi người dùng bấm link xác nhận trong email và quay lại tab.
- Khi triển khai rộng rãi cho người dùng bên ngoài cần xin thoát Sandbox lên **Production Access** và xác thực tên miền (`DKIM`/`SPF`).

### 4. Tách tác vụ nặng qua SQS + Lambda, bọc API bằng CloudFront + WAF & Fallback
- Các tác vụ chậm (xuất hóa đơn PDF lên S3, gửi email SES) được tách bất đồng bộ qua `Amazon SQS (astralfood-orders-queue) -> AWS Lambda (Node.js 22.x)`. Toàn bộ API đi qua **CloudFront + AWS WAF HTTPS**.
- Khi Frontend deploy trước Backend (ví dụ endpoint mới `/products/top-selling`), thiết kế thêm nhánh fallback nhẹ ở Frontend giúp giao diện không bị trắng màn hình nếu gặp `404`.

### 5. Đồng bộ 3 vai trò (Multi-Tenant) & bẫy F5 nháy trang Login
- Giai đoạn MVP dùng polling phân tầng có điều kiện (4 giây cho Khách hàng theo dõi đơn, 5 giây cho Chủ quán, 8 giây cho Admin — tự dừng khi rời tab) và định hướng nâng cấp lên WebSocket/SSE khi tải lớn.
- Khắc phục lỗi nháy về trang Login khi F5 bằng cách **hydrate trạng thái đăng nhập đồng bộ từ `localStorage`** ngay lúc khởi tạo store Zustand trước khi `ProtectedRoute` kiểm tra quyền.

![Checklist đưa React SPA + AWS lên Production](/images/blogs/blog-tv3-production-checklist.jpg)

### Tài liệu AWS tham khảo
- [CloudFront Custom Error Responses](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/custom-error-pages.html)
- [Uploading objects with presigned URLs (Amazon S3)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [Moving out of the Amazon SES sandbox](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)
- [Using AWS Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
