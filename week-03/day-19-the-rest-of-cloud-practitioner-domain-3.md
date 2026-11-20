# Day 19: The rest of Cloud Practitioner Domain 3

20 November 2026 (Friday) · Week 3 · CLF-C02 Domain 3 remainder

Tonight covers the remaining service families: analytics, app integration, monitoring, developer tools, migration and AI/ML. Domain 3 is the biggest part of CLF-C02, at 34% of the exam, and SQS, SNS and EventBridge come back later as core SAA decoupling topics.

## Reading (~15 min)

- [Analytics](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/analytics.html) covers Athena, Glue, EMR, Kinesis, Redshift and QuickSight.
- [Application Integration](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/application-integration.html) covers SQS, SNS, EventBridge and Step Functions.
- [Machine Learning](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/machine-learning.html) matches each AI service to its use case: Rekognition, Comprehend, Lex, Polly, Transcribe, Translate, Textract, Bedrock and SageMaker.
- Also know what these do: CloudWatch (metrics), CloudTrail (who made which API call), Config (resource configuration history), Systems Manager, CloudFormation, the Health Dashboard, Migration Hub and Application Migration Service, DMS, and DataSync.

## Lab (~40 min, Free Tier)

1. Create an SNS topic and a standard SQS queue, then subscribe the queue to the topic.
2. Publish a message to the topic and poll the queue to receive it. This is the fan-out pattern.
3. In CloudShell, run `aws sqs send-message` and `aws sqs receive-message` against the queue.
4. Create a CloudWatch alarm on the queue's ApproximateNumberOfMessagesVisible metric.
5. In CloudTrail Event history, find the CreateQueue and Publish calls you just made.

## Cleanup

delete the alarm, the subscription, the topic and the queue, then check the Billing dashboard.

## Check (5 min)

1. Which service lets you run SQL queries directly on data in S3 without managing servers?
2. An auditor wants to know which IAM user deleted an S3 bucket last week. Which service shows this?
3. You need to pull text and form data out of scanned invoices. Which service does that?

## Answers

1. Amazon Athena.
2. AWS CloudTrail.
3. Amazon Textract.

Tomorrow is a timed Cloud Practitioner practice test covering all domains. Send me your exam date once you've booked it with your re/Start voucher.
