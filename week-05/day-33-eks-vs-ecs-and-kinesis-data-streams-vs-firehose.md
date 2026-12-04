# Day 33: EKS vs ECS and Kinesis (Data Streams vs Firehose)

4 December 2026 (Friday) · Week 5 · SAA-C03 Domain 3 (high-performing compute + data ingestion)

> **Partial content.** The full nightly session for this day (reading links, step-by-step lab, and the check questions with their answers) could not be recovered. The notes below are compiled from that day's entry in the daily progress log. Resources are listed by name only, because the log does not include their links, and no content has been added.

## Topic

EKS vs ECS (control plane cost ~$0.10/hr, K8s portability, managed node groups vs Fargate profiles, IRSA/Pod Identity) + Kinesis: Data Streams (shards 1 MB/s or 1000 rec/s in, 2 MB/s out, retention 24h default up to 365 days, on-demand vs provisioned, ordering per partition key, replay) vs Data Firehose (fully managed delivery to S3/Redshift/OpenSearch, buffering, Lambda transform, no replay) vs SQS.

## Resources

- What is EKS (verified)
- KDS key concepts (verified)
- KDS capacity modes (verified)
- KDS quotas (verified)
- What is Firehose (verified).

## Lab (no EKS cluster: concept only to avoid cost; KDS provisioned 1 shard ~cents/hr, not free tier)

KDS stream "clicks" 1 shard provisioned, put-record from CloudShell w/ partition keys, get-shard-iterator TRIM_HORIZON + get-records; Firehose stream Direct PUT -> S3 bucket, buffer 60s, put-record batch, verify objects in S3; optional Lambda consumer on KDS

## Cleanup

delete Firehose stream, KDS stream, empty+delete bucket, IAM roles, log groups, check Billing.

## Check

3 SAA-style questions.

Next: Sat Dec 5 (Day 34) timed practice rotation #4: Official Practice Question Set (retake), focus Weeks 4-5 topics.
