# Day 24: Route 53 (DNS, routing policies, failover)

25 November 2026 (Wednesday) · Week 4 · SAA-C03 Domain 2 (resilient) + Domain 3: Route 53

Route 53 is how traffic gets steered between AZs and regions, and it is the DNS layer behind most failover designs. This maps to SAA-C03 Domain 2 (Resilient) and Domain 3 (High-performing).

## Reading (~15 min)

- [Choosing a routing policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
- [Alias vs non-alias records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html)
- [Health checks and DNS failover](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html)

## Lab (~40 min)

1. Launch 2 t3.micro instances in 2 AZs, each with an httpd user-data page that says "A" or "B". Open port 80 in their security group.
2. Create a public hosted zone with any test name, like `abdullah-lab.test-zone.com`. You don't need to register the domain. If you delete the zone within 12 hours, you aren't charged for it.
3. Create a health check (HTTP, port 80) on instance A's public IP.
4. Create two failover A records: primary goes to A (linked to the health check) and secondary goes to B.
5. In the hosted zone, use **Test record** to check that the name resolves to A. Then stop httpd on A, wait for the health check to turn unhealthy, and test again. It should now resolve to B.
6. Bonus: change the records to weighted 70/30 and test a few times.

## Cleanup

delete the records, the health check and the hosted zone, terminate both instances, delete the security group, then check Billing.

## Check (5 min)

1. You need the apex `example.com` to point at an ALB. Should you use a CNAME or an alias record?
2. Users in several regions should reach the endpoint with the lowest latency, and traffic should move away from an unhealthy region. Which setup does that?
3. You want to send 10% of traffic to a new version as a canary. Which routing policy?

## Answers

1. Alias. A CNAME can't be used at the zone apex, and alias queries to AWS targets are free.
2. Latency-based routing with health checks.
3. Weighted.

Tomorrow is multi-AZ and multi-region design, plus DR strategies (pilot light, warm standby, active-active, RPO/RTO). Send me your exam date once you've booked it with your re/Start voucher. If you'd rather I pause these nightly sessions until you've worked through the [doc](https://docs.google.com/document/d/1RNg8tVSrkJrSIjDH8eYS02imeWoxqTyqWkshXL3HmVs/edit), just say so.
