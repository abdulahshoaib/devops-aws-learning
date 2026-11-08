# Day 7: Week 1 review and mini project

8 November 2026 (Sunday) · Week 1 · Review

This is a Week 1 review plus a mini project: a secure app bootstrap. Combine IAM least-privilege roles (an app role vs a denied role), a KMS customer managed key with a key policy that can act as a kill switch, Secrets Manager for a rotatable secret vs Parameter Store for non-secret config, and an SSE-KMS S3 bucket with a Bucket Key plus a deny-non-KMS bucket policy.

## Reading

- [SEC03-BP05 Define permission guardrails for your organization](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_permissions_define_guardrails.html)
- [SEC08-BP01 Implement secure key management](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_protect_data_rest_key_mgmt.html)

## Mini project

Build the bootstrap described above, tying together the Week 1 services.

## Cleanup

Remove the test roles, secret, parameters, bucket, and schedule deletion of the customer managed key.

## Check

The original check questions and answers for this day were not in the progress log.

Next: Monday starts Week 2 with Cognito (user pools vs identity pools, app clients, hosted UI overview).
