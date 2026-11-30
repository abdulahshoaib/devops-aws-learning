# Day 29: EventBridge (Week 5 starts)

30 November 2026 (Monday) · Week 5 · SAA-C03 Domain 2 (resilient/decoupling)

EventBridge is AWS's event router. It reacts to events from AWS services or your own apps and sends them to targets without tying the parts together. On SAA-C03 you'll get "decouple / react to events / run on a schedule" questions where it competes with SQS and SNS. It covers SAA-C03 Domain 2 (Resilient, decoupling).

## Reading (~15 min)

- [Rules in EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html)
- [Event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html)
- [What is EventBridge Scheduler?](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)

## Lab (~40 min, free tier)

1. **SNS alert:** create SNS topic `ec2-alerts` with an email subscription, and confirm it.
2. **AWS event rule:** on the default bus, add a rule matching EC2 "EC2 Instance State-change Notification" with state `stopped`. Set the target to `ec2-alerts`. Launch a t3.micro, stop it, and you should get the email.
3. **Custom bus:** create bus `orders`. Add a rule with pattern `{"source":["app.orders"],"detail":{"amount":[{"numeric":[">",100]}]}}` and an SQS queue `big-orders` as the target.
4. **Test from CloudShell:** run `aws events put-events` once with amount 150 and once with 50. Only the first should land in the queue.
5. **Scheduler:** create a one-time EventBridge Scheduler schedule a few minutes out that sends a message to `big-orders`.

## Cleanup

terminate the instance. Delete both rules, the `orders` bus, the schedule, the queue, the SNS topic and any IAM roles that were created. Then check Billing.

## Check (5 min)

1. You need to run a Lambda every weekday at 6 AM with no servers. Which service?
2. When any EC2 instance in the account stops, the security team wants an alert. What's the least effort way?
3. Several consumers need the same order event, each filtered on different fields of the event body, from a SaaS partner. SNS or EventBridge?

## Answers

1. EventBridge Scheduler, using a cron expression.
2. An EventBridge rule on EC2 state-change events with SNS as the target.
3. EventBridge: it filters on any field of the event body and has partner event sources.

You're done when only the 150 event and the scheduled message are in `big-orders`. Tomorrow (Tuesday, Day 30) is Lambda: triggers, concurrency and limits. Send me your exam date once you've booked it with your re/Start voucher.
