---
title: "Article 4 (TV3 – Ha Quang Huy): 5 Lessons Deploying a Multi-Tenant SPA on AWS"
date: 2026-11-28
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

## From Local Mock to Production AWS (S3 + CloudFront + WAF + SES + SQS/Lambda): 5 Real-World Lessons Building a Multi-Tenant Platform

- **Author (Team GDTW – Member 3):** Ha Quang Huy
- **Approved Post on AWS Study Group Vietnam (28/11/2026):** <https://www.facebook.com/groups/awsstudygroupfcj/posts/2352518148846477/>

![AstralFood Multi-Tenant Architecture on AWS](/images/blogs/blog-tv3-multitenant-architecture.jpg)

### Overview
In **AstralFood** (a Multi-Tenant food ordering platform with 3 isolated roles: **Customer, Merchant, Admin**), the Frontend is built with **React 19 + TypeScript + Vite** and delivered via **Amazon S3 + CloudFront**. Transitioning from local mocks to live AWS Production APIs revealed 5 high-impact engineering lessons:

### 1. S3 + CloudFront for React SPA: F5 `403/404` & Stale Cache Traps
- **Root Cause:** Refreshing sub-routes like `/merchant` or `/orders` forwards the path to S3, which returns `403/404` because no matching object key exists.
- **Fix:** Configure CloudFront **Custom Error Responses** mapping `403` and `404` to `/index.html` (`200 OK`) so React Router handles client-side routing. Keep Frontend and Backend API CloudFront distributions separate so real API errors are never rewritten into HTML, and invalidate `/*` *(counts as 1 path out of 1,000 free/month)* after each deploy.

### 2. Replacing Base64 with Direct-to-S3 Presigned URL Uploads
- Avoids ~33% Base64 payload bloat on EC2 and `db.t4g.micro` RDS. The browser requests a JWT-authenticated **Presigned URL**, uploads directly to S3 via `HTTP PUT`, and saves the clean S3 URL to RDS.
- **Two common `403` pitfalls:** Missing S3 CORS `PUT` rules for the CloudFront origin, or mismatched `Content-Type` headers causing `403 SignatureDoesNotMatch`.

![Direct-to-S3 Presigned URL, SES Sandbox UX & Async Order Processing Flows](/images/blogs/blog-tv3-presigned-ses-flows.jpg)

### 3. Smooth User Experience Under AWS SES Sandbox
- Displays a clear verification guide and `SesVerificationBanner` while listening to browser `focus` / `visibilitychange` events plus 4-second polling to auto-unlock once the user confirms their email link. Production launch requires requesting **SES Production Access** with `DKIM`/`SPF` domain authentication.

### 4. Offloading Heavy Jobs to SQS + Lambda, CloudFront + WAF & Safe Fallbacks
- Moves PDF generation and email delivery off EC2 into `Amazon SQS -> AWS Lambda (Node.js 22.x)` while protecting APIs behind **CloudFront + AWS WAF HTTPS**. Frontend includes lightweight `404` fallbacks so independent Frontend/Backend deployments never break UI cards.

### 5. Multi-Tenant State Sync & Preventing F5 Login Flash
- Uses role-tiered conditional polling (4s Customer, 5s Merchant, 8s Admin, paused on hidden tabs) for MVP—upgradable to WebSocket/SSE at scale—and **hydrates Zustand auth state synchronously from `localStorage`** before `ProtectedRoute` evaluates JWT permissions.

![React SPA + AWS Production Checklist](/images/blogs/blog-tv3-production-checklist.jpg)

### AWS Documentation References
- [CloudFront Custom Error Responses](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/custom-error-pages.html)
- [Uploading objects with presigned URLs (Amazon S3)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [Moving out of the Amazon SES sandbox](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)
- [Using AWS Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
