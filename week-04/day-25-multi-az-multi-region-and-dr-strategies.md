# Day 25: Multi-AZ, multi-region and DR strategies

26 November 2026 (Thursday) · Week 4 · SAA-C03 Domain 2 (resilient): Multi-AZ/multi-region + DR strategies

Multi-AZ keeps you running when one AZ fails (high availability). Multi-region is your disaster recovery plan. SAA-C03 asks you to pick a DR strategy from a stated RPO/RTO and budget. This maps to Domain 2 (Resilient) and touches Domain 4 (Cost).

## Reading (~15 min)

- [Disaster recovery options in the cloud (AWS whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html): backup and restore → pilot light → warm standby → multi-site active-active, with RPO/RTO and cost for each.
- Skim [Copy an AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/CopyingAMIs.html) and the [S3 replication walkthrough](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-walkthrough1.html).

## Lab (~40 min): a small "pilot light" setup

1. Create two versioned S3 buckets, one in Region A (for example us-east-1) and one in Region B (for example us-west-2). Add a replication rule from A to B and let it create the IAM role. Upload a file and confirm it shows up in B.
2. In Region A, launch a t3.micro with an httpd user-data page. Create an AMI from it.
3. Copy that AMI to Region B. Start a timer, launch an instance from the copy, and stop the timer when the page loads. That time is your rough RTO.
4. Note which DR strategy this is: data replicated, compute off until needed = pilot light.

## Cleanup

terminate both instances. Deregister both AMIs and delete their snapshots. Empty and delete both buckets, including all versions. Delete the replication IAM role. Check Billing.

## Check (5 min)

1. You need RPO and RTO in minutes, at the lowest cost that meets them. A scaled-down but always-running copy in a second region is acceptable. Which strategy?
2. Your RDS database must survive an AZ failure with automatic failover. Which feature? Is that DR or HA?
3. The business accepts a 24-hour RTO and wants the cheapest option. Which strategy?

## Answers

1. Warm standby.
2. RDS Multi-AZ. That's HA within one region. For regional DR, use cross-region read replicas or Aurora Global Database.
3. Backup and restore.

Tomorrow is decoupling: SQS (standard vs FIFO, visibility timeout, DLQs) and SNS fan-out. Send me your exam date once you've booked it with your re/Start voucher.
