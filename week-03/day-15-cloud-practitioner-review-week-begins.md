# Day 15: Cloud Practitioner review week begins

16 November 2026 (Monday) · Week 3 · CLF-C02 Domain 1 (Cloud Concepts) and Domain 2 (shared responsibility)

Tonight covers cloud concepts and the shared responsibility model, which are easy marks on CLF-C02. They fall under Domain 1, Cloud Concepts (24% of the exam), and Domain 2, Security and Compliance (30%).

## Reading (~15 min)

- [Six advantages of cloud computing](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)
- [Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- Skim the [CLF-C02 exam guide](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html).
- Also go over the 6 Well-Architected pillars, the Cloud Adoption Framework (CAF) perspectives, and the 7 Rs of migration.

## Lab (~40 min, free, console only)

1. In the Well-Architected Tool, create a workload called "cp-review" and answer 3 or 4 Security pillar questions.
2. In AWS Artifact, find a SOC or ISO report. Artifact is the answer whenever a question asks where to get compliance reports.
3. In Trusted Advisor, look at the free core checks and note its 5 categories.
4. In the Pricing Calculator, price one t3.micro with 20 GB of gp3 storage On-Demand, then compare it with a 1-year Savings Plan.
5. Write one line each on what you manage yourself on EC2, RDS and Lambda.

## Cleanup

delete the Well-Architected workload, then check that your bill shows $0.

## Check (5 min)

1. A company wants to stop guessing capacity and pay only for what it uses. Which cloud advantage is that?
2. Who patches the guest OS on EC2, and who patches it on RDS?
3. Where can an auditor download AWS's PCI or SOC reports?

## Answers

1. Trading fixed expense for variable expense, and no longer guessing capacity.
2. You do on EC2. AWS does on RDS.
3. AWS Artifact.

Tomorrow covers Domain 2's security and compliance services, with practice questions.
