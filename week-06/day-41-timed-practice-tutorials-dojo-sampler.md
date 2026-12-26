# Day 41: Saturday timed practice (Tutorials Dojo SAA-C03 sampler)

26 December 2026 (Saturday) · Week 6 · All SAA-C03 domains (focus: Domain 3 — high-performing compute, storage, databases & caching)

## Topic and why it matters

Saturday is timed exam practice instead of a hands-on lab. With your SAA-C03 target in late January 2027, practicing under a clock trains you to spot the deciding constraint in multi-paragraph scenarios (latency, consistency, durability, cost, or operational overhead) and eliminates second-guessing across Week 6's compute, storage, database, and caching services.

## Warm-up reading (~15 min)

- AWS Well-Architected Framework — Performance Efficiency Pillar: https://docs.aws.amazon.com/wellarchitected/latest/framework/performance-efficiency.html
- SAA-C03 Exam Guide (review Domain 3 & Domain 4 task statements): https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html

Quick Week 6 decision triggers to keep fresh before starting the timer:

- **Compute & EBS (Day 36)**: `gp3` (baseline 3,000 IOPS / 125 MB/s, independently scalable) is the default; `io2 Block Express` for ultra-high IOPS/Multi-Attach; `st1`/`sc1` for sequential HDD throughput (never boot volumes); Instance Store for ephemeral scratch/buffer speed.
- **Shared Filesystems & Placement (Day 37)**: EFS = Linux NFS (Regional vs One Zone, Standard/IA/Archive); FSx for Windows = SMB + Active Directory; FSx for Lustre = HPC/ML linked to S3; FSx for NetApp ONTAP = multi-protocol (NFS/SMB/iSCSI). Placement groups: Cluster (low latency, single AZ), Spread (max 7/AZ, critical apps), Partition (HDFS/Kafka/Cassandra racks).
- **S3 Classes & Performance (Day 38)**: Unknown/changing access → Intelligent-Tiering; infrequent + millisecond access → Standard-IA / One Zone-IA; archive + ms retrieval → Glacier Instant Retrieval; cheapest 12–48h archive → Glacier Deep Archive. Use Multipart Upload (>100 MB), S3 Transfer Acceleration, and lifecycle rules to abort incomplete multipart uploads.
- **RDS vs Aurora (Day 39)**: RDS Multi-AZ = synchronous standby for HA (not read scaling); Read Replicas = async read scaling / cross-Region DR. Aurora = 6 copies across 3 AZs (up to 128 TiB), up to 15 low-latency replicas, Aurora Serverless v2 for spiky workloads, Global Database (<1s RPO), and **RDS Proxy** for pooling spiky Lambda connections.
- **DynamoDB & ElastiCache (Day 40)**: DynamoDB GSI = eventually consistent only, own RCU/WCU; LSI = table-creation only, supports strong consistency; DAX = microsecond read cache for DynamoDB (eventual consistency); TTL = zero-WCU expiry; Global Tables = multi-Region active-active. ElastiCache Valkey/Redis OSS = sorted sets, persistence, Multi-AZ failover; Memcached = simple, multi-threaded, ephemeral cache.

## Timed practice session (~40 min)

*No AWS lab today (Saturday cadence).*

