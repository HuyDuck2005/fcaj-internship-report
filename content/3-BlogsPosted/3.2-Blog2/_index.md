---
title: "Article 2: AWS Deploy & Scoped S3 Policy"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Automated AWS Lambda Deployment, Least-Privilege IAM & Scoped S3 Public Read (`invoices/*`)

To keep deployments reproducible on **AWS `ap-southeast-1`**, I authored `lambda-workers/deploy-aws.ps1` and `lambda-workers/README.md`.

### Security Highlights
- **Least-Privilege Execution Role (`astralfood-order-processor-role`):** Grants only `sqs:ReceiveMessage/DeleteMessage/GetQueueAttributes`, `s3:PutObject` on `invoices/*`, and `ses:SendEmail` — zero hardcoded AWS keys.
- **Scoped S3 Public Read:** Keeps both ACL blocks enabled while applying `PublicReadInvoicesOnly` (`s3:GetObject` strictly on `invoices/*`), turning `403 Forbidden` into clean **HTTP 200** PDF downloads without exposing the rest of the bucket.

- **Source:** `lambda-workers/README.md` & `lambda-workers/deploy-aws.ps1` at <https://github.com/KiroYHR/astral-food>
