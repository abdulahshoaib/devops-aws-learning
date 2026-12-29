# Day 44: EC2 pricing models (On-Demand, Reserved Instances, Savings Plans, Spot, Dedicated, Capacity Reservations)

29 December 2026 (Tuesday) · Week 7 · SAA-C03 Domain 4 (Design cost-optimized architectures: cost-optimized compute)

**Why it matters:** Almost every cost question on SAA-C03 comes down to "which purchase option fits this usage pattern?" Steady 24/7 load means Savings Plans or RIs, interruptible batch work means Spot, and a short need for guaranteed capacity means a Capacity Reservation. Pick wrong and you overpay or lose the workload.

## ~15 min reading
- Amazon EC2 billing and purchasing options: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html
- What are Savings Plans?: https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html
- Optional: Best practices for Amazon EC2 Spot: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html

**Key facts to remember:**
| Option | Remember |
|---|---|
| On-Demand | No commitment, per-second billing (Linux). For short, spiky, unpredictable or brand-new workloads |
| Reserved Instances | 1 or 3 years; All / Partial / No upfront. **Standard** = biggest discount (up to ~72%) and can be sold on the RI Marketplace. **Convertible** = smaller discount but can be exchanged for another family, OS or tenancy. **Regional RI** = discount only, size-flexible within the family. **Zonal RI** = discount plus reserved capacity in one AZ |
| Savings Plans | Commit to a fixed amount per hour for 1 or 3 years. **Compute SP** (up to ~66%) applies to any EC2 family, size, Region and OS, and also to **Fargate and Lambda**. **EC2 Instance SP** (up to ~72%) is locked to one family in one Region. No capacity reservation |
| Spot | Up to ~90% off spare capacity. **2-minute interruption notice** (instance metadata + EventBridge), plus rebalance recommendations. For stateless, fault-tolerant, checkpointed or flexible work (batch, CI, big data, containers). Diversify instance types and AZs and use the price-capacity-optimized allocation strategy in ASG or EC2 Fleet |
| Dedicated Instances | Your instances run on hardware not shared with other customers. No visibility into sockets or cores |
| Dedicated Hosts | A whole physical server with socket and core visibility, for **BYOL** licensing (per-socket or per-core) and compliance. Billed per host |
| On-Demand Capacity Reservations | Guaranteed capacity in one AZ with **no term commitment**. You pay On-Demand rates whether you use it or not. Combine with Savings Plans or Regional RIs to get the discount |
| Mixed fleets | An ASG with a base of On-Demand (covered by SP or RI) plus Spot on top is the classic cheap but resilient answer |

## ~40 min hands-on lab: compare prices and run a Spot instance

Run in **AWS CloudShell** in **us-east-1**. Everything here is a free read, except one t3.micro Spot instance that runs for about 10 minutes (well under $0.01). **Do not buy any RI or Savings Plan:** purchases can't be cancelled.

**1. Live Spot prices across AZs**
```bash
export AWS_REGION=us-east-1
aws ec2 describe-spot-price-history \
  --instance-types t3.micro m5.large c5.xlarge \
  --product-descriptions "Linux/UNIX" \
  --start-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --query 'SpotPriceHistory[].[InstanceType,AvailabilityZone,SpotPrice]' --output table
```
Note how the price differs by AZ. This is why you diversify.

**2. On-Demand vs RI price for m5.large (Price List API, free)**
```bash
aws pricing get-products --region us-east-1 --service-code AmazonEC2 \
  --filters Type=TERM_MATCH,Field=instanceType,Value=m5.large \
            Type=TERM_MATCH,Field=location,Value="US East (N. Virginia)" \
            Type=TERM_MATCH,Field=operatingSystem,Value=Linux \
            Type=TERM_MATCH,Field=tenancy,Value=Shared \
            Type=TERM_MATCH,Field=preInstalledSw,Value=NA \
            Type=TERM_MATCH,Field=capacitystatus,Value=Used \
  --query 'PriceList[0]' --output text > m5.json
python3 - <<'EOF'
import json
d = json.load(open("m5.json"))
for t in d["terms"]["OnDemand"].values():
    for p in t["priceDimensions"].values():
        print("On-Demand", p["pricePerUnit"]["USD"], "/hr")
for t in d["terms"]["Reserved"].values():
    a = t["termAttributes"]
    hrs = [p["pricePerUnit"]["USD"] for p in t["priceDimensions"].values() if p["unit"] == "Hrs"]
    upf = [p["pricePerUnit"]["USD"] for p in t["priceDimensions"].values() if p["unit"] == "Quantity"]
    print(a["LeaseContractLength"], a["OfferingClass"], a["PurchaseOption"], "hourly:", hrs, "upfront:", upf)
EOF
```
Work out the effective hourly rate of the **1yr Standard No Upfront** and **3yr Standard All Upfront** options (upfront ÷ hours in term + hourly), then the % saving against On-Demand. Compare with the Spot price from step 1.

