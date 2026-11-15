# Day 14: Week 2 review and mini project

15 November 2026 (Sunday) · Week 2 · Review

Tonight you combine this week's topics into one locked-down private workload, which is a very common SAA scenario.

## Reading (~15 min)

- [Infrastructure protection](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/infrastructure-protection.html) and [Protecting networks](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/protecting-networks.html), both from the Well-Architected Security pillar.
- Quick recap: Cognito user pools handle sign-in and issue tokens, while identity pools hand out temporary AWS credentials. WAF attaches to CloudFront, ALB, API Gateway, AppSync and Cognito, but not to an NLB. CloudTrail records who called which API, and Config tracks resource state and compliance. Security groups are stateful, and network ACLs are stateless.

## Lab (~40 min): a private workload with no internet path

1. Create a VPC with `10.20.0.0/16`, one public /24 subnet and one private /24 subnet. Don't add a NAT gateway.
2. Launch a t3.micro in the private subnet with no public IP, no key pair, and an instance profile with `AmazonSSMManagedInstanceCore`.
3. Add interface endpoints for `ssm`, `ssmmessages` and `ec2messages`, with private DNS on and a security group that allows 443 from the VPC. Connect through Session Manager.
4. Add an S3 gateway endpoint to the private route table, with an endpoint policy that allows only your test bucket. Create that bucket with SSE-S3 default encryption, and give it a bucket policy that denies access unless `aws:SourceVpce` matches your endpoint ID.
5. From the instance, `aws s3 ls s3://<your-bucket>` should work and any other bucket should be denied. From your laptop, your test bucket should be denied too.
6. Find the StartSession event in CloudTrail Event history. Add the Config rule `s3-bucket-server-side-encryption-enabled` and check that it shows Compliant.

## Cleanup

terminate the instance, then delete the three interface endpoints (they bill hourly), the gateway endpoint, the Config rule, and the recorder and delivery channel. Empty and delete the bucket, delete the VPC, and check Billing.

## Check (5 min)

1. A private-subnet app must read from S3 at the lowest cost, with no internet access. What do you use?
2. Ops wants shell access to private EC2 instances with no inbound ports and full audit logs. What do you use?
3. Mobile users sign in, then upload straight to their own S3 prefix with temporary credentials. What do you use?

## Answers

1. An S3 gateway endpoint, which is free. A NAT gateway or an interface endpoint would cost more.
2. SSM Session Manager rather than a bastion host.
3. A Cognito user pool plus an identity pool, with an IAM role that uses a policy variable to limit each user to their own prefix.

You're done when the bucket can only be reached through your endpoint and everything is cleaned up. CP review week starts tomorrow with cloud concepts and the shared responsibility model. Send me your exam date once you've booked it.
