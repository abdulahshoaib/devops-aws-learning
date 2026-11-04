# Day 3: AWS Organizations and SCPs

4 November 2026 (Wednesday) · Week 1 · SAA-C03 Domain 1: Secure architectures

Cover management vs member accounts, organizational units, SCP inheritance, deny-list vs allow-list, and the fact that SCPs are guardrails and never grant permissions. The management account is exempt from SCPs. Learn the region-deny and protect-CloudTrail patterns, plus a Control Tower overview.

## Reading

- [Service control policies (SCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [SCP evaluation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html)
- Backup: [SCP examples](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_examples.html)

## Lab

1. Create an organization.
2. Create a Sandbox OU.
3. Attach a region-deny SCP and a deny-leave-org SCP.
4. Optionally test from a member account.

## Cleanup

Clean up the test SCPs, OU and any member account you created for the lab, as far as that is practical in your organization.

## Check

The original check questions and answers for this day were not in the progress log.

Next: KMS (customer managed vs AWS managed keys, key policies, envelope encryption, S3 SSE-KMS, key rotation).
