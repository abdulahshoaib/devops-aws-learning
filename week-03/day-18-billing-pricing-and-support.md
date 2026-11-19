# Day 18: Billing, pricing and support

19 November 2026 (Thursday) · Week 3 · CLF-C02 Domain 4, 12% of the exam

This is Cloud Practitioner Domain 4, worth 12% of the exam, and it's also the base for SAA's cost-optimization domain. These are easy marks once the names stick.

## Reading (~15 min)

- [Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- The [Savings Plans overview](https://aws.amazon.com/savingsplans/) explains Compute vs EC2 Instance Savings Plans, and how they compare with Reserved Instances.
- [Compare AWS Support plans](https://aws.amazon.com/premiumsupport/plans/). AWS's page now lists Basic, Business Support+, Enterprise and Unified Operations. Exam questions may still use the older names (Developer, Business, Enterprise On-Ramp, Enterprise), so know which tier gets a technical account manager (TAM) and which gets the fastest response times.

## Lab (~40 min, console only, free)

1. In Billing, under Budgets, create a zero-spend budget, plus a $5 monthly cost budget that alerts at 80%.
2. In Cost Explorer, group your last 3 months of spend by service, then by region.
3. On the Free Tier page in Billing, check your usage and turn on Free Tier usage alerts.
4. In the Pricing Calculator, price one t3.micro running 24/7 three ways: On-Demand, a 1-year Compute Savings Plan, and Spot. Note how much each one saves.
5. In Organizations, look at how consolidated billing and volume discounts work, without creating anything.
6. In Billing, find the cost allocation tags page, where you'd turn on your own tags.

## Cleanup

delete the $5 test budget but keep the zero-spend one, then discard the estimate and check the Billing dashboard.

## Check (5 min)

1. A batch job can be interrupted and restarted at any time, and the goal is the lowest cost. Which pricing model fits?
2. A company has steady compute use across EC2, Fargate and Lambda and wants one discount that covers all three. What should it buy?
3. Several accounts want one bill and combined volume discounts. Which service gives them that?

## Answers

1. Spot Instances.
2. A Compute Savings Plan.
3. AWS Organizations with consolidated billing.

Tomorrow covers the second half of Domain 3: analytics, app integration, monitoring, developer tools, migration and AI/ML, plus mixed practice. Saturday is a timed practice test. Send me your Cloud Practitioner date once you've booked it with your re/Start voucher.
