# Day 28: Sunday review + Week 4 mini project

29 November 2026 (Sunday) · Week 4 · SUNDAY REVIEW + MINI PROJECT

Today you build one small resilient, decoupled stack using this week's topics: ELB, Auto Scaling, Route 53, DR and SQS. It covers SAA-C03 Domain 2 (Resilient), plus Domains 3 and 4.

## Review (~15 min)

- Re-read your notes on the topics you missed in yesterday's 15 questions.
- Skim the [Well-Architected Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html).
- For reference, the [ALB + Auto Scaling tutorial](https://docs.aws.amazon.com/autoscaling/ec2/userguide/tutorial-ec2-auto-scaling-load-balancer.html).

## Mini project (~40 min): decoupled orders app

1. **SQS:** create queue `orders-dlq`, then queue `orders` with that DLQ attached and maxReceiveCount set to 3.
2. **Web tier:** create a launch template (t3.micro, Amazon Linux, httpd user data that serves "OK" from the instance's AZ). Create an Auto Scaling group across 2 AZs (min 1, desired 2, max 3) behind a new ALB, with ELB health checks and target tracking at 50% CPU.
3. **Worker:** in CloudShell, send 10 messages (`aws sqs send-message`). Then run a loop that receives, prints and deletes them. Leave one message undeleted to watch it land in the DLQ after 3 receives.
4. **Resilience test:** terminate one web instance. The ALB should keep serving while the ASG replaces it.
5. **Optional, Route 53:** add a health check on the ALB and a failover alias record in a test hosted zone. Delete the zone within 12 hours to avoid the zone charge.

## Cleanup

delete the Auto Scaling group, ALB, target group, launch template, both queues, the health check and hosted zone, the security groups and any IAM role. Then check Billing.

## Check (5 min)

1. Orders must survive a crash in the processing tier, and processing has spikes. Which design?
2. An ASG replaces instances only when EC2 fails, not when the app fails. What's the fix?
3. You need the zone apex pointing to an ALB with automatic failover to a static S3 site. How?

## Answers

1. SQS between the tiers, plus an ASG on the workers that scales on queue depth.
2. Set the health check type to ELB.
3. Route 53 failover routing with alias records and a health check.

You're done when the ALB stays up during the terminate test, the queue drains and one message sits in the DLQ. Tomorrow (Monday, Day 29), Week 5 starts with EventBridge: rules, event buses and Scheduler. Send me your exam date once you've booked it with your re/Start voucher.
