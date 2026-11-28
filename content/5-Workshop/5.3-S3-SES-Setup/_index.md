---
title: "S3 & Amazon SES Setup"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## Amazon S3 (Scoped Public Read + Lifecycle) & Amazon SES Setup

### 1. Create Invoice S3 Bucket & Apply Scoped Bucket Policy (`invoices/*`)
- Create `astralfood-invoices-722769295479` in `ap-southeast-1`.
- Keep both ACL block settings ON, disable the two Bucket Policy blocks, and attach `PublicReadInvoicesOnly` ([download JSON](/files/s3-public-read-invoices-policy.json)):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadInvoicesOnly",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::astralfood-invoices-722769295479/invoices/*"
    }
  ]
}
```

### 2. Configure S3 Lifecycle Policy for Cost Optimization
Transition older invoices to **S3 Standard-IA** after 90 days and **S3 Glacier Instant Retrieval** after 365 days ([download JSON](/files/s3-lifecycle-invoices.json)):
```bash
aws s3api put-bucket-lifecycle-configuration   --bucket astralfood-invoices-722769295479   --lifecycle-configuration file://s3-lifecycle-invoices.json   --region ap-southeast-1
```

### 3. Verify Amazon SES Email Identity (`ap-southeast-1`)
```bash
aws ses verify-email-identity   --email-address vuhuyduc1234dn@gmail.com   --region ap-southeast-1
```
Open Gmail and click the AWS verification link until status shows **Verified**.
