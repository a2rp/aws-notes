# Chapter 082 - Migrate Workloads to AWS

## What you will learn

This chapter introduces a structured way to move applications and data into AWS. You will learn how to assess a workload, choose a migration strategy, prepare a landing environment, move in manageable waves, and verify the result.

## Migration is more than copying servers

A migration changes where a system runs and how it is operated. The work can involve people, processes, applications, data, identity, networks, security, monitoring, support, and cost. Moving a server without understanding its dependencies can cause a service outage or unexpected expense.

Start by asking why the workload is moving. Common goals include leaving a data center, improving resilience, reducing maintenance, changing a database platform, or enabling faster delivery. The goal influences the best migration approach.

## Assess the workload

For each application, collect:

- Business owner and users.
- Application purpose and criticality.
- Servers, databases, storage, and network dependencies.
- Current performance and capacity patterns.
- Security, privacy, and compliance requirements.
- Backup, recovery, and availability objectives.
- Licensing and support constraints.
- Planned end-of-life dates and acceptable downtime.

Map dependencies before choosing a move order. If an application depends on a database or identity service, include them in the migration plan.

## The 7 migration strategies

The 7 Rs are options for deciding what to do with a workload:

- **Retire**: decommission an application that is no longer needed.
- **Retain**: keep it where it is for now, often because of constraints or timing.
- **Rehost**: move it with minimal changes, sometimes called lift and shift.
- **Relocate**: move a group of infrastructure to another compatible environment with limited redesign.
- **Repurchase**: replace the application with a different product, often a software service.
- **Replatform**: make limited changes while moving, such as using a managed database.
- **Refactor or re-architect**: redesign parts of the application to use cloud-native capabilities.

These strategies have different effort, risk, and business outcomes. Refactoring may provide more long-term benefit but requires more planning and testing. Rehosting may be faster, but it does not automatically improve the application's design or cost.

## Prepare a landing environment

Before production workloads arrive, establish a secure, repeatable environment. Plan account structure, network connectivity, identity, logging, security monitoring, backup, tagging, cost visibility, and operational ownership. Test access and recovery procedures before relying on them.

## Move in waves

Group workloads into migration waves based on dependencies, risk, business priority, and team capacity. A small pilot helps validate the process before moving critical systems.

A typical workload sequence is:

1. Discover and document the application.
2. Select the migration strategy and target design.
3. Prepare accounts, networks, roles, monitoring, and backup.
4. Test the migration with representative data and traffic.
5. Schedule a move and define go or no-go criteria.
6. Transfer the workload and verify functionality, security, and performance.
7. Monitor closely, optimize, and close or update the old environment only after approval.

Do not decommission the source until data, dependencies, users, and rollback decisions are confirmed.

## Data migration and cutover

Large datasets can take time to copy. Plan how to keep data consistent between the source and target during the transition. A cutover may require a brief write pause, replication, validation, or a staged switch. Test the sequence and rollback before the production event.

## Exercises

### Exercise 1: choose a strategy

**Question:** A team moves a server to EC2 with no application redesign. Which strategy is this?

**Answer:** Rehost.

### Exercise 2: retire or retain

**Question:** An application has no users and the owner confirms it is no longer needed. Which strategy should be considered?

**Answer:** Retire, after confirming dependencies, records, and required approvals.

### Exercise 3: use a managed database

**Question:** A team moves an application and makes limited changes to use a managed database service. Which strategy is this?

**Answer:** Replatform.

### Exercise 4: plan before cutover

**Question:** Why should the team test rollback before moving production data?

**Answer:** If the new environment fails validation, a rehearsed rollback helps restore service and limit data inconsistency or downtime.

## Solved coding challenge: group workloads into migration waves

This Python example places applications into waves based on a simple criticality label. A real plan must also include dependencies, owners, readiness, and timing.

```python
workloads = [
    {"name": "internal-reports", "criticality": "low"},
    {"name": "checkout", "criticality": "high"},
    {"name": "test-catalog", "criticality": "low"},
]

waves = {"pilot": [], "later": []}
for workload in workloads:
    if workload["criticality"] == "low":
        waves["pilot"].append(workload["name"])
    else:
        waves["later"].append(workload["name"])

print("Pilot:", ", ".join(waves["pilot"]))
print("Later:", ", ".join(waves["later"]))
```

**Output:**

```text
Pilot: internal-reports, test-catalog
Later: checkout
```

The example is intentionally simple. A real migration wave should not be chosen by criticality alone. Verify application dependencies and avoid placing coupled systems into incompatible move windows.

## Key takeaways

- Understand business goals and workload dependencies before selecting a migration strategy.
- The 7 Rs include retire, retain, rehost, relocate, repurchase, replatform, and refactor.
- Prepare security, network, logging, backup, and operations before production migration.
- Move workloads in tested waves with clear cutover and rollback criteria.
- Validate data, user experience, security, performance, and cost after each move.

## References

- [AWS Migration Hub User Guide](https://docs.aws.amazon.com/migrationhub/latest/ug/what-is-migrationhub.html)
- [AWS migration services](https://aws.amazon.com/cloud-migration/)
