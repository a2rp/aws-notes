# Chapter 026 - Attach and Manage EBS Volumes

## What an EBS volume is

Amazon Elastic Block Store (EBS) provides block storage volumes for EC2 instances. A block volume behaves like a disk that an operating system can format and mount. It is useful for boot disks, application data, and databases that need block storage.

An EBS volume is associated with an Availability Zone. An instance generally needs to be in the same AZ to attach it. A volume can persist beyond an instance depending on its configuration and lifecycle choices. Stopping or terminating an instance does not mean that every disk and stored byte is automatically removed.

## Plan a volume

Consider:

- Capacity and expected growth
- Performance requirements and volume type
- Encryption requirements and key access
- Filesystem and mount point
- Backup and snapshot frequency
- Whether the volume should be deleted with the instance
- Whether the data needs replication or a different storage service

Check current service limits and pricing. Provisioned capacity, performance choices, snapshots, and retained volumes can affect cost.

## Attach and mount safely

A typical workflow is:

1. Create or select a volume in the instance's AZ.
2. Attach it to the intended instance.
3. Identify the device inside the operating system.
4. Format it only if it has no data that must be kept.
5. Mount it at a documented path.
6. Configure the operating system to mount it after restart if required.
7. Monitor capacity and back it up.

Formatting an existing device can destroy data. Confirm the device identifier and contents before formatting.

## Example: data volume layout

~~~text
Instance root disk: operating system and application packages
Data volume:       /var/lib/bookclub
Snapshot plan:     daily during the retention period
Encryption:        enabled according to organization policy
~~~

Separate volumes can make storage management clearer, but they do not replace application-level backups or data replication.

## Example: check filesystem capacity

On a Linux instance, administrators commonly use commands such as `lsblk` to view block devices and `df -h` to inspect mounted filesystem capacity. Read command output before choosing a device. Device names may not be stable across every instance configuration, so match the device using system information rather than guessing.

## Exercises with answers

### 1. What kind of storage does EBS provide?

**Answer:** Block storage volumes that can be attached to compatible EC2 instances.

### 2. Can a volume normally attach to an instance in a different AZ?

**Answer:** EBS volumes are AZ-scoped. The instance and volume generally need to be in the same AZ; moving data to another AZ requires a supported copy or snapshot workflow.

### 3. Why confirm the device before formatting it?

**Answer:** Formatting the wrong device can erase an existing filesystem and destroy data.

### 4. Does attaching a volume automatically make a backup?

**Answer:** No. Create and test an explicit backup or snapshot plan.

## Solved coding challenge: calculate storage growth

Write a small helper that estimates capacity after monthly growth. This example uses decimal GB for a simple estimate.

~~~python
def capacity_after_months(start_gb, growth_gb_per_month, months):
    if min(start_gb, growth_gb_per_month, months) < 0:
        raise ValueError("Inputs must not be negative")
    return start_gb + growth_gb_per_month * months

print(capacity_after_months(40, 6, 5))
~~~

**Expected output:**

~~~text
70
~~~

The estimate adds five months of growth to the starting size. Real capacity planning should allow headroom, account for filesystem overhead and workload peaks, and trigger alerts before a volume fills.

## Key takeaways

EBS is persistent block storage associated with an AZ. Plan capacity, performance, encryption, mount behavior, deletion, and backups before use. Verify device identity before any operation that could erase data.

## References

- [Amazon EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html)
- [Attach an EBS volume to an instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-attaching-volume.html)
