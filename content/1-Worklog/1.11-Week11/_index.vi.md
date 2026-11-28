---
title: "Worklog Tuần 11"
date: 2026-11-27
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

## Tuần 11 (30/11 – 05/12/2026): Kiểm thử hồi quy & QA toàn hệ thống 3 vai trò (TV1–TV2–TV3)

### Mục tiêu tuần 11

* Phối hợp nhóm kiểm thử hồi quy 3 vai trò (Customer, Merchant, Admin) trên giao diện CloudFront.
* Rà soát bảo mật IAM Least Privilege, CloudWatch Logs, chi phí Free Tier và hoàn thiện tài liệu kỹ thuật.

### Các công việc đã triển khai

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :-: | :--- | :-: | :-: | :--- |
| 2–4 | Kiểm thử E2E 3 vai trò trên https://dl2uzojz50nh6.cloudfront.net (xác thực SES tự động, đa chủ quán multi-tenant, Admin phê duyệt quán mới isActive=false, upload S3 thật, FREESHIP, polling realtime & tải PDF từ InvoiceModal) | 30/11/2026 | 02/12/2026 | AstralFood CloudFront |
| 5–6 | Rà soát CloudWatch Logs, phân quyền IAM Least Privilege, đối soát AWS Billing và hoàn thiện bài Workshop FCAJ | 03/12/2026 | 04/12/2026 | CloudWatch & IAM |

### Kết quả đạt được tuần 11

* Xác nhận toàn hệ thống vận hành ổn định 100% trên nhánh main (commit 29defa8) từ Frontend CloudFront đến Backend RDS và AWS Serverless.
* Hoàn thiện kịch bản demo, tài liệu kỹ thuật và bài thực hành Workshop Serverless sẵn sàng nghiệm thu.
