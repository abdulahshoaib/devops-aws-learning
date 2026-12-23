# Day 38: S3 storage classes, lifecycle rules + S3 performance

23 December 2026 (Wednesday) · Week 6 · SAA-C03 Domain 3 (high-performing storage) + Domain 4 (cost-optimized storage)

## Topic and why it matters

S3 storage classes and lifecycle rules are among the most frequently tested SAA-C03 topics: almost every cost-optimization scenario asks you to match an access pattern, minimum duration, and retrieval time to the right tier. S3 performance tuning (prefix scaling, multipart upload, byte-range fetches, and Transfer Acceleration) shows up whenever a question mentions large files, high request rates, or global uploads.

## Reading (~15 min)

- S3 storage classes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html
- S3 lifecycle configuration: https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html
- S3 performance design patterns: https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html

Key points:
- **Storage classes**:
  - **S3 Standard**: frequent access, ≥3 AZs, 99.99% availability, no minimum storage duration or retrieval fee.
  - **S3 Express One Zone**: single-AZ directory buckets, single-digit ms latency, up to 10× faster than Standard (latency-sensitive/ML workloads).
  - **S3 Intelligent-Tiering**: automatically moves objects between Frequent, Infrequent (30d), and Archive Instant Access (90d), with optional async Archive tiers. Small monthly monitoring fee per object (objects <128 KB are not tiered), **no retrieval fees**. Best for unknown or unpredictable access patterns.
  - **S3 Standard-IA**: infrequent access, ≥3 AZs, **30-day** minimum duration, **128 KB** minimum billable size, per-GB retrieval fee.
  - **S3 One Zone-IA**: single AZ, ~20% cheaper than Standard-IA, for recreatable or secondary data.
  - **S3 Glacier Instant Retrieval**: archive data needing **millisecond** retrieval (e.g., quarterly access), **90-day** minimum duration, 128 KB min size.
  - **S3 Glacier Flexible Retrieval**: minutes to hours (Expedited 1–5 min, Standard 3–5 hr, Bulk 5–12 hr), **90-day** minimum duration.
  - **S3 Glacier Deep Archive**: lowest cost, 12 hr (Standard) or 48 hr (Bulk) retrieval, **180-day** minimum duration.
- **Lifecycle rules**:
  - **Transition actions** move objects down the storage waterfall (e.g., Standard → Standard-IA → Glacier Flexible → Deep Archive).
  - **Expiration actions** delete current objects, purge noncurrent versions, remove expired delete markers, and **abort incomplete multipart uploads** (stops hidden storage charges from failed uploads).
- **Performance**:
  - **Request rates**: **3,500 PUT/COPY/POST/DELETE** and **5,500 GET/HEAD** requests/sec **per partitioned prefix** — spread keys across prefixes to scale out.
  - **Multipart upload**: recommended for files >100 MB, **required** for files >5 GB (max object size 5 TB). Uploads parts in parallel and retries only failed parts.
  - **Byte-range fetches**: HTTP `Range` header downloads specific byte slices in parallel (faster large downloads) or reads just a file header.
  - **Transfer Acceleration**: routes long-distance uploads/downloads through CloudFront edge locations onto the AWS backbone (`bucket.s3-accelerate.amazonaws.com`).

## Hands-on lab (~40 min)

Region: one region of your choice. Cost: S3 Free Tier covers up to 5 GB Standard storage and thousands of requests; AWS CloudShell is free. Keep objects small and delete everything at the end.

1. **Create a versioned bucket**: S3 → Create bucket → name `s3-lab-day38-<your-initials>-<random>`, keep **Block all public access** enabled, enable **Bucket Versioning**, create.
2. **Lifecycle rule**: open the bucket → **Management** → **Create lifecycle rule** → name `logs-tiering`, apply to prefix `logs/`:
   - Transition current versions: **Standard-IA** after 30 days → **Glacier Flexible Retrieval** after 90 days → **Glacier Deep Archive** after 180 days.
   - Permanently delete noncurrent versions after 30 days.
   - Delete expired object delete markers or incomplete multipart uploads → check **Delete incomplete multipart uploads** after **7 days**. Save and inspect the summary timeline.
3. **Storage class test (CloudShell)**: open AWS CloudShell and upload a test object directly to Intelligent-Tiering:
   ```bash
   BUCKET="s3-lab-day38-<your-initials>-<random>"
   echo "day 38 test" > notes.txt
   aws s3 cp notes.txt s3://$BUCKET/logs/notes.txt --storage-class INTELLIGENT_TIERING
   aws s3api head-object --bucket $BUCKET --key logs/notes.txt --query '{Class:StorageClass,Version:VersionId}'
   ```
