# Day 39: RDS vs Aurora (Multi-AZ, Read Replicas, Aurora Global Database, RDS Proxy)

24 December 2026 (Thursday) · Week 6 · SAA-C03 Domain 3 (high-performing databases) + Domain 2 (resilient architectures)

## Topic and why it matters

Relational database architecture is one of the highest-weight topics on SAA-C03: exam scenarios routinely test whether you know the difference between Multi-AZ (synchronous HA/failover) and Read Replicas (asynchronous read scaling and cross-region DR), when to choose Aurora over standard RDS, and how RDS Proxy protects databases from Lambda connection storms.

## Reading (~15 min)

- Amazon RDS Multi-AZ deployments: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html
- Amazon RDS Read Replicas: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html
- Amazon Aurora overview: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html
- Amazon Aurora Global Databases: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html
- Amazon RDS Proxy: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html

Key points:

- **RDS Multi-AZ (High Availability, not read scaling)**:
  - **Multi-AZ DB instance**: synchronous replication to 1 standby in a second AZ. The standby cannot serve reads. Automatic DNS failover (~60–120s) keeps the same endpoint.
  - **Multi-AZ DB cluster**: 1 writer + 2 readable standbys across 3 AZs (semi-synchronous replication, faster failover ~35s, standbys serve read traffic).
- **RDS Read Replicas (Read scaling & cross-region DR)**:
  - **Asynchronous** replication (up to 5 per RDS DB; same-region or cross-region). Offloads read-heavy reporting/analytics. App connects to the replica's separate endpoint. Can be manually promoted to a standalone DB for DR.
- **Amazon Aurora (MySQL & PostgreSQL compatible)**:
  - **Shared, auto-scaling storage volume**: 6 copies across 3 AZs (tolerates losing 2 copies for writes, 3 for reads), auto-grows in 10 GB increments up to **128 TiB**, self-healing.
  - **Up to 15 Aurora Replicas** sharing the same storage (typical lag <100 ms, failover <30s).
  - **Endpoints**: **Cluster (writer)** endpoint, **Reader** endpoint (load-balances connections across replicas), and **Custom** endpoints (e.g., route analytics to dedicated larger replicas).
  - **Aurora Serverless v2**: scales capacity in fine-grained ACUs in fractions of a second for spiky or unpredictable workloads.
  - **Aurora Global Database**: 1 primary region + up to 5 secondary read-only regions with storage-level replication (**<1s lag**), **RPO ~1s** and **RTO <1 min** cross-region failover.
- **Amazon RDS Proxy**:
  - Managed **connection pooler** sitting between your app (especially **AWS Lambda**) and RDS/Aurora. Prevents connection exhaustion under sudden concurrency spikes, reduces failover time by up to ~66%, and enforces **IAM authentication** + **Secrets Manager** credentials.
- **Well-Architected link**: Reliability (Multi-AZ failover, Global Database cross-region DR) and Performance Efficiency (Read Replicas, Aurora shared storage, RDS Proxy connection pooling).

## Hands-on lab (~40 min)

