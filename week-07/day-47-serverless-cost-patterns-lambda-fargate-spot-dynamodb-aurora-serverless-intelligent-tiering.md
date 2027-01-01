# Day 47: Serverless & managed-service cost patterns (Lambda memory/Graviton, Fargate Spot, DynamoDB capacity modes, Aurora Serverless v2, S3 Intelligent-Tiering)

1 January 2027 (Friday) · Week 7 · SAA-C03 Domain 4 (Design cost-optimized compute, database and storage architectures)

**Why it matters:** "Serverless" isn't automatically cheap. SAA-C03 asks you to choose the right billing model for a workload: pay-per-use for spiky or unknown traffic, and provisioned or committed capacity for steady traffic. Today covers the knobs that decide which one wins.

## ~15 min reading
- Configure Lambda function memory (CPU scales with memory, plus the Power Tuning tool): https://docs.aws.amazon.com/lambda/latest/dg/configuration-memory.html
- DynamoDB throughput capacity (on-demand vs provisioned): https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html
- Optional: Lambda arm64 (Graviton) https://docs.aws.amazon.com/lambda/latest/dg/foundation-arch.html · Lambda pricing https://aws.amazon.com/lambda/pricing/ · Fargate capacity providers (Fargate Spot) https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-capacity-providers.html · Aurora Serverless v2 https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html · How S3 Intelligent-Tiering works https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html · Well-Architected Serverless Lens https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html

**Key facts to remember:**
| Service | Remember |
|---|---|
| Lambda billing | Requests plus GB-seconds (memory × duration, in 1 ms steps). Memory goes from 128 MB to 10,240 MB, and CPU scales with it (about 1 vCPU at 1,769 MB). More memory can make a CPU-bound function finish sooner and cost **less** |
| Lambda arm64 | Graviton2 costs less per GB-second than x86_64, with better price-performance. It's an easy win for interpreted runtimes (Python, Node) |
| Lambda extras | Provisioned concurrency is billed even when idle, so use it only for latency-sensitive steady traffic. Compute Savings Plans cover Lambda (and Fargate and EC2) |
| Fargate Spot | A big discount on spare capacity, with a **2-minute warning** (SIGTERM) before interruption. Good for stateless, fault-tolerant tasks. A capacity provider strategy (`base` + `weight`) mixes Fargate and Fargate Spot. Fargate on arm64 is also cheaper |
| DynamoDB on-demand | Pay per request with no capacity planning. Best for new, unknown or very spiky traffic. At steady high volume it costs more per request |
| DynamoDB provisioned | Set RCU/WCU, use auto scaling, and add **reserved capacity** for a predictable baseline. Usually the cheapest choice for steady traffic |
| DynamoDB table class | Standard-IA has cheaper storage but costs more per read/write. Use it for large tables that are rarely read. Also use TTL to expire old items for free |
| Aurora Serverless v2 | Billed per ACU-hour and scales in fine-grained steps between a min and max ACU. Good for variable or unpredictable database load, dev/test and multi-tenant setups. Steady 24/7 load is usually cheaper on provisioned instances with RIs |
| S3 Intelligent-Tiering | Small monthly monitoring fee per object, **no retrieval fees**. Moves objects automatically (Frequent → Infrequent after 30 days → Archive Instant after 90 days; optional Archive/Deep Archive tiers). Objects under 128 KB aren't auto-tiered or charged the fee. Use it for **unknown or changing** access patterns. Use lifecycle rules when the pattern is **known** |

## ~40 min hands-on lab (Free Tier, region us-east-1)
Use the AWS CLI (CloudShell works).

