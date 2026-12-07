# Day 36: EC2 instance families + EBS volume types

7 December 2026 (Monday) · Week 6 · SAA-C03 Domain 3 (high-performing compute + storage)

> **Partial content.** The full nightly session for this day (reading links, step-by-step lab, and the check questions with their answers) could not be recovered. The notes below are compiled from that day's entry in the daily progress log. Resources are listed by name only, because the log does not include their links, and no content has been added.

## Topic

EC2 instance families (general M/T burstable credits, compute C, memory R/X, storage I/D, accelerated P/G/Inf; Graviton) + EBS volume types (gp3 baseline 3000 IOPS/125 MB/s independently scalable, io2 Block Express up to 256k IOPS + Multi-Attach, st1/sc1 HDD throughput/cold, can't boot), snapshots (incremental, cross-region copy, DLM, FSR, archive tier), instance store (ephemeral, lost on stop) vs EBS (AZ-scoped) vs EFS (multi-AZ, NFS, Linux).

## Resources

- EC2 instance types (verified)
- EBS volume types (verified)
- Instance store (verified)
- EBS snapshots (verified).

## Lab (free tier t2/t3.micro + up to 30 GB gp)

launch t3.micro AL2023, attach 2nd 1 GiB gp3, mkfs/mount, write file, modify gp3 IOPS/throughput live (Elastic Volumes), snapshot, copy snapshot to 2nd region, create volume in other AZ from snapshot + verify data

## Cleanup

terminate instance, delete volumes, delete snapshots in both regions, check Billing.

## Check

3 SAA-style questions.

Next: Tue Dec 8 (Day 37) EFS (performance/throughput modes, storage classes, lifecycle) vs FSx (Windows, Lustre, NetApp ONTAP) + EC2 placement groups.
