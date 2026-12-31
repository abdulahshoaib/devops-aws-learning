# Day 46: Cost-optimized storage & network design (data transfer, NAT gateway vs VPC endpoints, gp2→gp3, snapshot lifecycle)

31 December 2026 (Thursday) · Week 7 · SAA-C03 Domain 4 (Design cost-optimized storage and network architectures)

**Why it matters:** Many "lowest cost" SAA-C03 answers hinge on hidden line items: NAT gateway processing charges, cross-AZ traffic, idle gp2 volumes, and old snapshots. Knowing where the bytes and GBs are billed lets you pick the cheap design in seconds.

## ~15 min reading
- Overview of Data Transfer Costs for Common Architectures (AWS Architecture Blog): https://aws.amazon.com/blogs/architecture/overview-of-data-transfer-costs-for-common-architectures/
- Pricing for NAT gateways: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-pricing.html
- Optional: Gateway endpoints https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html · EBS General Purpose SSD (gp3 vs gp2) https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html · Data Lifecycle Manager https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-lifecycle.html · Snapshot archive https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-archive.html · Well-Architected Cost Optimization pillar https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html

**Key facts to remember:**
| Item | Remember |
|---|---|
| Data transfer IN | Into AWS from the internet is free |
| Data transfer OUT | To the internet is billed per GB. **CloudFront** to viewers is often cheaper, and origin to CloudFront is free |
| Same AZ | Free over private IPs. Using a public or Elastic IP costs extra |
| Cross-AZ | Billed **each way** (in and out). Multi-AZ replication and chatty cross-AZ microservices add up |
| Cross-Region | Billed per GB out of the source Region (for example S3 CRR, Aurora Global, DynamoDB global tables) |
| NAT gateway | Hourly charge **plus a per-GB processing charge**, plus normal data transfer. One per AZ for HA, which also avoids cross-AZ charges |
| Gateway endpoint (S3, DynamoDB) | **Free**, with no hourly or per-GB charge. It's a route table entry, the first fix for "private instances pull a lot from S3 through NAT" |
| Interface endpoint (PrivateLink) | Charged per hour per AZ plus per GB, but usually cheaper than NAT for heavy traffic to one AWS service (ECR, CloudWatch, Secrets Manager) |
| gp3 vs gp2 | gp3 is about 20% cheaper per GB, with a 3,000 IOPS / 125 MiB/s baseline at any size. You can add IOPS or throughput without growing the volume. gp2 IOPS scale with size (3 IOPS/GiB). Migrate in place with **Elastic Volumes**: no downtime, no detach |
| st1 / sc1 | Cheap HDD for big sequential workloads (logs, big data) or cold data. Can't be boot volumes |
| Snapshots | Incremental. **Data Lifecycle Manager** automates create, retain, copy and delete. The **Archive tier** is about 75% cheaper but has a 90-day minimum and a 24–72h restore. **Recycle Bin** protects against accidental deletion |
| Unused resources | Unattached EBS volumes, idle Elastic IPs (all public IPv4 is billed hourly) and orphaned snapshots are classic cost leaks |

## ~40 min hands-on lab (Free Tier friendly, no NAT gateway created)
Use one Region, for example us-east-1. Replace `<…>` placeholders with your own values.

1. **Find the default VPC route table and add a free S3 gateway endpoint**
   ```bash
   VPC=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[0].VpcId' --output text)
   RT=$(aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC --query 'RouteTables[0].RouteTableId' --output text)
   EP=$(aws ec2 create-vpc-endpoint --vpc-id $VPC --service-name com.amazonaws.us-east-1.s3 \
        --vpc-endpoint-type Gateway --route-table-ids $RT --query 'VpcEndpoint.VpcEndpointId' --output text)
   aws ec2 describe-route-tables --route-table-ids $RT --query 'RouteTables[0].Routes'
   ```
   You should see a route to a `pl-…` prefix list targeting `vpce-…`. That's how S3 traffic skips a NAT gateway.
