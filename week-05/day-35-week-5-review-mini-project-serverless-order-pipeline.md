# Day 35: Week 5 review + mini project (serverless order pipeline)

6 December 2026 (Sunday) · Week 5 · SUNDAY REVIEW + MINI PROJECT

> **Partial content.** The full nightly session for this day (reading links, step-by-step lab, and the check questions with their answers) could not be recovered. The notes below are compiled from that day's entry in the daily progress log. Resources are listed by name only, because the log does not include their links, and no content has been added.

## Topic

Week 5 review (EventBridge, Lambda, API Gateway, ECS/ECR, EKS vs ECS, Kinesis; revisit Sat misses) + mini project "serverless order pipeline": HTTP API POST /orders -> Lambda ingest -> EventBridge custom bus "orders" -> rule (detail-type OrderPlaced, amount>100 numeric filter) -> SQS -> Lambda processor via ESM (batch 5, partial batch response) + DLQ; optional Firehose->S3 archive.

## Resources

- Lambda with SQS (verified)
- EventBridge targets (verified)
- Serverless Applications Lens (verified).

## Cleanup

delete API, both functions, ESM, rule, bus, queues, roles, log groups, check Billing.

## Check

3 SAA-style questions.

Next: Mon Dec 7 (Day 36) Week 6 starts: EC2 instance families + EBS volume types (gp3/io2/st1/sc1), snapshots, instance store vs EBS vs EFS.
