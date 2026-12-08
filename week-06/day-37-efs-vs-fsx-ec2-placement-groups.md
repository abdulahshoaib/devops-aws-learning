# Day 37: EFS vs FSx + EC2 placement groups

8 December 2026 (Tuesday) · Week 6 · SAA-C03 Domain 3 (high-performing storage + compute), with some Domain 2 (resilience)

## Topic and why it matters

Shared file storage questions come up a lot on SAA-C03: "Linux fleet needs a shared POSIX file system" means EFS; "Windows/SMB with Active Directory" means FSx for Windows File Server; "HPC scratch linked to S3" means FSx for Lustre; "multi-protocol NFS + SMB, or a NetApp migration" means FSx for NetApp ONTAP. Placement groups are how you tune EC2 for low latency (cluster), fault isolation (spread), or big distributed systems like Hadoop/Cassandra/Kafka (partition).

## Reading (~15 min)

- EFS performance (performance modes, throughput modes): https://docs.aws.amazon.com/efs/latest/ug/performance.html
- EFS lifecycle management (Standard → IA → Archive): https://docs.aws.amazon.com/efs/latest/ug/lifecycle-management-efs.html
- Choosing an FSx file system: https://aws.amazon.com/fsx/when-to-choose-fsx/
- EC2 placement groups: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html

Key points:
- **EFS**: managed NFSv4 for Linux, pay per GB used, grows and shrinks automatically. Regional (multi-AZ, a mount target per AZ) or One Zone (cheaper, one AZ).
  - Performance mode: **General Purpose** (lowest latency, AWS recommends it) vs **Max I/O** (legacy, higher latency).
  - Throughput mode: **Elastic** (scales automatically, pay for use, the default for spiky or unknown workloads), **Provisioned** (fixed throughput no matter how much you store), **Bursting** (scales with GB stored, using burst credits).
  - Storage classes: Standard, Infrequent Access (IA), Archive. Lifecycle policies move files between them, and "transition into Standard on first access" moves them back.
  - Security: security groups on the mount targets (TCP 2049), IAM/resource policies, access points, encryption at rest (KMS) and in transit (TLS through the mount helper).
- **FSx for Windows File Server**: SMB, NTFS, AD integration, DFS, Multi-AZ option.
- **FSx for Lustre**: HPC/ML, sub-millisecond, links to S3 (lazy load, export). Scratch (temporary, no replication) vs Persistent (replicated within an AZ).
- **FSx for NetApp ONTAP**: NFS + SMB + iSCSI, snapshots, SnapMirror, works with Linux, Windows and macOS.
- **FSx for OpenZFS**: NFS, migrating ZFS on Linux, very low latency.
- **Placement groups**:
  - **Cluster**: packed in one AZ for low latency and high network throughput (HPC). Risk: correlated failure.
  - **Spread**: each instance on separate hardware, max 7 running instances per AZ per group (critical instances).
  - **Partition**: groups of instances on separate racks, up to 7 partitions per AZ, and instances can see which partition they're in (HDFS, Cassandra, Kafka).
  - No extra charge for placement groups.

## Hands-on lab (~40 min)

Region: one region of your choice. Cost: t3.micro is Free Tier eligible, EFS storage for a few KB costs about nothing, and placement groups are free.

1. **Security groups**: create `sg-efs-client` (no inbound needed if you use EC2 Instance Connect or SSM, otherwise SSH from your IP) and `sg-efs-mount` with inbound **TCP 2049 from sg-efs-client**.
2. **Placement group**: EC2 → Placement groups → Create → name `pg-spread-lab`, strategy **Spread**, spread level **Rack**.
3. **EFS**: EFS → Create file system → Customize: Regional, **Elastic** throughput, **General Purpose**, lifecycle: transition to IA after 1 day, to Archive after 90 days, and back to Standard on first access. Encryption on. Mount targets in two AZs with `sg-efs-mount`.
4. **Two instances**: launch 2× t3.micro (Amazon Linux 2023) in **different AZs** with `sg-efs-client`, both in placement group `pg-spread-lab` (Advanced details → Placement group).
5. **Mount on both** (Instance Connect):
   ```bash
   sudo dnf install -y amazon-efs-utils
   sudo mkdir -p /mnt/efs
   sudo mount -t efs -o tls fs-XXXXXXXX:/ /mnt/efs
   df -hT /mnt/efs
   ```
6. **Prove it's shared**: on instance A run `echo "hello from $(hostname)" | sudo tee /mnt/efs/hello.txt`. On instance B run `cat /mnt/efs/hello.txt`.
7. **Quick throughput feel**: `sudo dd if=/dev/zero of=/mnt/efs/test bs=1M count=200 oflag=direct`, then check the EFS Monitoring tab (throughput and IOPS graphs).
8. **Placement check**: EC2 → Instances → each instance → Details → confirm the Placement group and that the AZs differ. (A cluster group couldn't do this: it lives in a single AZ.)
9. **Optional**: create an **EFS access point** (path `/app`, POSIX uid/gid 1000) and mount with `-o tls,accesspoint=fsap-XXXX`.

### Cleanup (do it now)

1. `sudo umount /mnt/efs` on both instances, then **terminate both instances**.
2. **Delete the EFS file system** (this deletes the mount targets and access points too).
3. Delete the placement group `pg-spread-lab` and both security groups (after the instances are gone).
4. Check that no EBS volumes are left over (EC2 → Volumes), then open **Billing → Free Tier / Bills** to confirm there are no unexpected charges.

## 5-minute check

**Q1.** A company runs a Linux web tier across 3 AZs behind an ALB. All instances must read and write the same uploaded images, the size is unpredictable, and the traffic is spiky. What's the most operationally simple and cost-effective storage?
A) EBS io2 with Multi-Attach B) EFS Regional with Elastic throughput C) FSx for Lustre Scratch D) S3 mounted with an instance store cache

**Answer: B.** EFS is a shared multi-AZ NFS file system that grows automatically, and Elastic throughput handles spiky traffic. io2 Multi-Attach only works within one AZ and needs a cluster-aware file system. Lustre Scratch is for temporary HPC data.

**Q2.** A Windows .NET application on EC2 needs a shared SMB file share integrated with the company's Active Directory, and it must survive an AZ outage. Which option?
A) EFS One Zone B) FSx for Windows File Server, Multi-AZ C) FSx for Lustre Persistent D) S3 with Storage Gateway File Gateway

**Answer: B.** SMB + AD + Multi-AZ is exactly FSx for Windows File Server. EFS is NFS for Linux only.

**Q3.** An HPC job needs the lowest possible network latency and the highest packet-per-second throughput between 16 instances. Separately, a 3-node critical database must not lose more than one node to a single hardware failure. Which placement groups?
A) Partition for both B) Cluster for HPC, spread for the database C) Spread for HPC, cluster for the database D) Cluster for both

**Answer: B.** Cluster packs instances close together in one AZ for low latency. Spread puts each instance on distinct hardware (max 7 per AZ per group), which suits a small set of critical nodes.

**You're done when:** a file written on instance A is visible on instance B in another AZ, and everything is deleted.

---

Yesterday (Day 36): EC2 instance families + EBS volume types. Tomorrow (Day 38): S3 storage classes, lifecycle rules and performance (multipart upload, Transfer Acceleration, byte-range fetches).