**1. Lambda: memory vs cost, x86 vs arm64 (~15 min)**
```bash
cat > trust.json <<'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name lab47-lambda-role --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name lab47-lambda-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
ROLE_ARN=$(aws iam get-role --role-name lab47-lambda-role --query Role.Arn --output text)

cat > app.py <<'EOF'
import hashlib
def handler(event, context):
    h = b"x"
    for _ in range(300000):
        h = hashlib.sha256(h).digest()
    return h.hex()[:16]
EOF
zip fn.zip app.py
sleep 10   # let the role propagate
aws lambda create-function --function-name lab47-x86 --runtime python3.12 --handler app.handler \
  --role $ROLE_ARN --zip-file fileb://fn.zip --architectures x86_64 --memory-size 128 --timeout 60
aws lambda create-function --function-name lab47-arm --runtime python3.12 --handler app.handler \
  --role $ROLE_ARN --zip-file fileb://fn.zip --architectures arm64 --memory-size 128 --timeout 60
```
Invoke each one and read the REPORT line (Duration, Billed Duration, Memory Size):
```bash
for f in lab47-x86 lab47-arm; do
  aws lambda wait function-active-v2 --function-name $f
  aws lambda invoke --function-name $f --log-type Tail out.json --query LogResult --output text | base64 -d | grep REPORT
done
```
Now raise memory to 1024 MB on both functions and invoke them again:
```bash
for f in lab47-x86 lab47-arm; do
  aws lambda update-function-configuration --function-name $f --memory-size 1024 >/dev/null
  aws lambda wait function-updated-v2 --function-name $f
  aws lambda invoke --function-name $f --log-type Tail out.json --query LogResult --output text | base64 -d | grep REPORT
done
```
Work out GB-seconds = (memory MB / 1024) × billed seconds for all four runs. Then multiply by the x86 and arm64 per-GB-second prices on the Lambda pricing page. Which memory and architecture combination is cheapest per invocation, and which is fastest?

**2. DynamoDB: on-demand → provisioned (~8 min)**
```bash
aws dynamodb create-table --table-name lab47-orders \
  --attribute-definitions AttributeName=pk,AttributeType=S --key-schema AttributeName=pk,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
aws dynamodb wait table-exists --table-name lab47-orders
for i in 1 2 3; do aws dynamodb put-item --table-name lab47-orders --item "{\"pk\":{\"S\":\"order-$i\"}}"; done
aws dynamodb describe-table --table-name lab47-orders --query 'Table.BillingModeSummary'
aws dynamodb update-table --table-name lab47-orders --billing-mode PROVISIONED \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
aws dynamodb wait table-exists --table-name lab47-orders
aws dynamodb describe-table --table-name lab47-orders --query '{mode:Table.BillingModeSummary,tp:Table.ProvisionedThroughput}'
```
In the console (Table → Additional settings), look at the auto scaling and **table class** options without changing them. Note that switching capacity modes is rate-limited (the capacity-mode doc has the current rule).

