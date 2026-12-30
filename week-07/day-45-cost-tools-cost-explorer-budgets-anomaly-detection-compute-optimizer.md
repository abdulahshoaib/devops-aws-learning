# Day 45: Cost tools (Cost Explorer, Budgets, Cost Anomaly Detection, Compute Optimizer, Trusted Advisor, cost allocation tags, Data Exports)

30 December 2026 (Wednesday) · Week 7 · SAA-C03 Domain 4 (Design cost-optimized architectures: cost management tools)

**Why it matters:** SAA-C03 cost questions often ask "which tool?" rather than "which instance?". You need to tell apart the tool that looks back (Cost Explorer), the one that alerts on a threshold you set (Budgets), the one that spots surprises with ML (Cost Anomaly Detection), the one that right-sizes (Compute Optimizer) and the one that runs best-practice checks (Trusted Advisor).

## ~15 min reading
- Analyzing your costs with AWS Cost Explorer: https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html
- Managing your costs with AWS Budgets: https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
- Optional: Cost Anomaly Detection https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html · Compute Optimizer https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html · Cost allocation tags https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html · Trusted Advisor https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html

**Key facts to remember:**
| Tool | Remember |
|---|---|
| Cost Explorer | Looks back at past cost and usage, groups and filters by service, account, Region or tag, and forecasts future spend. Also has RI and Savings Plans **utilization and coverage** reports and purchase recommendations. The console is free, but **each API request costs $0.01** |
| AWS Budgets | You set a threshold for cost, usage, or RI/SP utilization or coverage. Alerts fire on **actual or forecasted** amounts by email or SNS. **Budget actions** can apply an IAM policy or SCP, or stop EC2/RDS instances, automatically or after approval |
| Cost Anomaly Detection | Uses ML to find unusual spend with **no fixed threshold**. Monitors can cover AWS services, a linked account, a cost category or a cost allocation tag. Alerts go out individually (SNS) or as daily or weekly email summaries. Free |
| Compute Optimizer | Right-sizing recommendations for EC2, Auto Scaling groups, EBS, Lambda, ECS on Fargate and RDS, based on CloudWatch metrics. **Memory metrics need the CloudWatch agent**. Opt in first. Basic recommendations are free |
| Trusted Advisor | Best-practice checks for cost optimization, performance, security, fault tolerance, service limits and operational excellence. **The full set of checks needs Business, Enterprise On-Ramp or Enterprise Support.** Basic and Developer get only the core security and service limit checks |
| Cost allocation tags | User-defined (for example CostCenter) or AWS-generated (aws:createdBy). They must be **activated in the management (payer) account**, apply only **from activation onward** (not back in time), and can take up to 24 h to appear |
| Data Exports / CUR | The most detailed line-item billing data, delivered to **S3**. Query it with **Athena** or visualize it in **QuickSight** |
| Others | **Cost Categories** group costs by your own rules (team, product). **Pricing Calculator** estimates cost before you build. **Organizations consolidated billing** combines usage for volume discounts and shares RI/SP discounts across accounts |

## ~40 min hands-on lab: set up cost guardrails

Use the **console** for Cost Explorer (the free route) and **CloudShell** in us-east-1 for the rest. Nothing here should cost money. Don't run Cost Explorer CLI calls in a loop, since each one costs $0.01.

**1. Cost Explorer (console, about 10 min)**
- Billing and Cost Management → Cost Explorer. Set the date range to the last 3 months, granularity Monthly, and **Group by: Service**.
- Switch to **Group by: Region**, then filter Service = EC2-Other. Note what's in it (EBS, NAT gateway hours, data transfer).
- Look at the **forecast** for the current month.
- Open **Savings Plans → Utilization report** and **Coverage report**. They're likely empty, which is fine. Remember that utilization means "am I using what I bought?" and coverage means "how much of my usage is discounted?".

