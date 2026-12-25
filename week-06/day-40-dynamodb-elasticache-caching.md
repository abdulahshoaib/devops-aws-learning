# Day 40: DynamoDB & ElastiCache (Valkey/Redis OSS vs Memcached)

25 December 2026 (Friday) · Week 6 · SAA-C03 Domain 3 (high-performing databases & caching) + Domain 4 (cost-optimized architectures)

## Topic and why it matters

DynamoDB and ElastiCache appear constantly on SAA-C03 whenever a scenario calls for single-digit-millisecond (or microsecond) latency, serverless scale with unpredictable traffic, session/leaderboard caching, or multi-region active-active writes. Knowing when to use DynamoDB (keys, LSI/GSI, capacity modes, DAX, Streams, TTL, Global Tables) versus ElastiCache (Valkey/Redis OSS vs Memcached) is a core Domain 3 and Domain 4 skill.

## Reading (~15 min)

- Core components of Amazon DynamoDB: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html
- DynamoDB throughput capacity (On-Demand vs Provisioned): https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadWriteCapacityMode.html
- In-memory acceleration with DynamoDB Accelerator (DAX): https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.html
- Global tables (multi-active, multi-Region replication): https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html
- Comparing Valkey, Memcached, and Redis OSS in ElastiCache: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html

Key points:

- **DynamoDB Keys & Indexes**:
  - Primary key is either a **Partition Key (PK)** alone or a composite **PK + Sort Key (SK)**. Always prefer `Query` (uses PK) over `Scan` (reads the whole table).
  - **LSI (Local Secondary Index)**: same PK, different SK; **must be created at table creation** (max 5); shares the table's RCU/WCU; supports strongly consistent reads.
  - **GSI (Global Secondary Index)**: different PK (and optional SK); can be **added or deleted anytime**; has its own RCU/WCU (throttle on GSI can throttle base table writes); **eventually consistent reads only**.
- **Capacity Modes & Consistency**:
  - **Provisioned**: predictable traffic; supports Auto Scaling and Reserved Capacity (cheapest at steady load). 1 RCU = one 4 KB strongly consistent read/s (or two eventually consistent); 1 WCU = one 1 KB write/s.
  - **On-Demand**: unpredictable/spiky workloads or new apps with unknown traffic; pay per read/write request unit.
- **DynamoDB Accelerators & Features**:
  - **DAX**: fully managed, API-compatible in-memory cache for DynamoDB (microsecond reads). Eventually consistent only — not suited for strongly consistent reads or write-heavy workloads; runs inside a VPC.
  - **Streams**: ordered 24-hour log of item changes; triggers Lambda for event-driven pipelines and is required for **Global Tables** (multi-Region active-active replication).
  - **TTL**: automatically deletes expired items using an epoch-seconds attribute at **zero WCU cost** (great for sessions/logs). **PITR** gives continuous 35-day point-in-time recovery.
- **ElastiCache (Valkey / Redis OSS vs Memcached)**:
  - **Valkey / Redis OSS**: rich data types (Sorted Sets for leaderboards, Hashes, Lists), persistence (AOF/RDB), Multi-AZ with automatic failover, read replicas, pub/sub, backup/restore, encryption & auth. Best for sessions, leaderboards, rate limiting, and resilient caching.
  - **Memcached**: simple key-value object cache, **multi-threaded**, scales horizontally up to 40 nodes, no persistence, no Multi-AZ failover, no backups. Best for pure ephemeral caching where data can be rebuilt from the database.
  - **Caching patterns**: *Lazy loading* (cache-aside: read cache → miss → read DB → write cache; only caches requested data, use TTL to avoid stale reads) vs *Write-through* (write DB + cache together; never stale, but caches unread data).

## Hands-on lab (~40 min)

*Cost note: DynamoDB has an **Always Free** tier (25 GB storage, 25 WCU + 25 RCU provisioned). We will run the live lab in DynamoDB from AWS CloudShell ($0) and do a read-only console walkthrough of ElastiCache and DAX so you don't spin up paid cache nodes.*

