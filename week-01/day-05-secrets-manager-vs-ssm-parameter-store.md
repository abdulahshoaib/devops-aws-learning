# Day 5: Secrets Manager vs SSM Parameter Store

6 November 2026 (Friday) · Week 1 · SAA-C03 Domain 1: Secure architectures

Know when to use which: Secrets Manager for secrets and rotation, Parameter Store for configuration. Cover String, StringList and SecureString parameters; standard (free) vs advanced Parameter Store; Secrets Manager encryption (always KMS), automatic rotation and staging labels such as `AWSCURRENT`; cost (Secrets Manager is billed; Parameter Store standard is free); and never hardcoding credentials.

## Reading

- [What is AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- Backup: [How to choose the right AWS service for managing secrets and configurations](https://aws.amazon.com/blogs/security/how-to-choose-the-right-aws-service-for-managing-secrets-and-configurations/)

## Lab

1. Create hierarchical parameters, including a String and a SecureString.
2. Create one Secrets Manager secret and retrieve it with the CLI.
3. Use an IAM policy that allows only the get you need.

## Cleanup

Delete the parameters, then schedule secret deletion (7-day waiting period; there is no charge while deletion is pending).

## Check

The original check questions and answers for this day were not in the progress log.

Next: Saturday timed practice on Week 1 Domain 1 (IAM, Organizations/SCPs, KMS, secrets); Sunday review and mini project; then Cognito.
