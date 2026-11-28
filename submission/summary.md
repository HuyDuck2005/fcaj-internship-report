# AstralFood – Event-Driven Serverless Order & Watermarked PDF Invoicing on AWS

## 1. Student & Internship Information
- **Full Name:** Vũ Huy Đức (Vu Huy Duc) – MSSV `2302700303`
- **University:** University of Management and Technology Ho Chi Minh City (UMT) – Software Engineering (SE)
- **Phone / Email:** `0389849882` | `vuhuyduc1234dn@gmail.com`
- **Program & Supervisor:** First Cloud AI Journey (FCAJ) – AWS Vietnam | Supervisor: Mr. Lữ Hoàn Thiện (`0986479292`, `thienlh@awsfcaj.com`)
- **Internship Duration:** `21/09/2026 – 21/12/2026` (3 months / 12 weeks)
- **Role:** Member 2 (TV2) – Orders Engine, Analytics & AWS Event-Driven Serverless Pipeline

## 2. Project & Personal Workshop Summary
**AstralFood** is a multi-role Food Ordering & E-Commerce platform deployed on **AWS `ap-southeast-1` (Singapore)** (Account `722769295479`, 24 merged Pull Requests on `main` commit `29defa8`).

My personal Workshop and production module solves post-order latency, invoice reliability, and SES Sandbox retry loops using **6 AWS services**:
1. **Amazon SQS (+ Dead-Letter Queue):** Decouples the ACID Order API (`< 50ms`) from heavy PDF/email generation.
2. **AWS Lambda (`astralfood-order-processor`, Node.js 22.x):** Unified consumer running `Promise.allSettled` + `ReportBatchItemFailures` (eliminates Competing Consumers conflicts).
3. **Amazon S3 (`astralfood-invoices-722769295479`):** Stores A4 Solar Starburst PDF invoices with diagonal `ASTRALFOOD` watermark & `PAID / COMPLETED` digital stamp; scoped `PublicReadInvoicesOnly` policy on `invoices/*` + S3 Lifecycle cost optimization.
4. **Amazon SES:** Sends XSS-safe HTML emails for all 6 order statuses with `isNonRetryableSesError` guard skipping permanent Sandbox `MessageRejected` errors (`batchItemFailures: []`).
5. **AWS IAM:** Least-Privilege Execution Role (`astralfood-order-processor-role`) with zero hardcoded credentials.
6. **Amazon CloudWatch:** Execution logs, latency metrics (~1.1s/order), and error/DLQ Alarms.

## 3. Live Production & Verification Proof
- **Live Web App (CloudFront):** <https://dl2uzojz50nh6.cloudfront.net>
- **Live Public Watermarked PDF Invoice (HTTP 200, 6,516 bytes):** <https://astralfood-invoices-722769295479.s3.ap-southeast-1.amazonaws.com/invoices/INV-live-test-001.pdf>
- **Source Code Repository (`main` `29defa8`):** <https://github.com/KiroYHR/astral-food>
- **Automated Tests:** Backend TV2 Integration `15/15 PASS`, Lambda Unit Tests `5/5 PASS`, TypeScript `0 errors`.
- **Architecture Diagram XML:** `astralfood-architecture.xml` (included in this submission folder).

## 4. Cost Estimation & Optimization (AWS Pricing Calculator)
- **Intern / Dev Tier (5,000 orders/month):** **~$0.05 – $0.55 / month** (Lambda, SQS, CloudWatch within AWS Free Tier).
- **Growth Tier (50,000 orders/month):** **~$5.30 / month** with Serverless pay-per-use & S3 Lifecycle transitions (`STANDARD_IA` at 90d, `GLACIER_IR` at 365d).
