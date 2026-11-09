# Day 8: Amazon Cognito

9 November 2026 (Monday) · Week 2 · SAA-C03 Domain 1: Secure architectures

Cover user pools (authentication, the user directory, JWTs for ID, access and refresh, managed login / hosted UI, MFA, groups, social and SAML federation) vs identity pools (authorization: exchange a token for temporary AWS credentials via STS, authenticated vs guest roles, role-based and attribute-based access). Learn how to use both together, the API Gateway Cognito authorizer, and machine-to-machine `client_credentials`.

## Reading

- [What is Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)
- [Common Amazon Cognito scenarios](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-scenarios.html)

## Lab

1. Create a user pool and an app client with the CLI.
2. Create a user with `admin-create-user` and sign in with `USER_PASSWORD_AUTH`.
3. Decode the JWT.
4. Create an identity pool and exchange the token for scoped S3 credentials.

## Cleanup

Delete the identity pool, user pool, roles and bucket.

## Check

The original check questions and answers for this day were not in the progress log.

Next: AWS WAF and Shield (web ACLs, managed rules, rate-based rules, Shield Standard vs Advanced, and where WAF attaches: CloudFront, ALB, API Gateway).
