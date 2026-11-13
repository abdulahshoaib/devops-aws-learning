# Day 12: VPC connectivity

13 November 2026 (Friday) · Week 2 · SAA-C03 Domain 2: Resilient architectures

Cover gateway endpoints (S3 and DynamoDB only, a route-table entry, free) vs interface endpoints (PrivateLink ENIs, most services, hourly plus per-GB, attached to a security group, with private DNS), and endpoint policies. Cover VPC peering (one-to-one, non-transitive, no overlapping CIDRs, works cross-account and cross-region) vs Transit Gateway (hub-and-spoke, transitive, its own route tables, VPN and Direct Connect attachments). Compare a bastion host with SSM Session Manager (no inbound ports, IAM plus logging).

## Reading

- [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [What is AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- Backup: the VPC peering page and the Session Manager page.

## Lab

1. Launch a t3.micro in a private subnet with an SSM instance profile.
2. Connect with Session Manager through three interface endpoints (`ssm`, `ssmmessages`, `ec2messages`), and keep those endpoints for 30 minutes or less.
3. Add an S3 gateway endpoint and run `aws s3 ls` with no NAT. Use an endpoint policy that restricts access to one bucket.
4. Optionally create a second VPC and test peering with a ping.

## Cleanup

Terminate the instance, delete the interface endpoints first, then the gateway endpoint, peering and VPCs, and check Billing.

## Check

The original check questions and answers for this day were not in the progress log.

Next: Saturday timed practice (Tutorials Dojo sampler, rotation 2); Sunday Week 2 review and mini project; Monday Cloud Practitioner review week begins.
