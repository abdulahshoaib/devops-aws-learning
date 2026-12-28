# Day 43: CloudFront (origins, OAC, caching, signed URLs/cookies) + Global Accelerator

28 December 2026 (Monday) · Week 7 · SAA-C03 Domain 3 (high-performing network architectures) + Domain 1 (secure access to content)

**Why it matters:** "Global users + slow/insecure content delivery" is a classic SAA scenario. You must know when CloudFront (HTTP caching at the edge, OAC to lock down S3, signed URLs/cookies for paid content) beats Global Accelerator (static anycast IPs, TCP/UDP, fast regional failover), and the reverse.

## ~15 min reading
- Restrict access to an Amazon S3 origin (OAC): https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html
- Serve private content with signed URLs and signed cookies: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html
- What is AWS Global Accelerator?: https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html
- Optional: Control the cache key with a policy: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html

**Key facts to remember:**
| Topic | Remember |
|---|---|
| Origins | S3 bucket, ALB, EC2, API Gateway, any HTTP server (custom origin); origin groups = failover origin |
| OAC vs OAI | OAC is the current way to lock S3 to CloudFront (supports SSE-KMS, all Regions); OAI is legacy |
| Cache key | Cache policy decides what is in the key (headers, cookies, query strings); fewer = better hit ratio. Origin request policy forwards extra values without adding them to the key |
| TTL / freshness | Cache-Control max-age from origin + min/default/max TTL; invalidations clear early (first 1,000 paths/month free) |
| Signed URL vs cookie | Signed URL = one file (or client without cookies); signed cookies = many files (whole premium section, HLS segments) |
| Geo restriction | Allow/deny list by country at the edge |
| Security at edge | Free AWS Shield Standard; attach AWS WAF; HTTPS with ACM cert (must be in **us-east-1** for CloudFront) |
| Global Accelerator | 2 static anycast IPs, AWS backbone, TCP/UDP (non-HTTP: gaming, VoIP, IoT), health-check failover in seconds, no caching. Endpoints: ALB, NLB, EC2, Elastic IP |

## ~40 min hands-on lab: private S3 site behind CloudFront with OAC

Run in **AWS CloudShell**, **us-east-1**. CloudFront has an always-free tier (1 TB out + 10M requests/month), and S3 cost is cents at most. Use pay-as-you-go and **PriceClass_100**. Skip a Global Accelerator lab: it bills a fixed hourly fee from the moment it's created.

**1. Private bucket + content**
```bash
export AWS_REGION=us-east-1
SUFFIX=$RANDOM$RANDOM
BUCKET=lab43-cf-$SUFFIX
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
aws s3api create-bucket --bucket $BUCKET
echo "<h1>Day 43 v1</h1>" > index.html
aws s3 cp index.html s3://$BUCKET/index.html --content-type text/html --cache-control "max-age=86400"
```
(Block Public Access stays ON, which is the default.)

**2. Origin Access Control**
```bash
OAC_ID=$(aws cloudfront create-origin-access-control \
  --origin-access-control-config Name=lab43-oac-$SUFFIX,SigningProtocol=sigv4,SigningBehavior=always,OriginAccessControlOriginType=s3 \
  --query OriginAccessControl.Id --output text)
```

**3. Distribution** (managed policy *CachingOptimized* = `658327ea-f89d-4fab-a63d-7e88639e58f6`)
```bash
cat > dist.json <<EOF
{"CallerReference":"lab43-$SUFFIX","Comment":"lab43","Enabled":true,"DefaultRootObject":"index.html",
 "PriceClass":"PriceClass_100",
 "Origins":{"Quantity":1,"Items":[{"Id":"s3origin","DomainName":"$BUCKET.s3.us-east-1.amazonaws.com",
   "S3OriginConfig":{"OriginAccessIdentity":""},"OriginAccessControlId":"$OAC_ID"}]},
 "DefaultCacheBehavior":{"TargetOriginId":"s3origin","ViewerProtocolPolicy":"redirect-to-https",
   "CachePolicyId":"658327ea-f89d-4fab-a63d-7e88639e58f6"}}
EOF
read DIST_ID DOMAIN <<< $(aws cloudfront create-distribution --distribution-config file://dist.json \
  --query 'Distribution.[Id,DomainName]' --output text)
echo $DIST_ID $DOMAIN
```

**4. Bucket policy: only this distribution may read**
```bash
cat > policy.json <<EOF
{"Version":"2012-10-17","Statement":[{"Sid":"AllowCloudFrontOAC","Effect":"Allow",
 "Principal":{"Service":"cloudfront.amazonaws.com"},"Action":"s3:GetObject",
 "Resource":"arn:aws:s3:::$BUCKET/*",
 "Condition":{"StringEquals":{"AWS:SourceArn":"arn:aws:cloudfront::$ACCOUNT:distribution/$DIST_ID"}}}]}
EOF
aws s3api put-bucket-policy --bucket $BUCKET --policy file://policy.json
aws cloudfront wait distribution-deployed --id $DIST_ID   # ~5-10 min; read the Global Accelerator page meanwhile
```

