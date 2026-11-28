---
title: "Week 10 Worklog"
date: 2026-11-27
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

## Week 10 (23/11 – 28/11/2026): Unified Lambda Refactor, Live AWS Deploy, Watermark PDF & Main Merge

### Week 10 Objectives

* Refactor into 1 SQS → 1 Unified AWS Lambda and deploy live on AWS.
* Fix S3 403, stop SES Sandbox retry loop, upgrade Watermark PDF invoice, and sync complete main branch (24 PRs).

### Tasks & Schedule

| Day | Task Description | Start Date | Completion Date | Reference |
| :-: | :--- | :-: | :-: | :--- |
| 2–3 | Gộp 2 Lambda thành 1 Lambda astralfood-order-processor chạy Promise.allSettled; viết script deploy-aws.ps1 | 23/11/2026 | 24/11/2026 | AWS Lambda SQS Docs |
| 4 | Triển khai sống S3, SES (Verified), IAM Role, Lambda Node.js 22.x & SQS Trigger trên ap-southeast-1; E2E #live-test-001 PASS | 25/11/2026 | 25/11/2026 | AWS Console |
| 5 | Hợp nhất PR #12 vào main; hoàn thiện Báo cáo thực tập có minh chứng | 26/11/2026 | 26/11/2026 | AstralFood PR #12 |
| 6 | Mở S3 Public Read invoices/* (HTTP 200); chặn vòng lặp SES MessageRejected (PR #13, 5/5 test PASS); nâng cấp hóa đơn PDF Watermark (PR #20, f3a2641) và đồng bộ nhánh main hoàn chỉnh (commit 29defa8, PR #24) | 27/11/2026 | 27/11/2026 | AWS Lambda & GitHub Main |

### Week 10 Achievements

* Full TV2 Serverless pipeline runs live on AWS ap-southeast-1 (~1.1s/order) and merged cleanly into main (24 PRs).
* Public Watermark PDF returns HTTP 200 (6.5 KB), live SES email delivered, and MessageRejected returns batchItemFailures: [].
