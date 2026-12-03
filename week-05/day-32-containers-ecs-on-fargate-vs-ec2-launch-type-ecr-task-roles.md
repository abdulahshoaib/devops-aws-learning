# Day 32: Containers: ECS on Fargate vs EC2 launch type, ECR, task roles

3 December 2026 (Thursday) · Week 5 · SAA-C03 Domain 3 (high-performing compute) + Domain 1 (secure access)

> **Partial content.** The full nightly session for this day (reading links, step-by-step lab, and the check questions with their answers) could not be recovered. The notes below are compiled from that day's entry in the daily progress log. Resources are listed by name only, because the log does not include their links, and no content has been added.

## Topic

Containers - ECS on Fargate vs EC2 launch type, ECR (private repos, lifecycle policies, scanning), task definitions, services, task role vs task execution role, when to pick EKS/App Runner.

## Resources

- Choosing an AWS container service decision guide (verified)
- ECS task IAM role (verified)
- task execution role (verified)
- ECR CLI getting started (verified)
- ECS Fargate getting started (verified).

## Lab (Fargate is NOT free tier, ~cents for <1h at 0.25 vCPU/0.5 GB)

CloudShell pull nginx -> push to private ECR repo "web" (scan on push); ECS cluster (Fargate), task def using ECR image + execution role, service desired 1 with public IP in default VPC, SG port 80, curl; add task role w/ S3 read and aws s3 ls via ECS Exec optional

## Cleanup

scale service to 0 + delete service, deregister task defs, delete cluster, delete ECR repo (force), SG, log group, IAM roles, check Billing.

## Check

3 SAA-style questions.

Next: Fri Dec 4 (Day 33) EKS vs ECS deeper + Kinesis (Data Streams vs Firehose) streaming ingestion.