Region: one region of your choice. Cost: a Single-AZ `db.t4g.micro` RDS PostgreSQL instance (20 GB gp3) and a `t3.micro` EC2 client are covered by the AWS Free Tier (750 hrs/month). Creating a temporary `db.t4g.micro` Read Replica for ~15 min counts toward Free Tier RDS hours (or costs <$0.01 if you're past Free Tier). Do **not** launch Aurora or RDS Proxy in this lab (neither is Free Tier).

1. **Create security groups (keep the DB private)**:
   - `lab39-ec2-sg`: default VPC, no inbound rules needed (we'll use EC2 Instance Connect / SSM).
   - `lab39-rds-sg`: default VPC, inbound **PostgreSQL (TCP 5432)** from source `lab39-ec2-sg` only.
2. **Create a Free Tier RDS PostgreSQL instance**:
   - RDS → **Create database** → Standard create → **PostgreSQL** → Template: **Free tier** (`db.t4g.micro`, Single-AZ, 20 GB storage).
   - DB identifier: `lab39-pg`, master username `postgres`, set a lab password.
   - Connectivity: Default VPC, **Public access: No**, attach `lab39-rds-sg`.
   - Under **Additional configuration**, confirm **Enable automated backups** is checked (required for Read Replicas; 1-day retention is fine). Create database (~5 min).
3. **Launch a client EC2 instance & seed data**:
   - Launch a Free Tier `t3.micro` (Amazon Linux 2023) in the default VPC with `lab39-ec2-sg` (assign public IP or use SSM/Instance Connect Endpoint to connect).
   - Connect via EC2 Instance Connect, install the Postgres client (`sudo dnf install -y postgresql15`), and connect to `lab39-pg` using its endpoint:
     ```bash
     psql -h <primary-endpoint> -U postgres -d postgres
     ```
   - Run:
     ```sql
     CREATE TABLE orders (id SERIAL PRIMARY KEY, item TEXT, created_at TIMESTAMPTZ DEFAULT now());
     INSERT INTO orders (item) VALUES ('keyboard'), ('monitor'), ('usb-c-hub');
     SELECT * FROM orders;
     \q
     ```
4. **Create and test a Read Replica**:
   - In RDS, select `lab39-pg` → **Actions → Create read replica** → identifier `lab39-pg-replica`, `db.t4g.micro`, same region, same VPC & `lab39-rds-sg`, **Public access: No**. Wait until status is **Available**.
   - From the EC2 instance, connect to the **replica endpoint** (`psql -h <replica-endpoint> -U postgres -d postgres`):
     - Run `SELECT * FROM orders;` — verify all 3 rows replicated.
     - Run `INSERT INTO orders (item) VALUES ('mouse');` — observe the `cannot execute INSERT in a read-only transaction` error.
   - Reconnect to the **primary endpoint**, insert `'mouse'`, then query the **replica endpoint** again to see asynchronous replication in action.
5. **Explore Aurora & RDS Proxy options (read-only, no launch)**:
   - Open **RDS → Create database → Amazon Aurora** and inspect the **Cluster storage configuration**, **Aurora Serverless v2** ACU slider, and **Multi-AZ** options — then cancel without creating.
   - Open **RDS → Proxies → Create proxy** to see how it binds to a **Secrets Manager** secret, IAM auth, and target RDS/Aurora DB — then cancel without creating.

### Cleanup (mandatory)

1. In **RDS → Databases**, delete `lab39-pg-replica` (uncheck **Create final snapshot** and check **Delete automated backups**).
2. Delete `lab39-pg` (uncheck **Create final snapshot**, check **Delete automated backups**, acknowledge). Wait until both disappear.
3. Terminate the `t3.micro` EC2 instance.
4. Delete `lab39-rds-sg` and `lab39-ec2-sg`.
5. Open **Billing → Free Tier / Bills** to confirm no unexpected charges.

## 5-minute check

**Q1.** An e-commerce app runs on RDS PostgreSQL (Multi-AZ DB instance). Every Monday morning, an internal BI tool runs heavy `SELECT` queries that slow down customer checkout writes. The team wants to offload reporting reads with minimal operational effort. What should they do?
A) Enable Multi-AZ and point the BI tool to the standby instance B) Create an RDS Read Replica and point the BI tool to the replica endpoint C) Increase EBS IOPS on the standby instance D) Move the database to a larger instance class only on Mondays

**Answer: B.** A standard Multi-AZ standby cannot serve read traffic — it is strictly for synchronous HA failover. Creating an RDS Read Replica offloads read-heavy BI queries onto a separate endpoint without impacting checkout writes.

**Q2.** A fintech app uses AWS Lambda behind API Gateway to write to an Aurora PostgreSQL cluster. During flash traffic spikes, thousands of concurrent Lambda invocations open new database connections and exhaust `max_connections`, causing errors. What is the best AWS-native fix?
A) Add 10 Aurora Read Replicas B) Put Amazon RDS Proxy in front of the Aurora cluster and connect Lambda to the proxy endpoint C) Switch Aurora to Multi-AZ DB instance mode D) Enable Aurora Global Database

**Answer: B.** RDS Proxy pools and shares database connections across thousands of Lambda invocations, preventing connection exhaustion and also speeding up failover. Read Replicas don't solve write connection exhaustion.

**Q3.** A global SaaS platform runs on Aurora MySQL in `us-east-1` and needs low-latency local reads for European users in `eu-west-1`, plus cross-region disaster recovery with RPO < 5 seconds and RTO < 2 minutes. Which architecture meets both requirements?
A) Standard RDS MySQL with a cross-region Read Replica B) Scheduled automated RDS snapshots copied to `eu-west-1` C) Amazon Aurora Global Database with a secondary cluster in `eu-west-1` D) Multi-AZ RDS MySQL in `us-east-1` with CloudFront

**Answer: C.** Aurora Global Database replicates at the storage layer with typical lag <1 second (RPO ~1s), serves local low-latency reads in secondary regions, and supports cross-region promotion in under 1 minute (RTO <1 min).

**You're done when:** you've queried replicated rows from `lab39-pg-replica`, seen the read-only `INSERT` rejection, and deleted both DB instances, the EC2 client, and both security groups.

---

Yesterday (Day 38): S3 storage classes, lifecycle rules + S3 performance. Tomorrow (Day 40): DynamoDB + ElastiCache (Redis/Valkey vs Memcached).
