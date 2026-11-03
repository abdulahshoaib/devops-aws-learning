# Day 2: IAM roles deep dive

3 November 2026 (Tuesday) · Week 1 · SAA-C03 Domain 1: Secure architectures

Go deeper on roles: trust vs permission policies, `sts:AssumeRole` and temporary credentials, EC2 instance profiles with IMDSv2, same-account role assumption with an MFA condition, and permission boundaries.

## Reading

- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [Permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)
- Backup: [Instance profiles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html)

## Lab

1. Assume a role from the CLI.
2. Use an EC2 instance profile to read from S3 with no access keys on the instance.
3. Test a permission boundary.

## Cleanup

Clean up the role, instance, instance profile and test resources you created.

## Check

The original check questions and answers for this day were not in the progress log.

Next: AWS Organizations and SCPs (OUs, SCP inheritance, deny-list vs allow-list, Control Tower overview), then KMS.