**5. Test caching and lockdown**
```bash
curl -sI https://$DOMAIN/ | grep -i x-cache    # 1st: Miss from cloudfront
curl -sI https://$DOMAIN/ | grep -i x-cache    # 2nd: Hit from cloudfront
curl -sI https://$BUCKET.s3.us-east-1.amazonaws.com/index.html | head -1   # 403: direct S3 blocked
```

**6. Stale cache + invalidation**
```bash
echo "<h1>Day 43 v2</h1>" > index.html
aws s3 cp index.html s3://$BUCKET/index.html --content-type text/html --cache-control "max-age=86400"
curl -s https://$DOMAIN/          # still v1 (cached for 24 h)
INV=$(aws cloudfront create-invalidation --distribution-id $DIST_ID --paths "/index.html" --query Invalidation.Id --output text)
aws cloudfront wait invalidation-completed --distribution-id $DIST_ID --id $INV
curl -s https://$DOMAIN/          # now v2
```
Think about it: in production, versioned file names (app.v2.js) beat invalidations.

## Cleanup (do it today)
```bash
# 1. Disable the distribution
aws cloudfront get-distribution-config --id $DIST_ID > cfg.json
ETAG=$(jq -r .ETag cfg.json)
jq '.DistributionConfig | .Enabled=false' cfg.json > disabled.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG --distribution-config file://disabled.json
aws cloudfront wait distribution-deployed --id $DIST_ID
# 2. Delete it
ETAG=$(aws cloudfront get-distribution --id $DIST_ID --query ETag --output text)
aws cloudfront delete-distribution --id $DIST_ID --if-match $ETAG
# 3. Delete the OAC
ETAG=$(aws cloudfront get-origin-access-control --id $OAC_ID --query ETag --output text)
aws cloudfront delete-origin-access-control --id $OAC_ID --if-match $ETAG
# 4. Empty and delete the bucket
aws s3 rb s3://$BUCKET --force
rm -f dist.json policy.json cfg.json disabled.json index.html
```
Then open **Billing → Bills** and **Free Tier** and check that nothing new is accruing.

## 5-min check

**Q1.** A company serves static assets from a private S3 bucket to users worldwide. Latency is high, and the security team says users must not be able to fetch objects directly from S3. Which solution meets both needs?
A) Enable S3 Transfer Acceleration and make the bucket public
B) CloudFront with Origin Access Control and a bucket policy limited to the distribution's ARN
C) Global Accelerator in front of the S3 bucket
D) Cross-Region Replication to a bucket in every Region

<details><summary>Answer</summary>B. CloudFront caches at edge locations, and OAC + an AWS:SourceArn condition means only that distribution can read the bucket. Global Accelerator doesn't take S3 as an endpoint and doesn't cache; CRR doesn't block direct access.</details>

**Q2.** A multiplayer game runs on UDP behind NLBs in two Regions. Players need fixed IP addresses to allow-list, and traffic must fail over to the healthy Region within seconds. What should the architect use?
A) CloudFront with an origin group
B) Route 53 failover routing with a low TTL
C) AWS Global Accelerator with endpoint groups in both Regions
D) An ALB in each Region with Elastic IPs

<details><summary>Answer</summary>C. Global Accelerator gives two static anycast IPs, supports UDP, and fails over on health checks without depending on DNS caching. CloudFront is HTTP(S) only; Route 53 failover depends on client DNS TTLs; ALBs don't support UDP or Elastic IPs.</details>

**Q3.** A video platform lets paying subscribers stream courses. Each course is hundreds of HLS segment files. Content is served through CloudFront. How should access be restricted with the least change to the player's URLs?
A) CloudFront signed URLs for each segment
B) CloudFront signed cookies
C) S3 presigned URLs
D) Geo restriction

<details><summary>Answer</summary>B. Signed cookies cover many files without changing their URLs; signed URLs are best for single files. S3 presigned URLs skip CloudFront, and geo restriction is about countries, not subscriptions.</details>

**You're done when:** you saw Miss → Hit, got a 403 from direct S3, watched an invalidation serve v2, and the distribution, OAC and bucket are deleted.

---
Yesterday: Week 6 review (DynamoDB TTL → S3 archive). Tomorrow (Day 44): Domain 4 cost optimization: EC2 pricing models (On-Demand, Reserved Instances, Savings Plans, Spot, Dedicated).