**3. Launch a one-time Spot instance**
```bash
AMI=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text)
IID=$(aws ec2 run-instances --image-id $AMI --instance-type t3.micro \
  --instance-market-options 'MarketType=spot,SpotOptions={SpotInstanceType=one-time,InstanceInterruptionBehavior=terminate}' \
  --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab44-spot}]' \
  --query 'Instances[0].InstanceId' --output text)
echo $IID
aws ec2 describe-instances --instance-ids $IID \
  --query 'Reservations[0].Instances[0].[InstanceLifecycle,SpotInstanceRequestId,State.Name,Placement.AvailabilityZone]'
aws ec2 describe-spot-instance-requests --filters Name=instance-id,Values=$IID \
  --query 'SpotInstanceRequests[0].[State,Status.Code,SpotPrice]'
```
`InstanceLifecycle` should be `spot`. The SpotPrice shown is your **max** price (it defaults to the On-Demand price). You pay the current Spot price.

**4. Interruption handling (read, don't wait for one)**
- On the instance, the notice appears at `http://169.254.169.254/latest/meta-data/spot/instance-action` (with an IMDSv2 token). It returns 404 until an interruption is scheduled.
- In EventBridge, find the event type **"EC2 Spot Instance Interruption Warning"** (console: EventBridge → Rules → Create rule → AWS events → EC2). Don't create the rule. Just note that it's how you would drain or checkpoint work.

**5. Savings Plans and RI recommendations (console, view only)**
- Billing and Cost Management → Savings Plans → **Recommendations**: choose Compute SP, 1 year, No upfront and read the suggested hourly commitment. A new or low-usage account may show none, which is fine.
- Billing and Cost Management → Reservations → **Recommendations**: note the services that RIs cover (EC2, RDS, ElastiCache, OpenSearch, Redshift).
- **Purchase nothing.**

## Cleanup
```bash
aws ec2 terminate-instances --instance-ids $IID
aws ec2 wait instance-terminated --instance-ids $IID
SIR=$(aws ec2 describe-spot-instance-requests --filters Name=instance-id,Values=$IID \
  --query 'SpotInstanceRequests[0].SpotInstanceRequestId' --output text)
aws ec2 cancel-spot-instance-requests --spot-instance-request-ids $SIR   # no-op if already closed
rm -f m5.json
```
Then open **Billing → Bills** and **Free Tier** and confirm there are no running EC2 charges. Check **Savings Plans → Inventory** and **Reservations** to confirm nothing was purchased.

## 5-min check
1. A company runs a steady 24/7 fleet of m5 instances in eu-west-1. Over the next 3 years it plans to move part of it to Fargate and Lambda and possibly to another Region. It wants the biggest discount that keeps this flexibility. What should it buy?
2. A media company runs nightly video transcoding jobs that checkpoint progress to S3 and can finish any time before 6 AM. It wants the lowest cost. Which option, and what two design practices reduce interruption impact?
3. A retailer needs guaranteed m6i capacity in one specific AZ for a 2-week sale event and does not want a 1- or 3-year commitment. What should it use?

**Answers:**
1. **Compute Savings Plan** (3-year). It covers EC2 in any family and Region plus Fargate and Lambda. An EC2 Instance SP or Standard RI would lock it to one family in one Region.
2. **Spot Instances.** Diversify across several instance types and AZs (price-capacity-optimized allocation in an ASG or EC2 Fleet), and handle the 2-minute interruption notice (EventBridge or instance metadata) to checkpoint and requeue the work.
3. An **On-Demand Capacity Reservation** in that AZ. It reserves capacity with no term and you cancel it after the event. A zonal RI also reserves capacity, but it needs a 1- or 3-year term.

**You're done when:** you can say which option to pick from a usage pattern in under 10 seconds, and your account has no running instances and no purchased commitments.

---
Yesterday: Day 43, CloudFront + Global Accelerator. Tomorrow: Day 45, cost tools (Cost Explorer, Budgets, Cost Anomaly Detection, Compute Optimizer, Trusted Advisor, cost allocation tags).