**2. A forecast-based Budget with two alerts (CLI)**
```bash
ACCT=$(aws sts get-caller-identity --query Account --output text)
read -p "Alert email: " EMAIL
cat > budget.json <<'EOF'
{"BudgetName":"lab45-monthly","BudgetLimit":{"Amount":"5","Unit":"USD"},
 "TimeUnit":"MONTHLY","BudgetType":"COST"}
EOF
cat > notif.json <<EOF
[{"Notification":{"NotificationType":"ACTUAL","ComparisonOperator":"GREATER_THAN","Threshold":80,"ThresholdType":"PERCENTAGE"},
  "Subscribers":[{"SubscriptionType":"EMAIL","Address":"$EMAIL"}]},
 {"Notification":{"NotificationType":"FORECASTED","ComparisonOperator":"GREATER_THAN","Threshold":100,"ThresholdType":"PERCENTAGE"},
  "Subscribers":[{"SubscriptionType":"EMAIL","Address":"$EMAIL"}]}]
EOF
aws budgets create-budget --account-id $ACCT --budget file://budget.json \
  --notifications-with-subscribers file://notif.json
aws budgets describe-budget --account-id $ACCT --budget-name lab45-monthly \
  --query 'Budget.[BudgetName,BudgetLimit,CalculatedSpend]'
```
In the console, open the budget → **Actions** tab and walk through "Create action" to see the options (apply an IAM policy or SCP, or stop EC2/RDS instances). **Cancel without saving.**

**3. Cost Anomaly Detection (console, about 5 min)**
- Billing and Cost Management → Cost Anomaly Detection. Check whether a default **AWS services** monitor already exists. If not, create one named lab45-services.
- Add an alert subscription with **Daily summary** by email and an absolute threshold of $1. Note that **Individual alerts** need SNS.

**4. Cost allocation tags (about 5 min)**
```bash
B=lab45-tags-$RANDOM$RANDOM
aws s3api create-bucket --bucket $B --region us-east-1
aws s3api put-bucket-tagging --bucket $B --tagging 'TagSet=[{Key=CostCenter,Value=learning}]'
```
Billing and Cost Management → **Cost allocation tags**. Under AWS-generated tags, find **aws:createdBy**. Under User-defined, CostCenter may take up to 24 h to appear. Activate it later if you want to try, and note that it won't apply to past costs.

**5. Compute Optimizer and Trusted Advisor (view only, about 5 min)**
- Compute Optimizer → **Get started** → opt in for this account only (free). Recommendations need about 30 hours of metrics, so an empty page is expected.
- Trusted Advisor → **Recommendations**. See which checks your support plan unlocks, and review the free security checks (MFA on root, S3 bucket permissions, open security group ports).

## Cleanup
```bash
aws budgets delete-budget --account-id $ACCT --budget-name lab45-monthly
aws s3 rb s3://$B
rm -f budget.json notif.json
```
- Keep your **Day 1 zero-spend budget**. It's your safety net.
- Keep or delete the anomaly monitor and subscription. Both are free, and keeping them is a good idea.
- You can leave Compute Optimizer opted in (free). To undo it: Compute Optimizer → Account → Opt out.
- Check **Billing → Bills** and **Free Tier** to confirm $0 new charges.

## 5-min check
1. A company wants finance to be emailed when this month's **forecasted** spend for a dev account goes over $5,000. If actual spend passes $6,000, an SCP that blocks new EC2 launches should be applied automatically. What should a solutions architect use?
2. Several teams share one AWS Organization. Finance wants monthly costs per team. Every resource is already tagged with `Team`, but the tag doesn't show up in Cost Explorer. What is missing, and what limitation applies?
3. A company wants to know which EC2 instances are over-provisioned, including memory use, with minimal effort. What should it use?
4. A misconfigured Lambda loop caused a $900 surprise bill last month. Spend varies a lot from week to week, so a fixed threshold creates false alarms. Which service detects unusual spend automatically?

**Answers:**
1. **AWS Budgets**: a cost budget with a FORECASTED alert at the threshold, plus a **budget action** that applies the SCP when actual spend passes the second amount.
2. The `Team` tag must be **activated as a cost allocation tag in the management (payer) account**. It applies only from activation onward, so past costs aren't retagged. Then group by the tag in Cost Explorer (or use Cost Categories).
3. **AWS Compute Optimizer**, with the **CloudWatch agent** installed to collect memory metrics. Without the agent, it can't see memory use.
4. **AWS Cost Anomaly Detection**. It's ML-based, needs no fixed threshold and can alert individually by SNS or in daily or weekly summaries.

**You're done when:** you can match each scenario to the right cost tool in under 10 seconds, and your account has only the Day 1 budget (plus an optional anomaly monitor) and no lab buckets.

---
Yesterday: Day 44, EC2 pricing models. Tomorrow: Day 46, cost-optimized storage and network design (data transfer costs, NAT gateway vs VPC endpoints, gp3 vs gp2, S3 and EBS snapshot lifecycle).