1. **Create a table with a composite key and GSI (Always Free)**
   Open **AWS CloudShell** in your default region and create `lab40-orders` with Provisioned capacity (5 RCU / 5 WCU) and a GSI `status-index`:
   ```bash
   aws dynamodb create-table \
     --table-name lab40-orders \
     --attribute-definitions \
       AttributeName=customerId,AttributeType=S \
       AttributeName=orderDate,AttributeType=S \
       AttributeName=status,AttributeType=S \
     --key-schema \
       AttributeName=customerId,KeyType=HASH \
       AttributeName=orderDate,KeyType=RANGE \
     --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5 \
     --global-secondary-indexes '[
       {
         "IndexName": "status-index",
         "KeySchema": [
           {"AttributeName": "status", "KeyType": "HASH"},
           {"AttributeName": "orderDate", "KeyType": "RANGE"}
         ],
         "Projection": {"ProjectionType": "ALL"},
         "ProvisionedThroughput": {"ReadCapacityUnits": 5, "WriteCapacityUnits": 5}
       }
     ]' \
     --stream-specification StreamEnabled=true,StreamViewType=NEW_AND_OLD_IMAGES

   aws dynamodb wait table-exists --table-name lab40-orders
   ```

2. **Enable TTL on `expiresAt`**
   ```bash
   aws dynamodb update-time-to-live \
     --table-name lab40-orders \
     --time-to-live-specification "Enabled=true,AttributeName=expiresAt"
   ```

3. **Seed sample items**
   ```bash
   PAST_EPOCH=$(( $(date +%s) - 3600 ))
   FUTURE_EPOCH=$(( $(date +%s) + 86400 ))

   aws dynamodb put-item --table-name lab40-orders --item "{\"customerId\":{\"S\":\"cust-1\"},\"orderDate\":{\"S\":\"2026-12-20\"},\"status\":{\"S\":\"SHIPPED\"},\"amount\":{\"N\":\"120\"},\"expiresAt\":{\"N\":\"$FUTURE_EPOCH\"}}"
   aws dynamodb put-item --table-name lab40-orders --item "{\"customerId\":{\"S\":\"cust-1\"},\"orderDate\":{\"S\":\"2026-12-25\"},\"status\":{\"S\":\"PENDING\"},\"amount\":{\"N\":\"85\"},\"expiresAt\":{\"N\":\"$FUTURE_EPOCH\"}}"
   aws dynamodb put-item --table-name lab40-orders --item "{\"customerId\":{\"S\":\"cust-2\"},\"orderDate\":{\"S\":\"2026-12-24\"},\"status\":{\"S\":\"PENDING\"},\"amount\":{\"N\":\"210\"},\"expiresAt\":{\"N\":\"$PAST_EPOCH\"}}"
   ```

4. **Query base table vs GSI & test consistency rules**
   - Query all orders for `cust-1` in December 2026 with strongly consistent read (succeeds):
     ```bash
     aws dynamodb query \
       --table-name lab40-orders \
       --consistent-read \
       --key-condition-expression "customerId = :c AND begins_with(orderDate, :m)" \
       --expression-attribute-values '{":c":{"S":"cust-1"},":m":{"S":"2026-12"}}'
     ```
   - Query all `PENDING` orders via the GSI `status-index` (succeeds):
     ```bash
     aws dynamodb query \
       --table-name lab40-orders \
       --index-name status-index \
       --key-condition-expression "#s = :st" \
       --expression-attribute-names '{"#s":"status"}' \
       --expression-attribute-values '{":st":{"S":"PENDING"}}'
     ```
   - Re-run that GSI query with `--consistent-read` and observe the `ValidationException` — GSIs only support eventually consistent reads.

