# Day 4: AWS KMS

5 November 2026 (Thursday) · Week 1 · SAA-C03 Domain 1: Secure architectures

Cover customer managed vs AWS managed vs AWS owned keys, key policies (plus IAM), envelope encryption with `GenerateDataKey`, encryption context, S3 SSE-KMS vs SSE-S3, S3 Bucket Keys, and the fact that cross-account use needs a customer managed key. AWS managed keys rotate yearly; rotation on a customer managed key is optional. Key deletion has a waiting period of 7 to 30 days.

## Reading

- [AWS KMS concepts](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html)
- [Using SSE-KMS on S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)

## Lab

1. Create a customer managed key and an alias.
2. Encrypt and decrypt with the CLI.
3. Create an SSE-KMS bucket with a Bucket Key.
4. Add a bucket policy that denies non-KMS uploads.
5. Test a `kms:Decrypt` denial.
6. Check the calls in CloudTrail.

## Cleanup

Delete the bucket, then schedule key deletion (7-day waiting period).

## Check

The original check questions and answers for this day were not in the progress log.

Next: Secrets Manager vs SSM Parameter Store, then Cognito, then WAF/Shield on the Saturday and Sunday cadence.
