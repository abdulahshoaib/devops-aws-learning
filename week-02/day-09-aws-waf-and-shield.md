# Day 9: AWS WAF and Shield

10 November 2026 (Tuesday) · Week 2 · SAA-C03 Domain 1: Secure architectures

Cover web ACLs, rules and rule groups, AWS managed rule groups (Core rule set, Known bad inputs, IP reputation), rate-based rules, IP sets, geo match, and Count vs Block. WAF attaches to CloudFront, ALB, API Gateway REST, AppSync and a Cognito user pool; it does not attach to an NLB or to HTTP APIs. Shield Standard is free, automatic, and covers L3/L4. Shield Advanced is paid and adds a DDoS response team, cost protection, and L7 protection with WAF.

## Reading

- [How AWS WAF works](https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works.html)
- [Rate-based rule statement](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html)
- Backup: the Shield chapter and the managed rule groups list in the WAF documentation.

## Lab

1. Create an API Gateway REST API with a mock integration.
2. Create a regional web ACL with the Core rule set, a rate-based rule (limit 10), and an IP-set block.
3. Use curl to confirm 403s, and look at sampled requests.

## Cleanup

Disassociate and delete the web ACL, delete the IP set and the API. WAF can cost a few cents, prorated, so do not leave it attached.

## Check

The original check questions and answers for this day were not in the progress log.

Next: wrap Domain 1 with GuardDuty, Inspector, Macie, Security Hub, and CloudTrail vs Config (detective controls), then start Domain 2 VPC design on Thursday.
