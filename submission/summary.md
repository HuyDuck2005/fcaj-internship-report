# AstralFood – Event-Driven Serverless Order & Watermarked PDF Invoicing on AWS

## 1. Student & Internship Information
- **Full Name:** Vũ Huy Đức (Vu Huy Duc) – MSSV `2302700303`
- **University:** University of Management and Technology Ho Chi Minh City (UMT) – Software Engineering (SE)
- **Phone / Email:** `0389849882` | `vuhuyduc1234dn@gmail.com`
- **Program & Supervisor:** First Cloud AI Journey (FCAJ) – AWS Vietnam | Supervisor: Mr. Lữ Hoàn Thiện (`0986479292`, `thienlh@awsfcaj.com`)
- **Internship Duration:** `21/09/2026 – 21/12/2026` (3 months / 12 weeks)
- **Role:** Member 2 (TV2) – Orders Engine, Analytics & AWS Event-Driven Serverless Pipeline

## 2. Project & Personal Workshop Summary
**AstralFood** is a multi-role Food Ordering & E-Commerce platform deployed on **AWS `ap-southeast-1` (Singapore)** (24 merged Pull Requests on `main` commit `29defa8`).

My personal Workshop and production module solves post-order latency, invoice reliability, and SES Sandbox retry loops using **6 AWS services**:
1. **Amazon SQS (`astralfood-orders-queue`):** Decouples the ACID Order API (`< 50ms`) from heavy PDF/email generation. *(Production / IaC recommendation included in `astralfood-serverless-cfn.yaml`: Dead-Letter Queue with `maxReceiveCount = 3` and `VisibilityTimeout = 180s`.)*
2. **AWS Lambda (`astralfood-order-processor`, Node.js 22.x, 256 MB, 30s):** Unified consumer running `Promise.allSettled` + `ReportBatchItemFailures` (eliminates Competing Consumers conflicts).
3. **Amazon S3 (`astralfood-invoices-<account-id>`):** Stores A4 Solar Starburst PDF invoices with diagonal `ASTRALFOOD` watermark & `PAID / COMPLETED` digital stamp; scoped `PublicReadInvoicesOnly` policy on `invoices/*` (HTTP 200, 100% ACLs blocked). *(Production / IaC recommendation: S3 Lifecycle transition to Standard-IA at 90d & Glacier IR at 365d.)*
4. **Amazon SES:** Sends XSS-safe HTML emails for all 6 order statuses with `isNonRetryableSesError` guard skipping permanent Sandbox `MessageRejected` errors (`batchItemFailures: []`).
5. **AWS IAM:** Least-Privilege Execution Role (`astralfood-order-processor-role`) scoped strictly to SQS consume, S3 `PutObject` on `invoices/*`, and SES `SendEmail` — zero hardcoded credentials.
6. **Amazon CloudWatch:** Live execution logs (`/aws/lambda/astralfood-order-processor`) and latency metrics (~1.1s/order). *(Production / IaC recommendation: CloudWatch Error & DLQ Alarms.)*

## 3. Live Production, Community Blog & Verification Proof
- **Live Internship Report Website (GitHub Pages):** <https://huyduck2005.github.io/fcaj-internship-report/>
- **Live Web App (CloudFront):** <https://dl2uzojz50nh6.cloudfront.net>
- **Approved AWS Study Group VN Blog Posts (Personal):**
  1. *SQS + Lambda + SES Sandbox (3 Serverless Pitfalls):* <https://www.facebook.com/groups/awsstudygroupfcj/posts/2353307685434190/>
  2. *AWS Cost Optimization (5 Credit Traps & Serverless < $1/month):* <https://www.facebook.com/share/p/1CmeH7PhbR/>
- **Source Code Repository (`main` `29defa8`):** <https://github.com/KiroYHR/astral-food>
- **Automated Tests:** Backend TV2 Integration `15/15 PASS`, Lambda Unit Tests `5/5 PASS`, TypeScript `0 errors`.
- **Architecture Diagram XML & Demo Video:** `astralfood-architecture.xml` and `AstralFood_Live_Demo_VuHuyDuc.mp4` (included in this submission folder).

## 4. Cost Estimation & Optimization (AWS Pricing Calculator)
- **Intern / Dev Tier (5,000 orders/month):** **~$0.05 – $0.55 / month** (Lambda, SQS, CloudWatch within AWS Free Tier).
- **Growth Tier (50,000 orders/month):** **~$5.30 / month** with Serverless pay-per-use & S3 Lifecycle transitions (`STANDARD_IA` at 90d, `GLACIER_IR` at 365d).
