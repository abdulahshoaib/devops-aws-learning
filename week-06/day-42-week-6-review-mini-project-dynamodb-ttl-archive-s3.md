# Day 42: Week 6 review + mini project (DynamoDB TTL archive to S3 with lifecycle tiers)

27 December 2026 (Sunday) · Week 6 · SUNDAY REVIEW + MINI PROJECT

**Exam domains:** SAA-C03 Domain 3 (high-performing storage & databases) + Domain 4 (cost-optimized storage). Well-Architected: Performance Efficiency & Cost Optimization.

**Why it matters:** Week 6 was all about picking the right storage/database for the job, which is the biggest question type in Domain 3. Today you tie DynamoDB TTL + Streams, Lambda and S3 lifecycle tiers into one "hot data in DynamoDB, cold data in cheap S3" pattern that shows up a lot in scenario questions.

## ~15 min review

**Re-read (pick what you missed on Saturday):**
- DynamoDB Streams and TTL (how TTL deletes show up in the stream): https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/time-to-live-ttl-streams.html
- Transitioning objects with S3 Lifecycle (constraints incl. the 128 KB default minimum): https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html
- Optional: Lambda event filtering for DynamoDB: https://docs.aws.amazon.com/lambda/latest/dg/with-ddb-filtering.html

**Week 6 cheat sheet (say each line out loud):**
| Need | Pick |
|---|---|
| Sustained high IOPS, critical DB on EBS | io2 Block Express |
| General SSD, tune IOPS/throughput separately from size | gp3 |
| Big sequential throughput, cheap (logs, big data) | st1 (HDD, not boot) |
| Fastest temporary scratch, lost on stop | Instance store |
| Shared Linux NFS across many EC2/AZs | EFS |
| Windows SMB + AD | FSx for Windows File Server |
| HPC, sub-ms, S3-linked | FSx for Lustre |
| Lowest latency between nodes | Cluster placement group |
| Spread critical instances across hardware | Spread placement group |
| Unknown/changing access pattern in S3 | S3 Intelligent-Tiering |
| Rare access, ms retrieval | S3 Glacier Instant Retrieval |
| Archive, 12–48 h retrieval OK, cheapest | S3 Glacier Deep Archive |
| HA for RDS (standby, no reads) | Multi-AZ DB instance |
| Scale reads / cross-Region DR for RDS | Read Replicas |
| Global DB, RPO ~1 s, RTO < 1 min | Aurora Global Database |
| Lambda flooding DB connections | RDS Proxy |
| Key-value at any scale, serverless | DynamoDB (On-Demand for spiky) |
| Microsecond reads for DynamoDB | DAX |
| Multi-Region active-active NoSQL | DynamoDB Global Tables |
| Cache with persistence, sorted sets, Multi-AZ | ElastiCache (Valkey/Redis OSS) |

## ~40 min hands-on mini project: "hot orders in DynamoDB, cold archive in S3"

Everything runs in **AWS CloudShell** in **us-east-1**. DynamoDB (on-demand, few items), Lambda and a tiny S3 bucket are Free Tier / cents at most.

Architecture: `DynamoDB lab42-orders (TTL + Streams)` → `Lambda lab42-archiver (only REMOVE events)` → `S3 lab42-archive-*/archive/` with lifecycle Standard → Standard-IA (30 d) → Glacier Flexible Retrieval (90 d) → expire (365 d).

**1. Variables and bucket**
```bash
export AWS_REGION=us-east-1
SUFFIX=$RANDOM$RANDOM
BUCKET=lab42-archive-$SUFFIX
aws s3api create-bucket --bucket $BUCKET
```

**2. Lifecycle rule** (only the `archive/` prefix)
```bash
cat > lifecycle.json <<'EOF'
{"Rules":[{"ID":"archive-tiers","Status":"Enabled","Filter":{"Prefix":"archive/"},
 "Transitions":[{"Days":30,"StorageClass":"STANDARD_IA"},{"Days":90,"StorageClass":"GLACIER"}],
 "Expiration":{"Days":365},
 "AbortIncompleteMultipartUpload":{"DaysAfterInitiation":7}}]}
EOF
aws s3api put-bucket-lifecycle-configuration --bucket $BUCKET --lifecycle-configuration file://lifecycle.json
aws s3api get-bucket-lifecycle-configuration --bucket $BUCKET
```
Note: your tiny JSON files are under 128 KB, so by default they would **not** actually transition. That is fine for the lab; remember it for the exam.

