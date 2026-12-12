# Chapter 081 - Plan Backups and Disaster Recovery

## What you will learn

This chapter explains backup planning, recovery objectives, and disaster recovery options. You will learn why a successful backup is not enough unless restoration has been tested.

## Backup and recovery basics

A backup is a recoverable copy of data or configuration. Disaster recovery is the broader plan for restoring applications and services after a serious outage, accidental deletion, corruption, or regional event.

A recovery plan should cover data, application code, infrastructure configuration, credentials, dependencies, people, and communication. Restoring one database is not useful if the application cannot be rebuilt or the team cannot access the recovery account.

## RPO and RTO

- **Recovery Point Objective (RPO)**: the maximum acceptable amount of data loss, measured in time. An RPO of one hour means the business can accept losing up to roughly one hour of updates.
- **Recovery Time Objective (RTO)**: the target time to restore service after disruption. An RTO of four hours means the plan aims to return service within four hours.

Lower RPO and RTO targets often require more frequent copies, replication, automation, and cost. Set objectives with business owners rather than selecting numbers only from technical preference.

## AWS backup building blocks

AWS provides services and features that can help protect different resources, such as snapshots, database backups, object versioning, replication, and AWS Backup policies. Each has distinct coverage and recovery behavior. Confirm that the specific resource type, Region, and configuration are supported by the chosen approach.

A backup should be protected from the same failure that could affect production. Consider separate accounts, restricted deletion permissions, encryption, retention locks where appropriate, and monitoring of backup jobs.

## Disaster recovery approaches

Common approaches range from lower standby cost to faster recovery:

- **Backup and restore**: restore data and rebuild systems after the event.
- **Pilot light**: keep a small core of critical components ready and scale it during recovery.
- **Warm standby**: run a reduced but functional copy that can scale up.
- **Multi-site active/active**: run workloads in multiple locations and direct traffic to healthy capacity.

These are patterns, not guarantees. Actual recovery time depends on data volume, automation, capacity, DNS or routing changes, and team readiness.

## Test restoration

A backup job showing success does not prove the data can be restored. Practice restores in an isolated environment and verify:

- The expected data is present and consistent.
- Applications can connect to the restored resources.
- Permissions and encryption keys are available.
- Recovery meets the target time.
- The restored system can serve a test request.
- The team can follow the documented steps.

Record test results and fix gaps. Do not wait for a disaster to discover that a key, permission, or dependency is missing.

## Example recovery plan

A small service has a four-hour RTO and one-hour RPO. The team takes protected backups regularly, stores infrastructure configuration in version control, keeps a recovery procedure, and tests a restore quarterly. During a regional outage, it restores data to a recovery environment, deploys the application, verifies health, and directs traffic after approval.

This example describes a goal, not a guaranteed recovery time. The team must measure its actual restore process and adjust the plan.

## Exercises

### Exercise 1: identify RPO

**Question:** A business can accept losing at most 30 minutes of updates. What objective describes this limit?

**Answer:** RPO, with a target of 30 minutes.

### Exercise 2: identify RTO

**Question:** A service must be restored within two hours. Which objective expresses this target?

**Answer:** RTO, with a target of two hours.

### Exercise 3: validate a backup

**Question:** A backup job succeeded. Is that enough to know recovery will work?

**Answer:** No. Perform a restore test and verify data consistency, access, dependencies, application behavior, and recovery time.

### Exercise 4: choose a recovery approach

**Question:** A small non-critical development service has a large RTO and limited recovery budget. Which pattern may fit better than active/active?

**Answer:** Backup and restore may fit, provided the business accepts its recovery time and the restore process is tested.

## Solved coding challenge: check backup freshness

This Python example flags resources whose most recent backup is older than the chosen RPO window. The times are simplified hours.

```python
backups = {
    "catalog-db": 0.5,
    "orders-db": 1.4,
    "reports": 3.0,
}
maximum_age_hours = 1.0

for name, age in backups.items():
    state = "OK" if age <= maximum_age_hours else "STALE"
    print(f"{name}: {age}h - {state}")
```

**Output:**

```text
catalog-db: 0.5h - OK
orders-db: 1.4h - STALE
reports: 3.0h - STALE
```

A real backup monitor should use actual timestamps, account for backup completion and retention, and alert an owner. Freshness alone does not prove that a restore is valid.

## Key takeaways

- RPO measures acceptable data loss; RTO measures restoration time.
- Backups should be protected from production failures and unauthorized deletion.
- Backup and restore, pilot light, warm standby, and active/active have different cost and recovery tradeoffs.
- Test restores regularly and measure actual recovery time.
- A complete plan includes data, infrastructure, access, dependencies, people, and communication.

## References

- [AWS Backup Developer Guide](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
