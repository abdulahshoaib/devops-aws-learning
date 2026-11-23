# Day 22: Elastic Load Balancing

23 November 2026 (Monday) · Week 4 · SAA-C03 Domain 2 (Resilient) and Domain 3 (High-performing)

(SAA-C03 Domain 2 Resilient + Domain 3 High-performing)
Load balancers are how you get multi-AZ availability, and nearly every SAA architecture question has one. You need to know when to choose ALB, NLB or GWLB.

## Reading (~15 min)

- [How Elastic Load Balancing works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html): LB nodes per AZ, cross-zone load balancing, internet-facing vs internal.
- Quick comparison to memorize: ALB = Layer 7 (HTTP/HTTPS, path/host/header routing, Lambda targets, WAF). NLB = Layer 4 (TCP/UDP/TLS, very high throughput, static/Elastic IP per AZ). GWLB = third-party virtual appliances (firewalls, IDS) using GENEVE.

## Lab (~40 min)

Follow [Create an Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancer-getting-started.html):
1. Launch 2 t3.micro (or t2.micro) instances in 2 different AZs, with user data that installs httpd and serves a page showing the instance ID or AZ.
2. Create a target group (HTTP:80, health check path `/`) and register both instances.
3. Create an internet-facing ALB in those 2 AZs. Its security group allows 80 from anywhere, and the instance SG allows 80 only from the ALB's SG.
4. Refresh the ALB DNS name and watch it switch between the two instances. Then stop httpd on one instance and watch that target go unhealthy and drop out.

## Cleanup

delete the ALB, then the target group, terminate both instances, delete the SGs, and check Billing. ALB charges by the hour, so don't leave it running.

## Check (5 min)

1. A partner must allowlist fixed IPs for your TCP service. Which LB?
2. You want `/api/*` to go to one fleet and `/images/*` to another, behind one DNS name. Which LB, and how?
3. You need to put a fleet of third-party firewall appliances in the traffic path. Which LB?

## Answers

1. NLB (static or Elastic IP per AZ).
2. ALB with path-based routing rules.
3. Gateway Load Balancer.

## CLF warm-ups

name the service for each.
1. Audit API calls.
2. Detect threats.
3. Cheapest archive storage.
4. Compliance reports.
5. Discount for steady 1–3 year usage.

## Answers

1. CloudTrail.
2. GuardDuty.
3. S3 Glacier Deep Archive.
4. Artifact.
5. Savings Plans or Reserved Instances.

Tomorrow is EC2 Auto Scaling behind this ALB. Send me your exam date once you've booked it with your re/Start voucher.
