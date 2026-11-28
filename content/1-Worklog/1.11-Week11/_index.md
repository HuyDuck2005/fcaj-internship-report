---
title: "Week 11 Worklog"
date: 2026-11-27
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

## Week 11 (30/11 – 05/12/2026): Full-System 3-Role Regression & QA Testing (TV1–TV2–TV3)

### Week 11 Objectives

* Run full 3-role regression QA (Customer, Merchant, Admin) on the live CloudFront web app.
* Audit IAM Least Privilege, CloudWatch Logs, Free Tier costs, and finalize technical docs.

### Tasks & Schedule

| Day | Task Description | Start Date | Completion Date | Reference |
| :-: | :--- | :-: | :-: | :--- |
| 2–4 | Kiểm thử E2E 3 vai trò trên https://dl2uzojz50nh6.cloudfront.net (xác thực SES tự động, đa chủ quán multi-tenant, Admin phê duyệt quán mới isActive=false, upload S3 thật, FREESHIP, polling realtime & tải PDF từ InvoiceModal) | 30/11/2026 | 02/12/2026 | AstralFood CloudFront |
| 5–6 | Rà soát CloudWatch Logs, phân quyền IAM Least Privilege, đối soát AWS Billing và hoàn thiện bài Workshop FCAJ | 03/12/2026 | 04/12/2026 | CloudWatch & IAM |

### Week 11 Achievements

* Confirmed 100% end-to-end stability on main (commit 29defa8) across CloudFront, Backend RDS, and AWS Serverless.
* Completed demo script, technical documentation, and FCAJ Serverless Workshop guide.
