# Day 23: EC2 Auto Scaling

24 November 2026 (Tuesday) · Week 4 · SAA-C03 Domain 2 (Resilient) and Domain 4 (Cost-optimized)

(SAA-C03 Domain 2 Resilient + Domain 4 Cost-optimized)
Auto Scaling replaces unhealthy instances and adds or removes capacity to match demand. That's the "highly available + cost-effective" answer in many SAA questions.

## Reading (~15 min)

- [What is Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Target tracking scaling policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)
- Memorize: launch template → Auto Scaling group (min/desired/max). Policy types: target tracking (keep CPU at X%), step, scheduled (known peaks), predictive (ML forecast). Turn on ELB health checks so the ASG replaces instances that fail the app check, not just EC2 status checks.

## Lab (~40 min)

Follow [Tutorial: Set up a scaled and load-balanced application](https://docs.aws.amazon.com/autoscaling/ec2/userguide/tutorial-ec2-auto-scaling-load-balancer.html):
1. Create a launch template: t3.micro (or t2.micro), with user data that installs httpd and shows the instance ID/AZ.
2. Create an Auto Scaling group across 2 AZs with min 1, desired 2, max 3. Attach it to a new ALB and target group, and turn on ELB health checks.
3. Add a target tracking policy for average CPU at 50%.
4. Terminate one instance and watch the ASG replace it. Optional: run `stress` or `yes > /dev/null` on one instance and watch it scale out.

## Cleanup

delete the Auto Scaling group (this terminates its instances), then the ALB, target group, launch template and security groups. Check Billing.

## Check (5 min)

1. Traffic spikes every weekday at 9 AM, and instances take 5 minutes to boot. What's the best scaling approach?
2. Instances pass EC2 status checks but the app returns 500s, and the ASG doesn't replace them. What's the fix?
3. Keep a web tier at about 60% CPU with the least effort. Which policy?

## Answers

1. Scheduled scaling (or predictive scaling) before 9 AM.
2. Switch the ASG health check type to ELB.
3. Target tracking.

## CLF warm-ups

name the service for each.
1. Global DNS.
2. Edge CDN.
3. Managed relational DB.
4. Serverless NoSQL.
5. Best-practice checks across cost and security.

## Answers

1. Route 53.
2. CloudFront.
3. RDS.
4. DynamoDB.
5. Trusted Advisor.

Tomorrow is Route 53 (routing policies, health checks, failover). Send me your exam date once you've booked it with your re/Start voucher.