2. **Price the NAT alternative on paper.** Open the AWS Pricing Calculator (https://calculator.aws/) and estimate 1 NAT gateway with 500 GB/month processed. Compare it with $0 for the gateway endpoint. Write down the monthly difference.
3. **Create a gp2 volume, then convert it to gp3 in place**
   ```bash
   AZ=$(aws ec2 describe-availability-zones --query 'AvailabilityZones[0].ZoneName' --output text)
   VOL=$(aws ec2 create-volume --availability-zone $AZ --size 1 --volume-type gp2 \
         --tag-specifications 'ResourceType=volume,Tags=[{Key=lab,Value=day46}]' --query VolumeId --output text)
   aws ec2 wait volume-available --volume-ids $VOL
   aws ec2 modify-volume --volume-id $VOL --volume-type gp3 --iops 3000 --throughput 125
   aws ec2 describe-volumes-modifications --volume-ids $VOL --query 'VolumesModifications[0].[ModificationState,TargetVolumeType]'
   ```
   Watch the state go modifying → optimizing → completed. The volume stays usable the whole time.
4. **Automate snapshots with Data Lifecycle Manager**
   - Console: EC2 → Lifecycle Manager → Create policy → EBS snapshot policy → target tag `lab=day46` → schedule every 24h, retain 2. Let it create the default role (`AWSDataLifecycleManagerDefaultRole`).
   - Look at the **Archive** option in the schedule (archive after N days) and note the 90-day minimum. **Don't enable it in the lab.**
   - Take one manual snapshot so you have something to inspect: `aws ec2 create-snapshot --volume-id $VOL --description day46`
5. **Hunt for cost leaks in your account**
   ```bash
   aws ec2 describe-volumes --filters Name=status,Values=available --query 'Volumes[].[VolumeId,Size,VolumeType]'
   aws ec2 describe-addresses --query 'Addresses[?AssociationId==null].[PublicIp,AllocationId]'
   aws ec2 describe-snapshots --owner-ids self --query 'Snapshots[].[SnapshotId,StartTime,VolumeSize]'
   ```
   Anything listed that isn't today's lab is a leak to delete, unless you still need it.

## Cleanup (do this before you stop)
```bash
aws dlm get-lifecycle-policies --query 'Policies[].[PolicyId,Description]'
aws dlm delete-lifecycle-policy --policy-id <policy-id>
for s in $(aws ec2 describe-snapshots --owner-ids self --filters Name=volume-id,Values=$VOL --query 'Snapshots[].SnapshotId' --output text); do aws ec2 delete-snapshot --snapshot-id $s; done
aws ec2 delete-volume --volume-id $VOL
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $EP
```
Then check **Billing → Bills** and **Cost Explorer**: no new EBS volumes or snapshots, and no NAT gateway or Elastic IP charges. A gateway endpoint is free, so keeping it wouldn't cost anything, but delete it to keep the account clean.

## 5-min check
1. Private-subnet EC2 instances download about 2 TB/month from S3 in the same Region through a NAT gateway, and the NAT bill is high. What's the most cost-effective change?
2. A 100 GiB gp2 volume needs 6,000 IOPS. The team plans to grow it to 2,000 GiB to get the IOPS. What's cheaper, and does it need downtime?
3. Compliance requires keeping monthly EBS snapshots for 7 years, with restores rarely needed and a restore time of up to 3 days acceptable. How do you minimize cost with minimal operational effort?
4. A web app serves large images straight from S3 to global users, and data transfer out is the biggest cost line. Which change cuts cost and improves latency?

**Answers:**
1. Add an **S3 gateway VPC endpoint** to the private subnets' route tables. It's free and removes the NAT per-GB processing charge for that traffic.
2. Change the volume to **gp3** with 6,000 provisioned IOPS at 100 GiB, using **Elastic Volumes** (modify-volume). No downtime and no detach, and much cheaper than 2,000 GiB of gp2.
3. Use **Amazon Data Lifecycle Manager** to create monthly snapshots and move them to the **EBS Snapshots Archive tier**, retaining them for 7 years. That's about 75% cheaper, and the 24–72h restore and 90-day minimum are acceptable here.
4. Put **Amazon CloudFront** in front of S3 (with OAC). Origin to CloudFront transfer is free, edge transfer is usually cheaper per GB, and caching cuts requests to S3.

**You're done when:** you can say where a byte is billed (internet out, cross-AZ, cross-Region, NAT processing) and pick the free or cheaper fix, and your account has no lab volumes, snapshots, DLM policies or endpoints left.

---
Yesterday: Day 45, cost tools (Cost Explorer, Budgets, Anomaly Detection). Tomorrow: Day 47, serverless and managed-service cost patterns (Lambda memory/duration and Graviton, Fargate Spot, DynamoDB on-demand vs provisioned, Aurora Serverless v2, S3 Intelligent-Tiering vs lifecycle).
