# Day 26: Decoupling with SQS and SNS fan-out

27 November 2026 (Friday) · Week 4 · SAA-C03 Domain 2 (resilient) + Domain 3: Decoupling with SQS + SNS fan-out

Queues and topics let parts of a system fail or scale independently. SAA-C03 often asks you to "decouple" a design, and these are the services it expects. This covers Domain 2 (Resilient) and Domain 3 (High-performing).

## Reading (~15 min)

- [SQS queue types: standard vs FIFO](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-queue-types.html)
- [Visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) and [dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [SNS fan-out to SQS](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html)

## Lab (~40 min, console or CloudShell, within Free Tier)

1. Create SQS standard queues `billing` and `shipping`, plus `billing-dlq`. On `billing`, add a redrive policy pointing to `billing-dlq` with maxReceiveCount = 2.
2. Create an SNS topic `orders`. Subscribe both queues to it with raw message delivery on, and let the console add the access policy. Add a filter policy on `shipping` so it only gets messages with the attribute `type = physical`.
3. Publish two messages, one with `type=physical` and one with `type=digital`. Check that `billing` got both and `shipping` got only one.
4. Poll `billing` without deleting the message. It disappears for the visibility timeout, then comes back. After the 2nd receive it moves to `billing-dlq`. Try a redrive back to the source queue.
5. Optional: create `test.fifo`, send 3 messages with the same message group ID, and confirm they arrive in order.

## Cleanup

delete the subscriptions, the SNS topic and all the queues (including the DLQ and the FIFO queue). Then check Billing.

## Check (5 min)

1. An order system must process each payment exactly once and in order for each customer. Which queue type, and what do you use as the message group ID?
2. One upload event has to trigger thumbnailing, virus scanning and analytics, each scaling on its own. Which design?
3. Workers sometimes take 5 minutes, and messages are being processed twice. What do you change?

## Answers

1. A FIFO queue, with customer ID as the message group ID.
2. SNS topic → 3 SQS queues (fan-out).
3. Raise the visibility timeout above the processing time, or have workers call ChangeMessageVisibility while they run.

Tomorrow (Saturday) is a timed practice session: 15 original scenario questions on this week's topics (ELB, Auto Scaling, Route 53, DR, SQS/SNS). Send me your exam date once you've booked it with your re/Start voucher.
