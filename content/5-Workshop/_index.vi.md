---
title: "Workshop"
date: 2026-11-28
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Workshop cÃ¡ nhÃ¢n: XÃ¢y dá»±ng luá»“ng xá»­ lÃ½ Ä‘Æ¡n hÃ ng & HÃ³a Ä‘Æ¡n PDF Serverless trÃªn AWS

### Tá»•ng quan & GiÃ¡ trá»‹ thá»±c táº¿
Workshop nÃ y lÃ  **sáº£n pháº©m cÃ¡ nhÃ¢n do chÃ­nh em tá»± thiáº¿t káº¿, láº­p trÃ¬nh, kiá»ƒm thá»­ vÃ  triá»ƒn khai thá»±c táº¿** trÃªn tÃ i khoáº£n AWS vÃ¹ng **`ap-southeast-1` (Singapore)** thuá»™c dá»± Ã¡n **AstralFood** (khÃ´ng sao chÃ©p workshop máº«u). Giáº£i phÃ¡p sá»­ dá»¥ng **06 dá»‹ch vá»¥ AWS** (**Amazon SQS + DLQ, AWS Lambda Node.js 22.x, Amazon S3, Amazon SES, Amazon CloudWatch vÃ  AWS IAM Least Privilege**) Ä‘á»ƒ giáº£i quyáº¿t bÃ i toÃ¡n háº­u ká»³ Ä‘Æ¡n hÃ ng thÆ°Æ¡ng máº¡i Ä‘iá»‡n tá»­:
- **TÃ¡ch táº£i báº¥t Ä‘á»“ng bá»™:** API Ä‘áº·t Ä‘Æ¡n tráº£ káº¿t quáº£ `< 50ms` nhá» Ä‘áº©y sá»± kiá»‡n vÃ o `astralfood-orders-queue`.
- **Xá»­ lÃ½ song song an toÃ n:** Má»™t hÃ m AWS Lambda há»£p nháº¥t (`astralfood-order-processor`) cháº¡y Ä‘á»“ng thá»i táº¡o hÃ³a Ä‘Æ¡n PDF A4 Solar Starburst cÃ³ Watermark lÃªn S3 vÃ  gá»­i email HTML 6 tráº¡ng thÃ¡i qua SES báº±ng `Promise.allSettled` + `ReportBatchItemFailures`.
- **Chá»‹u lá»—i thÃ´ng minh & tá»‘i Æ°u chi phÃ­:** Bá» qua lá»—i cá»‘ Ä‘á»‹nh SES Sandbox `MessageRejected` trÃ¡nh láº·p retry vÃ´ háº¡n, thiáº¿t láº­p S3 Lifecycle tá»‘i Æ°u chi phÃ­ lÆ°u trá»¯ vÃ  giÃ¡m sÃ¡t báº±ng CloudWatch Alarms.

### Minh chá»©ng sáº£n pháº©m cháº¡y thá»±c táº¿ (Live Demo & Video)
- **Web Production (CloudFront):** <https://dl2uzojz50nh6.cloudfront.net>
- **Link hÃ³a Ä‘Æ¡n PDF Watermark sá»‘ng trÃªn S3 (HTTP 200, 6.516 bytes):** <https://astralfood-invoices-722769295479.s3.ap-southeast-1.amazonaws.com/invoices/INV-live-test-001.pdf>
- **MÃ£ nguá»“n dá»± Ã¡n:** <https://github.com/KiroYHR/astral-food/tree/main/lambda-workers/order-processor>
- **Video Demo thá»±c táº¿ (MP4):** [Táº£i xuá»‘ng Video Demo](/videos/AstralFood_Live_Demo_VuHuyDuc.mp4)

<video controls poster="/images/proposal/architecture-serverless.png" width="100%" style="max-width:860px;border-radius:10px;border:1px solid #d1d5db;margin:10px 0 18px 0;">
  <source src="/videos/AstralFood_Live_Demo_VuHuyDuc.mp4" type="video/mp4">
  TrÃ¬nh duyá»‡t khÃ´ng há»— trá»£ phÃ¡t video trá»±c tiáº¿p. Vui lÃ²ng táº£i vá» táº¡i liÃªn káº¿t phÃ­a trÃªn.
</video>

### Tá»‡p Ä‘Ã­nh kÃ¨m & Script triá»ƒn khai (Attachments)
| Tá»‡p Ä‘Ã­nh kÃ¨m | MÃ´ táº£ | Táº£i xuá»‘ng |
| :--- | :--- | :---: |
| `astralfood-architecture.xml` | SÆ¡ Ä‘á»“ kiáº¿n trÃºc AWS chuáº©n draw.io XML (dÃ¹ng AWS4 Architecture Icons) | [Táº£i XML](/files/astralfood-architecture.xml) |
| `astralfood-serverless-cfn.yaml` | AWS CloudFormation Template dá»±ng trá»n bá»™ SQS + DLQ + S3 + IAM Role + Lambda | [Táº£i YAML](/files/astralfood-serverless-cfn.yaml) |
| `deploy-aws.ps1` | Script PowerShell tá»± Ä‘á»™ng Ä‘Ã³ng gÃ³i & triá»ƒn khai Lambda lÃªn AWS `ap-southeast-1` | [Táº£i Script](/files/deploy-aws.ps1) |
| `Dockerfile` & `docker-compose.yml` | ÄÃ³ng gÃ³i Backend Node.js/TypeScript + Prisma & PostgreSQL 15 | [Dockerfile](/files/Dockerfile) / [Compose](/files/docker-compose.yml) |
| `s3-public-read-invoices-policy.json` | S3 Bucket Policy má»Ÿ quyá»n Ä‘á»c cÃ´ng khai riÃªng cho `invoices/*` | [Táº£i JSON](/files/s3-public-read-invoices-policy.json) |
| `s3-lifecycle-invoices.json` | S3 Lifecycle Policy chuyá»ƒn hÃ³a Ä‘Æ¡n cÅ© sang Standard-IA & Glacier IR | [Táº£i JSON](/files/s3-lifecycle-invoices.json) |
| `lambda-execution-role-policy.json` | IAM Inline Policy tá»‘i thiá»ƒu (Least Privilege) cho Lambda Execution Role | [Táº£i JSON](/files/lambda-execution-role-policy.json) |

### Má»¥c lá»¥c Workshop
1. [Tá»•ng quan kiáº¿n trÃºc & AWS Well-Architected](5.1-Workshop-overview/)
2. [Äiá»u kiá»‡n tiÃªn quyáº¿t & IAM Least Privilege](5.2-Prerequiste/)
3. [Cáº¥u hÃ¬nh Amazon S3 (Public Read `invoices/*` + Lifecycle) & Amazon SES](5.3-S3-SES-Setup/)
4. [Triá»ƒn khai Unified AWS Lambda, SQS Trigger & DLQ](5.4-Lambda-SQS-Deploy/)
5. [Kiá»ƒm thá»­ E2E, GiÃ¡m sÃ¡t CloudWatch Alarms & Troubleshooting](5.5-Testing-Observability/)
6. [Dá»± toÃ¡n & Tá»‘i Æ°u chi phÃ­ (AWS Pricing Calculator)](5.6-Cost-Optimization/)
7. [Dá»n dáº¹p tÃ i nguyÃªn (Clean-up)](5.7-Cleanup/)