4. **Multipart upload + incomplete upload check (CloudShell)**:
   ```bash
   dd if=/dev/urandom of=sample.bin bs=1M count=15
   split -b 5m sample.bin part-

   UPLOAD_ID=$(aws s3api create-multipart-upload --bucket $BUCKET --key big/sample.bin --query UploadId --output text)
   ETAG1=$(aws s3api upload-part --bucket $BUCKET --key big/sample.bin --part-number 1 --body part-aa --upload-id $UPLOAD_ID --query ETag --output text)
   ETAG2=$(aws s3api upload-part --bucket $BUCKET --key big/sample.bin --part-number 2 --body part-ab --upload-id $UPLOAD_ID --query ETag --output text)
   ETAG3=$(aws s3api upload-part --bucket $BUCKET --key big/sample.bin --part-number 3 --body part-ac --upload-id $UPLOAD_ID --query ETag --output text)

   aws s3api list-multipart-uploads --bucket $BUCKET

   cat <<EOF > parts.json
   {"Parts":[{"ETag":$ETAG1,"PartNumber":1},{"ETag":$ETAG2,"PartNumber":2},{"ETag":$ETAG3,"PartNumber":3}]}
   EOF
   aws s3api complete-multipart-upload --bucket $BUCKET --key big/sample.bin --upload-id $UPLOAD_ID --multipart-upload file://parts.json
   ```
   (Notice how `list-multipart-uploads` showed the in-progress upload before completion—if a client crashes mid-upload, those parts sit and accrue storage charges until aborted by your 7-day lifecycle rule.)
5. **Byte-range fetch (CloudShell)**: fetch only the first 1,024 bytes of the 15 MB object and verify its size:
   ```bash
   aws s3api get-object --bucket $BUCKET --key big/sample.bin --range bytes=0-1023 first1k.bin
   wc -c first1k.bin
   ```
6. **Transfer Acceleration check**: in the S3 console → bucket **Properties** → **Transfer acceleration** → click the **Transfer Acceleration speed comparison tool** link to see direct vs accelerated upload times from your location to different AWS regions (no extra charges).

### Cleanup (do it now)

1. Confirm no incomplete multipart uploads remain: `aws s3api list-multipart-uploads --bucket $BUCKET` (if any appear, abort them with `aws s3api abort-multipart-upload`).
2. In the S3 console, select your bucket → **Empty** (this removes all object versions and delete markers) → then **Delete** the bucket.
3. In CloudShell, remove local temp files: `rm -f notes.txt sample.bin part-* parts.json first1k.bin`.
4. Open **Billing → Free Tier / Bills** to confirm there are no unexpected charges.

## 5-minute check

**Q1.** A media company stores millions of user-uploaded videos in S3. Access patterns are completely unpredictable: some videos go viral months later, while others are never watched again. The company wants to minimize storage costs with zero retrieval fees and no operational overhead. Which storage class?
A) S3 Standard-IA B) S3 Intelligent-Tiering C) S3 Glacier Instant Retrieval D) S3 One Zone-IA

**Answer: B.** S3 Intelligent-Tiering automatically moves objects between access tiers based on changing access patterns with no retrieval fees. Standard-IA and Glacier Instant Retrieval charge per-GB retrieval fees and require predictable access patterns.

**Q2.** Compliance requires keeping financial audit logs for 7 years. Logs are rarely accessed after 30 days, and if an auditor requests a file, a 12-hour restore window is acceptable. What is the most cost-effective lifecycle design?
A) Transition to S3 Standard-IA after 30 days, expire after 7 years B) Transition to S3 Glacier Instant Retrieval after 30 days, expire after 7 years C) Transition to S3 Glacier Deep Archive after 30 days, expire after 7 years D) Use S3 Intelligent-Tiering with default tiers only

**Answer: C.** S3 Glacier Deep Archive is the lowest-cost S3 storage class and supports 12-hour Standard retrieval, matching the auditor's window and the 7-year retention period.

**Q3.** Users around the world upload 8 GB raw video files to a single S3 bucket in `us-east-1`, and uploads frequently time out or fail partway through. Which combination best solves both reliability and speed?
A) S3 Multipart Upload + S3 Transfer Acceleration B) S3 Byte-Range Fetches + S3 Standard-IA C) S3 Cross-Region Replication + CloudFront origin access control D) Increase S3 prefix count + disable versioning

**Answer: A.** Files >5 GB require Multipart Upload (which also uploads parts in parallel and retries only failed parts), and Transfer Acceleration speeds up long-distance uploads over CloudFront edge locations and the AWS backbone.

**You're done when:** your 15 MB multipart upload completes, `first1k.bin` is exactly 1024 bytes, your lifecycle rule is verified, and the bucket is emptied and deleted.

---

Yesterday (Day 37): EFS vs FSx + EC2 placement groups. Tomorrow (Day 39): RDS vs Aurora (Multi-AZ, Read Replicas, Aurora Global Database, RDS Proxy).
