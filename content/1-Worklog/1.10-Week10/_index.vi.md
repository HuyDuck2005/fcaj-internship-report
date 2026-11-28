---
title: "Worklog Tuần 10"
date: 2026-11-27
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

## Tuần 10 (23/11 – 28/11/2026): Unified Lambda, Deploy thật AWS, Watermark PDF & Hợp nhất main

### Mục tiêu tuần 10

* Tối ưu kiến trúc thành 1 SQS → 1 Unified AWS Lambda và triển khai chạy thật trên AWS.
* Khắc phục triệt để lỗi S3 403, SES Sandbox retry loop, nâng cấp hóa đơn PDF Watermark và hợp nhất hoàn chỉnh nhánh main (24 PRs).

### Các công việc đã triển khai

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :-: | :--- | :-: | :-: | :--- |
| 2–3 | Gộp 2 Lambda thành 1 Lambda astralfood-order-processor chạy Promise.allSettled; viết script deploy-aws.ps1 | 23/11/2026 | 24/11/2026 | AWS Lambda SQS Docs |
| 4 | Triển khai sống S3, SES (Verified), IAM Role, Lambda Node.js 22.x & SQS Trigger trên ap-southeast-1; E2E #live-test-001 PASS | 25/11/2026 | 25/11/2026 | AWS Console |
| 5 | Hợp nhất PR #12 vào main; hoàn thiện Báo cáo thực tập có minh chứng | 26/11/2026 | 26/11/2026 | AstralFood PR #12 |
| 6 | Mở S3 Public Read invoices/* (HTTP 200); chặn vòng lặp SES MessageRejected (PR #13, 5/5 test PASS); nâng cấp hóa đơn PDF Watermark (PR #20, f3a2641) và đồng bộ nhánh main hoàn chỉnh (commit 29defa8, PR #24) | 27/11/2026 | 27/11/2026 | AWS Lambda & GitHub Main |

### Kết quả đạt được tuần 10

* Toàn bộ luồng Serverless TV2 chạy thật ổn định trên AWS ap-southeast-1 (~1,1 giây/đơn) và đã hợp nhất hoàn chỉnh vào nhánh main (24 Pull Requests).
* Hóa đơn PDF Watermark tải công khai HTTP 200 (6,5 KB), email SES thật và MessageRejected trả batchItemFailures: [] sạch lỗi lặp.
