# Day 31: API Gateway

2 December 2026 (Wednesday) · Week 5 · SAA-C03 Domain 3 (high-performing) + Domain 1 (secure access)

> **Partial content.** The full nightly session for this day (reading links, step-by-step lab, and the check questions with their answers) could not be recovered. The notes below are compiled from that day's entry in the daily progress log. Resources are listed by name only, because the log does not include their links, and no content has been added.

## Topic

API Gateway - REST vs HTTP vs WebSocket APIs, Lambda proxy integration, stages, throttling (account 10k rps/5k burst, usage plans + API keys), REST caching (TTL default 300s), authorizers (IAM, Cognito, Lambda), edge-optimized vs regional vs private endpoints.

## Resources

- REST vs HTTP choice (verified)
- REST throttling (verified)
- REST caching (verified).

## Lab

Python Lambda "hello-api" -> HTTP API (Lambda proxy, GET /hello, query param), curl it; then REST API with stage throttling 1 rps/burst 1 + loop to see 429s

## Cleanup

delete both APIs, function, IAM role, log group, check Billing.

## Check

3 SAA-style questions.

Next: Thu Dec 3 (Day 32) Containers: ECS on Fargate vs EC2 launch type, ECR, task roles; when EKS.
