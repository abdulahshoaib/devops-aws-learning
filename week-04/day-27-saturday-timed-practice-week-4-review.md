# Day 27: Saturday timed practice (Week 4 review)

28 November 2026 (Saturday) · Week 4 · SATURDAY TIMED PRACTICE (rotation #3: original questions)

These are 15 original SAA-C03-style questions on this week's topics: ELB, Auto Scaling, Route 53, DR and SQS/SNS. They cover Domain 2 (Resilient), plus Domains 3 and 4, and there's no lab today.

## How

give yourself 25 minutes with no notes and answer every question. Then spend 15 minutes checking the answers below and note each topic you missed. Tomorrow's review will focus on those.

1. An app needs path-based routing (`/api` goes to one group, `/images` to another) and HTTPS termination. Which load balancer?
2. A gaming backend uses UDP, needs extreme throughput and must give clients a static IP to allowlist. Which load balancer?
3. With an ALB in front, the app only sees the ALB's IP address. How do you get the client's real IP?
4. An ASG keeps EC2 instances "healthy" even though the app returns 500s. What do you change?
5. Traffic surges every weekday at 9 AM, and instances take 5 minutes to boot. Which scaling approach fits best?
6. You need average CPU at about 50% with the least configuration. Which policy?
7. You want `example.com` (the zone apex) to point to an ALB. CNAME or alias, and why?
8. Users in the EU must hit EU servers and US users must hit US servers, for legal reasons. Which routing policy?
9. You're rolling out v2 and want 10% of traffic on it, then gradually more. Which routing policy?
10. You need an RTO of a few hours at the lowest cost. Which DR strategy?
11. A minimal core (a replicated DB) runs in the DR region and app servers are only launched during a disaster. Which strategy?
12. You need an RPO/RTO of near zero, and cost isn't a concern. Which strategy?
13. The front end must accept orders even when the processing tier is down or overloaded. What's the simplest change?
14. Messages that fail repeatedly are blocking analysis of what went wrong. What do you add?
15. One S3 upload event has to trigger 3 independent consumers, and each must be able to retry on its own. Which design?

## Answers

1. ALB (Layer 7: path/host routing, TLS termination).
2. NLB (Layer 4 TCP/UDP, static or Elastic IP per AZ, ultra-low latency).
3. Read the `X-Forwarded-For` header.
4. Set the ASG health check type to ELB, so failed target-group health checks replace the instance.
5. Scheduled scaling or predictive scaling, plus a warm-up setting. Target tracking alone reacts too late.
6. Target tracking on `ASGAverageCPUUtilization` = 50.
7. An alias record. CNAMEs aren't allowed at the zone apex, and alias queries to AWS targets are free.
8. Geolocation, because it routes by user location. Latency routing is about speed, not compliance.
9. Weighted (for example 90/10, then shift).
10. Backup and restore.
11. Pilot light. In warm standby, a scaled-down copy of the full stack is already running.
12. Multi-site active-active.
13. Put an SQS queue between the tiers.
14. A dead-letter queue (with maxReceiveCount), then redrive after fixing.
15. S3 event → SNS topic → 3 SQS queues (fan-out), or EventBridge with 3 targets.

You're done when you've scored at least 12 out of 15 and listed your misses. Tomorrow (Sunday) is review plus a mini project tying the week together: an ALB and Auto Scaling group across 2 AZs, Route 53 failover, and an SQS worker. Send me your exam date once you've booked it with your re/Start voucher.
