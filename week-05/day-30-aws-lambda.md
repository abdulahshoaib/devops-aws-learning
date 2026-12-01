# Day 30: AWS Lambda

1 December 2026 (Tuesday) · Week 5 · SAA-C03 Domain 3 (high-performing) + Domain 2 (decoupling)

Lambda runs code on events with no servers to manage. SAA-C03 keeps asking about "serverless, event-driven, scales automatically" scenarios and Lambda's concurrency and timeout limits. It covers SAA-C03 Domain 3 (High-performing) and Domain 2 (decoupling).

## Reading (~15 min)

- [How Lambda works](https://docs.aws.amazon.com/lambda/latest/dg/concepts-basics.html)
- [Lambda concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)
- Skim the [quotas page](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html) (15 min max timeout, up to 10 GB memory and up to 10 GB `/tmp`)

## Lab (~40 min, free tier)

Reference: [Using an Amazon S3 trigger to invoke a Lambda function](https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example.html)
1. **S3 trigger:** create bucket `<you>-lambda-in` and a Python function `s3-logger` that prints the bucket and object key. Add the S3 trigger (ObjectCreated). Upload a file and check the output in CloudWatch Logs.
2. **SQS event source:** create queue `jobs` and add it as a trigger to a second function with batch size 5. Its execution role needs the AWSLambdaSQSQueueExecutionRole policy. Send 10 messages from CloudShell with `aws sqs send-message` and watch the logs as batches come in.
3. **Throttling:** set reserved concurrency on the SQS function to 0, send more messages and watch them stay in the queue. Then remove the reserved concurrency and watch the queue drain.
4. **Async invoke (optional):** run `aws lambda invoke --invocation-type Event`, then add an on-failure destination (SQS).

## Cleanup

delete both functions and the SQS trigger, the queue(s), and the bucket (empty it first). Delete the IAM roles and the `/aws/lambda/*` log groups, then check Billing.

## Check (5 min)

1. A job takes about 40 minutes per file. Lambda or something else?
2. A Lambda writing to RDS is overwhelming the database during traffic spikes. How do you cap it?
3. A latency-sensitive API has cold-start problems. What's the fix?

## Answers

1. Not Lambda, because it has a 15-minute limit. Use ECS/Fargate, Batch or Step Functions to split the work.
2. Reserved concurrency on the function, plus an SQS buffer or RDS Proxy.
3. Provisioned concurrency.

You're done when the S3 upload and the SQS batches show up in CloudWatch Logs and you've seen throttling at 0. Tomorrow (Wednesday, Day 31) is API Gateway: REST vs HTTP APIs, throttling and caching. Send me your exam date once you've booked it with your re/Start voucher.