**3. ECS cluster with a Fargate + Fargate Spot strategy (~5 min, no tasks, so no cost)**
```bash
aws ecs create-cluster --cluster-name lab47-cluster --capacity-providers FARGATE FARGATE_SPOT \
  --default-capacity-provider-strategy capacityProvider=FARGATE,base=1,weight=1 capacityProvider=FARGATE_SPOT,weight=3
aws ecs describe-clusters --clusters lab47-cluster --query 'clusters[0].defaultCapacityProviderStrategy'
```
Answer this without running anything: if a service ran 9 tasks with this strategy, how many would be on Fargate and how many on Fargate Spot? (Answer: the base of 1 goes to Fargate. The remaining 8 split 1:3, so 2 go to Fargate and 6 to Spot. That's **3 Fargate, 6 Spot**.)

**4. S3 Intelligent-Tiering (~8 min)**
```bash
B=lab47-it-$RANDOM$RANDOM
aws s3 mb s3://$B
head -c 200000 /dev/urandom > big.bin; head -c 10000 /dev/urandom > small.bin
aws s3 cp big.bin s3://$B/ --storage-class INTELLIGENT_TIERING
aws s3 cp small.bin s3://$B/ --storage-class INTELLIGENT_TIERING
aws s3api head-object --bucket $B --key big.bin --query StorageClass
aws s3api put-bucket-intelligent-tiering-configuration --bucket $B --id archive-after-180 \
  --intelligent-tiering-configuration '{"Id":"archive-after-180","Status":"Enabled","Tierings":[{"Days":180,"AccessTier":"DEEP_ARCHIVE_ACCESS"}]}'
aws s3api list-bucket-intelligent-tiering-configurations --bucket $B
```
Explain why small.bin (10 KB) is never auto-tiered and never charged the monitoring fee. Then decide when you'd pick a lifecycle rule to Standard-IA instead. (Answer: when you know objects go cold after a fixed age and are larger than 128 KB.)

**5. Aurora Serverless v2 (read-only, ~4 min)**
Don't create a cluster today, because Aurora isn't Free Tier. In the Pricing Calculator (https://calculator.aws/), compare Aurora Serverless v2 averaging 2 ACUs with 8 ACU spikes for 2 hours a day against a provisioned db.r6g.large running 24/7. Note which one wins for spiky load and which for steady load.

## Cleanup (do it now)
```bash
aws lambda delete-function --function-name lab47-x86
aws lambda delete-function --function-name lab47-arm
aws logs delete-log-group --log-group-name /aws/lambda/lab47-x86
aws logs delete-log-group --log-group-name /aws/lambda/lab47-arm
aws iam detach-role-policy --role-name lab47-lambda-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name lab47-lambda-role
aws dynamodb delete-table --table-name lab47-orders
aws ecs delete-cluster --cluster lab47-cluster
aws s3 rb s3://$B --force
rm -f trust.json app.py fn.zip out.json big.bin small.bin
```
Check that no lab47 resources are left, then open **Billing → Bills / Free Tier** and confirm nothing new is accruing. Keep your Day 1 budget.

## 5-min check
1. A startup launches a new mobile app with unpredictable traffic that may spike 50× during promotions. Writes go to DynamoDB, and the team doesn't want to do capacity planning. What's the most cost-effective choice?
   A) Provisioned capacity with reserved capacity B) On-demand capacity mode C) Provisioned capacity sized for peak D) DAX in front of provisioned capacity
   **Answer: B.** On-demand suits unknown or spiky traffic with no planning. Reserved or peak-sized capacity wastes money, and DAX speeds up reads but doesn't fix write capacity.
2. A batch image-processing service on ECS Fargate is stateless and can be retried. It must cut compute costs as much as possible while always keeping at least one task running. Which design fits?
   A) All tasks on Fargate with a Compute Savings Plan B) A capacity provider strategy with FARGATE base=1 and most weight on FARGATE_SPOT C) Move to EC2 On-Demand instances D) All tasks on FARGATE_SPOT
   **Answer: B.** The base guarantees one non-interruptible task, and Spot takes the rest at a deep discount. D can lose every task at once.
3. A Python Lambda function runs a CPU-heavy transform at 128 MB and takes 8 s. What's the FIRST low-effort change likely to cut both cost and duration?
   A) Add provisioned concurrency B) Raise memory (test with Lambda Power Tuning) and switch to arm64 C) Move it to a larger EC2 instance D) Increase the timeout
   **Answer: B.** More memory gives more CPU, so the function may finish fast enough to lower the GB-seconds, and arm64 lowers the per-GB-second price. Provisioned concurrency adds cost.
4. A data lake holds millions of objects (mostly 5–50 MB) whose access patterns are unpredictable. Some old objects are suddenly read again, and finance wants no surprise retrieval fees. Which storage class?
   A) S3 Standard-IA with lifecycle B) S3 Glacier Flexible Retrieval C) S3 Intelligent-Tiering D) S3 One Zone-IA
   **Answer: C.** It tiers objects automatically with no retrieval fees, which suits unknown patterns. Standard-IA and Glacier charge retrieval fees.

**You're done when:** you can say which of the four Lambda runs was cheapest and why, and explain the 3 Fargate / 6 Spot split.

---
Yesterday: Day 46, cost-optimized storage and network design. Tomorrow (Sat): timed practice session on Week 7 topics (CloudFront, pricing models, cost tools, cost-optimized design).