**3. DynamoDB table with Streams + TTL**
```bash
aws dynamodb create-table --table-name lab42-orders \
  --attribute-definitions AttributeName=customerId,AttributeType=S AttributeName=orderDate,AttributeType=S \
  --key-schema AttributeName=customerId,KeyType=HASH AttributeName=orderDate,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --stream-specification StreamEnabled=true,StreamViewType=OLD_IMAGE
aws dynamodb wait table-exists --table-name lab42-orders
aws dynamodb update-time-to-live --table-name lab42-orders \
  --time-to-live-specification Enabled=true,AttributeName=expiresAt
STREAM_ARN=$(aws dynamodb describe-table --table-name lab42-orders --query Table.LatestStreamArn --output text)
```

**4. IAM role for the Lambda**
```bash
cat > trust.json <<'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name lab42-archiver-role --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name lab42-archiver-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaDynamoDBExecutionRole
aws iam put-role-policy --role-name lab42-archiver-role --policy-name s3-archive-write \
  --policy-document "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Action\":\"s3:PutObject\",\"Resource\":\"arn:aws:s3:::$BUCKET/archive/*\"}]}"
ROLE_ARN=$(aws iam get-role --role-name lab42-archiver-role --query Role.Arn --output text)
sleep 10   # let IAM propagate
```

**5. Lambda function**
```bash
cat > app.py <<'EOF'
import json, os, boto3
s3 = boto3.client("s3")
def handler(event, context):
    for r in event["Records"]:
        old = r["dynamodb"].get("OldImage", {})
        cid = old["customerId"]["S"]; od = old["orderDate"]["S"]
        by_ttl = r.get("userIdentity", {}).get("principalId") == "dynamodb.amazonaws.com"
        body = {"item": old, "deletedByTTL": by_ttl, "eventID": r["eventID"]}
        key = f"archive/{cid}/{od}.json"
        s3.put_object(Bucket=os.environ["BUCKET"], Key=key, Body=json.dumps(body))
        print(f"archived {key} ttl={by_ttl}")
    return {"batchItemFailures": []}
EOF
python3 -m zipfile -c fn.zip app.py
aws lambda create-function --function-name lab42-archiver --runtime python3.12 \
  --handler app.handler --role $ROLE_ARN --zip-file fileb://fn.zip \
  --environment Variables={BUCKET=$BUCKET} --timeout 30
```

**6. Event source mapping with a filter (only REMOVE events reach Lambda)**
```bash
cat > filter.json <<'EOF'
{"Filters":[{"Pattern":"{\"eventName\":[\"REMOVE\"]}"}]}
EOF
aws lambda create-event-source-mapping --function-name lab42-archiver \
  --event-source-arn $STREAM_ARN --starting-position LATEST --batch-size 10 \
  --function-response-types ReportBatchItemFailures \
  --filter-criteria file://filter.json
```
Wait ~1 minute until `aws lambda list-event-source-mappings --function-name lab42-archiver --query 'EventSourceMappings[0].State'` says `Enabled`.

**7. Seed, update, delete**
```bash
NOW=$(date +%s)
for i in 1 2 3; do
  aws dynamodb put-item --table-name lab42-orders --item "{\"customerId\":{\"S\":\"c$i\"},\"orderDate\":{\"S\":\"2026-12-2$i\"},\"amount\":{\"N\":\"$((i*40))\"},\"expiresAt\":{\"N\":\"$((NOW+3600))\"}}"
done
aws dynamodb update-item --table-name lab42-orders --key '{"customerId":{"S":"c1"},"orderDate":{"S":"2026-12-21"}}' \
  --update-expression "SET amount = :a" --expression-attribute-values '{":a":{"N":"99"}}'
aws dynamodb delete-item --table-name lab42-orders --key '{"customerId":{"S":"c2"},"orderDate":{"S":"2026-12-22"}}'
```