1. Open the **Tutorials Dojo Free AWS Certified Solutions Architect Associate Practice Exams Sampler** (rotation #5):
   https://portal.tutorialsdojo.com/courses/free-aws-certified-solutions-architect-associate-practice-exams-sampler/
2. Take the **Timed Mode** set (~25–30 min; pace yourself at ~1.5–2 minutes per question). Target score: **75%+**.
3. Flag any question where you are split between two answers.
4. Spend the remaining **10–15 minutes** reviewing every missed or flagged question:
   - Read why the right answer fits the exact constraint (e.g., *least operational overhead* vs *most cost-effective* vs *lowest latency*).
   - Read why each distractor fails.
   - Jot down 2–3 weak services or patterns to revisit in tomorrow's Week 6 review.

**Cleanup:** No new AWS resources were created today. Do a quick 30-second check of the AWS Billing dashboard only if you skipped cleanup on any earlier lab this week.

## 5-min check (5 fresh Week 6 scenario questions)

Answer these without notes, then check the explanations below.

**Q1.** A research team runs a tightly coupled MPI simulation across 16 compute-optimized EC2 instances that require the lowest possible network latency and highest packets-per-second between nodes. Which EC2 placement strategy should they use?
- A. Spread placement group across three Availability Zones
- B. Partition placement group with 4 partitions in one Availability Zone
- C. Cluster placement group inside a single Availability Zone
- D. Dedicated Hosts with default placement

**Q2.** A company runs a Windows-based financial application on EC2 that requires a shared SMB file system integrated with AWS Managed Microsoft AD and automatic Multi-AZ failover. Which storage service meets this with the least operational overhead?
- A. Amazon EFS Regional with an Access Point
- B. Amazon FSx for Windows File Server (Multi-AZ)
- C. Amazon FSx for Lustre (Persistent)
- D. Amazon S3 mounted via Mountpoint for Amazon S3

**Q3.** An analytics platform stores 50 TB of historical parquet files in S3. Access patterns are completely unpredictable — some months old partitions are queried heavily, other months they are untouched — and the team wants automatic cost savings with no retrieval fees and no operational overhead. Which S3 storage class fits best?
- A. S3 Standard-IA with a 30-day lifecycle rule
- B. S3 Glacier Instant Retrieval
- C. S3 Intelligent-Tiering
- D. S3 One Zone-IA

**Q4.** A serverless API built on AWS Lambda queries an Amazon Aurora PostgreSQL cluster. During flash sales, thousands of concurrent Lambda invocations open new database connections, exhausting `max_connections` and causing connection timeouts. What is the most operationally efficient fix?
- A. Add 10 Aurora Read Replicas and point Lambda to the reader endpoint
- B. Place Amazon RDS Proxy in front of Aurora and point Lambda to the proxy endpoint
- C. Switch Aurora to RDS Multi-AZ DB Instance deployment
- D. Enable Amazon DAX in front of Aurora

**Q5.** A mobile game needs a real-time global leaderboard supporting sub-millisecond ranking queries (top 100 players by score), plus Multi-AZ automatic failover so leaderboard state survives a node failure. Which service should you choose?
- A. Amazon ElastiCache for Memcached with 10 nodes
- B. Amazon ElastiCache for Valkey / Redis OSS with Multi-AZ enabled
- C. Amazon DynamoDB with a Global Secondary Index
- D. Amazon RDS for PostgreSQL with a Read Replica

<details>
<summary>Answers & explanations</summary>

1. **C — Cluster placement group inside a single Availability Zone.** Cluster packs instances close together inside one AZ for non-blocking, low-latency, high-throughput networking (ideal for HPC/MPI). Spread isolates individual instances across hardware (max 7/AZ); Partition separates racks for distributed systems like Kafka/HDFS.
2. **B — Amazon FSx for Windows File Server (Multi-AZ).** Native SMB, NTFS permissions, Windows AD integration, and Multi-AZ failover out of the box. EFS is NFS (Linux); FSx for Lustre is POSIX HPC; S3 Mountpoint is not a POSIX/SMB file system.
3. **C — S3 Intelligent-Tiering.** Automatically moves objects between Frequent, Infrequent, and Archive Instant Access tiers for unpredictable access patterns with **no retrieval fees** and only a small per-object monitoring/automation fee. Standard-IA and Glacier Instant Retrieval charge per-GB retrieval fees and have minimum storage durations.
4. **B — Amazon RDS Proxy.** Pools and shares database connections across thousands of ephemeral Lambda executions, preventing connection exhaustion and also speeding up failover. Read replicas don't pool connections; Multi-AZ is for HA; DAX is only for DynamoDB.
5. **B — Amazon ElastiCache for Valkey / Redis OSS with Multi-AZ enabled.** Sorted Sets (`ZADD`/`ZREVRANGE`) are purpose-built for sub-millisecond leaderboards, and Valkey/Redis OSS supports persistence + Multi-AZ automatic failover. Memcached has no sorted sets, no persistence, and no Multi-AZ failover.

</details>

## Next

Yesterday (Day 40): DynamoDB & ElastiCache. Tomorrow (Day 42, Sunday): Week 6 review (revisiting today's misses) + a hands-on Domain 3 mini project tying together S3, DynamoDB, and compute before Week 7 begins on Monday (CloudFront, Global Accelerator, and Domain 4 cost optimization).
