# Day 16: Security and compliance

17 November 2026 (Tuesday) · Week 3 · CLF-C02 Domain 2, about 30% of the exam

(CLF-C02 Domain 2, about 30% of the exam)
This domain carries the most weight on Cloud Practitioner, and it's the base for SAA Domain 1. It covers who protects what and which security service does which job.

## Reading (~15 min)

- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS security services overview](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/security-services.html), which gives one line per service.
- Skim the [AWS compliance programs](https://aws.amazon.com/compliance/programs/).

## Lab (~40 min, mostly free)

1. On the IAM dashboard, confirm the root user has MFA on and no access keys, then download a credential report.
2. Create a group called `cp-readonly` with the `ReadOnlyAccess` policy and put a test user in it. In the IAM Policy Simulator, check that `s3:ListAllMyBuckets` is allowed and `ec2:RunInstances` is denied.
3. Create an IAM Access Analyzer with your account as the zone of trust, and review any external-access findings.
4. In AWS Artifact, find a SOC 2 or ISO report. Just look, and don't accept any agreements.
5. Turn on the GuardDuty free trial and generate sample findings. Then open Security Hub and note what it pulls together.

## Cleanup

delete the test user, the group and the analyzer. Turn off Security Hub, then suspend and disable GuardDuty. Check that your bill shows $0.

## Check (5 min)

1. A company needs a SOC 2 report for an auditor. Which service gives it to them?
2. Which service finds personal data in S3? Which one scans EC2 and ECR for known vulnerabilities? Which one detects crypto-mining from VPC Flow Logs?
3. Who patches the guest OS on EC2, and who patches it on RDS?

## Answers

1. AWS Artifact.
2. Macie finds the personal data, Inspector scans for vulnerabilities, and GuardDuty catches the crypto-mining.
3. You do on EC2. AWS does on RDS.

You're done when you can say in one line what each of these does: GuardDuty, Inspector, Macie, Shield, WAF, Security Hub, Detective, KMS, CloudTrail and Config. Tomorrow covers Domain 3, the core services.