**8. Verify**
```bash
sleep 30
aws s3 ls s3://$BUCKET/archive/ --recursive        # expect only c2/2026-12-22.json
aws s3 cp s3://$BUCKET/archive/c2/2026-12-22.json - # deletedByTTL should be false (manual delete)
aws logs tail /aws/lambda/lab42-archiver --since 10m
```
The INSERT and MODIFY events never invoked Lambda (filtered out = you don't pay for them). A real TTL deletion happens in the background (usually within a few days), so it would arrive with `deletedByTTL: true`.

**9. Design write-up (5 min, in your notes):** one paragraph each: why DynamoDB On-Demand here instead of RDS, why S3 lifecycle tiers instead of keeping everything in DynamoDB, and what you would change for 50 KB vs 5 MB archive objects.

### Cleanup (do it now)
```bash
UUID=$(aws lambda list-event-source-mappings --function-name lab42-archiver --query 'EventSourceMappings[0].UUID' --output text)
aws lambda delete-event-source-mapping --uuid $UUID
aws lambda delete-function --function-name lab42-archiver
aws logs delete-log-group --log-group-name /aws/lambda/lab42-archiver
aws iam delete-role-policy --role-name lab42-archiver-role --policy-name s3-archive-write
aws iam detach-role-policy --role-name lab42-archiver-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaDynamoDBExecutionRole
aws iam delete-role --role-name lab42-archiver-role
aws dynamodb delete-table --table-name lab42-orders
aws s3 rm s3://$BUCKET --recursive && aws s3api delete-bucket --bucket $BUCKET
```
Then check Billing → Bills and Free Tier usage, and confirm no `lab42-*` resources remain.

## 5-min check

**Q1.** An e-commerce app stores orders in DynamoDB. Orders older than 90 days must be removed from the table but kept for 7 years for compliance at the lowest cost, with minimal operational overhead. What should a solutions architect do?
A. Run a nightly EC2 cron job that scans the table, copies old items to S3 Standard and deletes them
B. Enable TTL on the table, enable DynamoDB Streams, use a Lambda function to write expired items to S3, and add an S3 Lifecycle rule to move them to S3 Glacier Deep Archive
C. Export the table to S3 every day with point-in-time recovery exports and keep the exports in S3 Standard
D. Move the table to the DynamoDB Standard-IA table class

**Answer: B.** TTL deletes for free (no WCU), Streams captures the deleted item, Lambda archives it, and Deep Archive is the cheapest place for 7-year retention. A is operational overhead and Scan is costly; C keeps duplicate full copies in an expensive class; D lowers storage cost but still keeps the items in the table.

**Q2.** A Lambda function consumes a DynamoDB stream but only needs to act on deleted items. The team wants to reduce Lambda invocations and cost. What is the MOST efficient solution?
A. Add an `if` check at the start of the function to return early for non-REMOVE events
B. Configure event filtering on the event source mapping with a pattern that matches `eventName` REMOVE
C. Change the stream view type to KEYS_ONLY
D. Put an SQS queue between the stream and Lambda

**Answer: B.** Filtered-out records never invoke the function, so you don't pay for them. A still invokes Lambda for every record; C only changes the payload; D adds cost and complexity.

**Q3.** A company runs a high-performance computing job on hundreds of Linux EC2 instances. The jobs need a shared POSIX file system with sub-millisecond latency, and the input/output datasets must live long term in Amazon S3. Which storage solution fits BEST?
A. Amazon EFS with Max I/O performance mode
B. Amazon FSx for Lustre linked to the S3 bucket
C. EBS io2 volumes with Multi-Attach
D. Amazon FSx for Windows File Server

**Answer: B.** FSx for Lustre is built for HPC and integrates directly with S3 (lazy loads data in, exports results back). EFS is general-purpose NFS, io2 Multi-Attach is limited to 16 Nitro instances in one AZ, and FSx for Windows is SMB.

**You're done when:** the archive file for `c2` appeared in S3 with `deletedByTTL: false`, the INSERT/MODIFY events didn't show in the Lambda logs, cleanup is complete, and you can explain every line of the cheat sheet without looking.

---
Yesterday: Tutorials Dojo timed sampler. Tomorrow (Day 43, Week 7 starts): CloudFront (origins, OAC, caching, signed URLs) + Global Accelerator.
