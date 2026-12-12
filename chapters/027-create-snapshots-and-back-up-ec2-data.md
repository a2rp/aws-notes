# Chapter 027 - Create Snapshots and Back Up EC2 Data

## What a snapshot is

An EBS snapshot is a point-in-time backup of a volume. Snapshots are commonly used to restore a volume, create another volume, or support a recovery plan. Snapshot storage and retention can incur charges, so define what is protected and how long copies are kept.

A snapshot is not the same as a tested recovery. A backup matters only if it can be restored and the application can use the restored data.

## Plan backup scope

For each workload, identify:

- Which volumes and data are important
- How often changes can be lost, which informs recovery point objective (RPO)
- How quickly service must return, which informs recovery time objective (RTO)
- Retention period and deletion rules
- Whether copies must be protected from account or Region failure
- Who can create, delete, and restore backups
- How restoration is tested

If an application writes to several disks at once, taking separate snapshots at unrelated times may not preserve a consistent application state. Use the application's supported backup procedure or coordinate writes and snapshots.

## Example: backup schedule

A learning database can use a scheduled snapshot before a major update and recurring backups for important data. Keep a recent recovery point and periodically test restoring it in an isolated environment. Remove test restores when finished, while preserving required backups.

The schedule depends on business needs. A weekly snapshot is insufficient if the business can tolerate losing only a few minutes of writes.

## Restore workflow

1. Choose the correct snapshot and confirm its age and encryption context.
2. Create a volume in the required AZ.
3. Attach it to a safe recovery instance.
4. Verify filesystem and application data.
5. Confirm application-level consistency and permissions.
6. Record the recovery time and any missing data.
7. Clean up temporary resources after the test.

Do not restore over the only production copy until the recovery plan is verified and approved.

## Exercises with answers

### 1. What does RPO describe?

**Answer:** The maximum amount of data loss, measured in time or an equivalent amount of work, that the organization can tolerate.

### 2. What does RTO describe?

**Answer:** How quickly the service must be restored after an incident.

### 3. Does a successful snapshot prove that an application can recover?

**Answer:** No. Restore the snapshot and test the filesystem, application data, and service behavior.

### 4. Why coordinate snapshots for an application writing to multiple disks?

**Answer:** Uncoordinated point-in-time copies may represent different moments and fail to preserve a consistent application state.

## Solved coding challenge: find overdue backups

Write a simple Python check that reports systems whose last backup is older than the allowed age. Dates are represented as whole days for the exercise.

~~~python
systems = [
    {"name": "web", "days_since_backup": 1},
    {"name": "database", "days_since_backup": 8},
]
max_age_days = 3

for system in systems:
    if system["days_since_backup"] > max_age_days:
        print(f"Backup review needed: {system['name']}")
~~~

**Expected output:**

~~~text
Backup review needed: database
~~~

The loop checks each age against the policy threshold. A real backup monitor should verify that the backup completed successfully, is retained, is protected, and has passed a restore test.

## Key takeaways

Snapshots create recovery points, but recovery requires a tested restore process. Set RPO, RTO, retention, access, and protection requirements, then test the full application recovery path.

## References

- [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [Amazon Data Lifecycle Manager](https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-lifecycle.html)
