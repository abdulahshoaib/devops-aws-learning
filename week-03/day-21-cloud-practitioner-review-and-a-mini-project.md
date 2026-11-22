# Day 21: Cloud Practitioner review and a mini project

22 November 2026 (Sunday) · Week 3 · Review

This closes CP review week. You fix your weak spots from yesterday's practice test, then build one small project that uses services from all four CLF-C02 domains.

## Review (~15 min)

- Go back to the misses you tagged yesterday and reread those domains in the [CLF-C02 exam guide](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html).
- If you didn't tag any, review the three areas people miss most: shared responsibility edge cases (RDS vs EC2 vs Lambda), support plans and pricing models, and which service does which job (GuardDuty vs Inspector vs Macie, CloudTrail vs CloudWatch vs Config).

## Mini project (~40 min): a secure, cost-aware static site

1. Create a private S3 bucket (keep Block Public Access on) and upload an `index.html`. Tag it `project=cp-review`.
2. Put a CloudFront distribution in front of it using Origin Access Control, so the bucket stays private and the site is served over HTTPS. Guide: [Restrict access to an S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html). For contrast, skim the [public S3 website endpoint tutorial](https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html) and note why OAC is the safer pattern.
3. In CloudTrail Event history, find your CreateBucket and CreateDistribution calls (who did it, when, and from what IP).
4. Turn on `project` as a cost allocation tag in Billing, then look at Trusted Advisor's free checks and your zero-spend budget.

## Cleanup

disable the CloudFront distribution, then delete it. Empty and delete the bucket, then check the Billing dashboard.

## Check (5 min)

1. You want users to reach S3 content only through CloudFront, never the bucket URL. What do you configure?
2. Who is responsible for encrypting the data you store in S3?
3. Finance wants costs split by project across one account. What do you use?

## Answers

1. Origin Access Control (OAC) plus a bucket policy that only allows CloudFront.
2. You are. AWS gives you the encryption tools, and you choose and configure them.
3. Cost allocation tags, viewed in Cost Explorer.

Tomorrow you go back to SAA-C03 with Elastic Load Balancing (ALB vs NLB), plus 5 Cloud Practitioner warm-up questions every day until your exam. Send me your exam date once you've booked it with your re/Start voucher.
