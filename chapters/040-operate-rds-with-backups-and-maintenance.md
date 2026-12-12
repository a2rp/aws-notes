# Chapter 040 - Operate RDS with Backups and Maintenance

## Keep a database healthy over time

Operating a managed database still requires regular review. Monitor storage, CPU, memory, connections, query performance, errors, and backup status. Plan maintenance and engine upgrades instead of treating them as surprise events.

RDS provides automated backups and manual snapshots, depending on engine and configuration. Automated backups support point-in-time recovery within the configured retention period. Manual snapshots can be retained according to a separate plan. Both can incur storage charges.

## Backups and restore tests

A backup plan should define recovery point objective (RPO), recovery time objective (RTO), retention, account access, and restore testing. A backup status marked successful is not the same as a tested application restore.

Test restoration in an isolated environment. Verify that the restored database has expected data, users, network settings, and application compatibility. Delete temporary restored resources when testing is complete.

## Maintenance and upgrades

Database engines require patches and version upgrades. Review release compatibility, extension support, driver support, planned downtime, and rollback options. Use a non-production environment before upgrading a critical database.

Parameter groups and option groups can affect engine behavior. Change one setting at a time, document its purpose, and monitor the result. Some changes apply immediately; others require a reboot or maintenance window.

## Example: monthly operations review

A database owner checks:

- Recent backup success and restore test date
- Free storage and growth trend
- Connection count and slow query metrics
- Pending maintenance or engine support deadlines
- Security group and database user changes
- Current monthly cost and any unused snapshots

This makes operational drift visible before an incident.

## Exercises with answers

### 1. Why test a database restore?

**Answer:** To prove the backup can be restored and the application can use it, and to measure recovery time and data loss.

### 2. What do RPO and RTO measure?

**Answer:** RPO describes tolerable data loss. RTO describes the time allowed to restore service.

### 3. Why test an engine upgrade in a non-production environment?

**Answer:** It can reveal compatibility issues with queries, extensions, drivers, and application behavior before the production change.

### 4. Can unused manual snapshots continue to cost money?

**Answer:** Yes. Retained snapshots use storage and should be reviewed under the retention policy.

## Solved coding challenge: flag stale restore tests

Write a small program that reports database backups whose restore test is too old.

~~~python
backups = [
    {"database": "catalog", "days_since_restore_test": 20},
    {"database": "orders", "days_since_restore_test": 100},
]
max_days = 60

for backup in backups:
    if backup["days_since_restore_test"] > max_days:
        print(f"Schedule restore test: {backup['database']}")
~~~

**Expected output:**

~~~text
Schedule restore test: orders
~~~

The example applies an arbitrary 60-day policy threshold. Choose a real interval based on recovery requirements and validate the full restoration procedure.

## Key takeaways

Monitor database health, plan maintenance, control snapshots, and test restoration. Managed service operations reduce infrastructure work but do not remove the need for an accountable database owner.

## References

- [Backing up and restoring an Amazon RDS DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)
- [Maintaining a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.Maintenance.html)
