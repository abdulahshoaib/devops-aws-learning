# Day 11: VPC design

12 November 2026 (Thursday) · Week 2 · SAA-C03 Domain 2: Resilient architectures

Cover CIDR planning (a /16 VPC, /24 subnets, 5 reserved IPs per subnet), the fact that subnets are AZ-scoped, and that a public vs private subnet is defined by a route to an internet gateway. Cover route tables (main vs custom), the internet gateway, NAT gateway (in a public subnet, per-AZ for high availability, billed hourly plus per-GB) vs a NAT instance, and security groups (stateful, allow-only, instance level) vs network ACLs (stateless, allow and deny, numbered rules, subnet level, ephemeral ports).

## Reading

- [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- Backup: the NAT gateways page and the infrastructure security pages.

## Lab

1. Create a custom VPC `10.0.0.0/16` with a public and a private subnet in one AZ, an internet gateway, and a public route table.
2. Launch a t3.micro in the public subnet with a security group that allows SSH and HTTP from your IP.
3. Test a network ACL deny on port 80, and check whether a private instance is reachable.
4. A NAT gateway is optional, and only for 15 minutes or less if you use one.

## Cleanup

Terminate the instances, delete the NAT gateway and release its Elastic IP if you created one, then delete the VPC and check Billing.

## Check

The original check questions and answers for this day were not in the progress log.

Next: VPC connectivity (gateway vs interface endpoints, peering vs Transit Gateway, bastion vs SSM Session Manager). Saturday is timed practice with the Tutorials Dojo sampler (rotation 2).
