# Day 17: Core AWS services

18 November 2026 (Wednesday) · Week 3 · CLF-C02 Domain 3, about 34% of the exam

(CLF-C02 Domain 3, about 34% of the exam, the biggest domain)
Most Cloud Practitioner questions ask you to choose the right service for a scenario. Tonight covers the main compute, storage, database and networking services, plus AWS's global infrastructure.

## Reading (~15 min)

- [Global infrastructure](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/global-infrastructure.html) explains Regions, Availability Zones, edge locations, Local Zones and Outposts.
- [Compute services](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/compute-services.html) and [Storage services](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/storage-services.html) give a one-line description of each service, so skim those.
- Also know what these do: RDS and Aurora (relational databases), DynamoDB (NoSQL), ElastiCache (in-memory cache), Redshift (data warehouse), DMS (database migration), CloudFront (CDN), Route 53 (DNS), Direct Connect vs Site-to-Site VPN, and Global Accelerator.

## Lab (~40 min, Free Tier)

1. Launch a t3.micro or t2.micro instance. Note which Availability Zone it lands in and how it gets its public IP.
2. Create an S3 bucket and upload a file. Change the file's storage class to Standard-IA, then look at the Glacier options without changing anything.
3. Create a DynamoDB table with on-demand capacity and add one item through the console.
4. Take a quick look at the CloudFront and Route 53 consoles, but don't create a distribution or a hosted zone, since a hosted zone costs $0.50 a month.
5. Write one line each on when you'd choose EBS, EFS or S3, and Lambda, Fargate or EC2.

## Cleanup

terminate the instance, empty and delete the bucket, delete the table, then check that your bill shows $0.

## Check (5 min)

1. A company needs a shared file system that several Linux EC2 instances can mount at the same time. Which service should it use?
2. An app needs single-digit-millisecond NoSQL reads at any scale, with no servers to manage. Which service fits?
3. A company wants a private, dedicated network link from its data centre to AWS. Which service provides it?

## Answers

1. EFS.
2. DynamoDB.
3. Direct Connect.

Tomorrow covers Domain 4, which is billing, pricing and support plans. Send me your exam date once you've booked it with your re/Start voucher.
