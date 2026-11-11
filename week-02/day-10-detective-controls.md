# Day 10: Detective controls

11 November 2026 (Wednesday) · Week 2 · SAA-C03 Domain 1 wrap

CloudTrail records who made which API call (management vs data events, trails to S3, an organization trail). Config tracks resource configuration state and history, plus compliance rules, with auto-remediation via Systems Manager. GuardDuty is threat detection from CloudTrail, VPC Flow Logs and DNS logs, with a 30-day free trial. Inspector scans EC2, ECR and Lambda for vulnerabilities. Macie finds sensitive data and PII in S3. Security Hub aggregates findings and applies CSPM standards.

## Reading

- [What is AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)
- [What is Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
- Backup: the CloudTrail user guide, plus the intro pages for Security Hub, Macie and Inspector.

## Lab

1. Look up events in CloudTrail Event history.
2. Turn on a Config recorder and add the `s3-bucket-public-read-prohibited` and `s3-bucket-server-side-encryption-enabled` rules on a test bucket.
3. Enable GuardDuty and generate sample findings.

## Cleanup

Delete the Config rules, then stop and delete the recorder and delivery channel. Suspend and disable GuardDuty, delete the bucket, and check Billing.

## Check

The original check questions and answers for this day were not in the progress log.

Next: Domain 2 starts with VPC design (CIDR, public/private subnets, route tables, internet gateway, NAT gateway, security groups vs network ACLs).