5. **Inspect the DynamoDB Stream**
   ```bash
   STREAM_ARN=$(aws dynamodb describe-table --table-name lab40-orders --query 'Table.LatestStreamArn' --output text)
   SHARD_ID=$(aws dynamodbstreams describe-stream --stream-arn "$STREAM_ARN" --query 'StreamDescription.Shards[0].ShardId' --output text)
   ITER=$(aws dynamodbstreams get-shard-iterator --stream-arn "$STREAM_ARN" --shard-id "$SHARD_ID" --shard-iterator-type TRIM_HORIZON --query 'ShardIterator' --output text)
   aws dynamodbstreams get-records --shard-iterator "$ITER" --limit 5
   ```
   Verify you see the `INSERT` events with `NewImage` payloads — this is the exact stream Lambda or Global Tables consumes.

6. **Read-only console tour (do NOT create resources)**
   - Open **ElastiCache → Create Valkey/Redis OSS cache** and note Serverless vs Node-based, Multi-AZ automatic failover, Cluster Mode enabled/disabled, and backup/encryption options. Compare with **Create Memcached cache** (no Multi-AZ, no backups).
   - Open **DynamoDB → DAX → Create cluster** and note VPC subnet group + node sizing (billed per node-hour). Cancel out without creating.

### Cleanup (required)

1. Delete the DynamoDB table (this removes the GSI and Stream automatically):
   ```bash
   aws dynamodb delete-table --table-name lab40-orders
   aws dynamodb wait table-not-exists --table-name lab40-orders
   ```
2. Confirm in the console that `lab40-orders` is deleted and no ElastiCache or DAX clusters exist.
3. Open **AWS Billing → Bills** to confirm $0 unexpected charges.

## 5-min check

**Q1.** A gaming backend stores player profiles in DynamoDB and experiences massive read spikes during tournaments. The team needs microsecond read latency with minimal application code changes, and eventual consistency is acceptable. What should you recommend?
A) Enable DynamoDB Global Tables B) Put Amazon DynamoDB Accelerator (DAX) in front of the table C) Switch the table to On-Demand capacity mode D) Add a Local Secondary Index

**Answer: B.** DAX is an API-compatible in-memory cache for DynamoDB that delivers microsecond read latency for eventually consistent read-heavy workloads without rewriting application logic.

**Q2.** An e-commerce app already has a production DynamoDB table with `orderId` as its partition key. Six months later, the team needs to query orders by `customerEmail` sorted by `orderDate`. Which option meets this requirement?
A) Add a Local Secondary Index (LSI) with `customerEmail` as the partition key B) Add a Global Secondary Index (GSI) with `customerEmail` as PK and `orderDate` as SK C) Enable DynamoDB Streams and query the stream D) Enable DAX on the table

**Answer: B.** GSIs can be added to an existing table at any time and use a different partition key. LSIs can only be created when the table is first created and must share the base table's partition key.

**Q3.** A mobile app needs an in-memory store for a real-time global leaderboard (ranked top-100 scores) that survives a single AZ failure with automatic failover and daily backups. Which service fits best?
A) Amazon ElastiCache for Memcached B) Amazon ElastiCache for Valkey / Redis OSS with Multi-AZ enabled C) Amazon DynamoDB DAX D) Amazon RDS Read Replica

**Answer: B.** Valkey / Redis OSS natively supports Sorted Sets for real-time leaderboards, Multi-AZ with automatic failover, and snapshots/backups. Memcached lacks sorted sets, Multi-AZ failover, and backups.

**You're done when:** you've queried `lab40-orders` via both the base table and `status-index` GSI, seen the `--consistent-read` error on the GSI, read the `INSERT` records from the DynamoDB Stream, and deleted the table.

---

Yesterday (Day 39): RDS vs Aurora (Multi-AZ, Read Replicas, Aurora Global Database, RDS Proxy). Tomorrow (Day 41, Saturday): Timed SAA-C03 practice session (Tutorials Dojo free sampler + Week 6 review).
