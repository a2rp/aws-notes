# Chapter 079 - Optimize AWS Resource Costs

## What you will learn

This chapter introduces practical cost optimization: matching resources to real demand, removing waste safely, and checking whether savings reduce reliability or security. You will learn a repeatable review process and solve a small utilization exercise.

## Cost optimization is a design habit

Cost optimization does not mean choosing the cheapest option in every case. A low-cost design that loses data or regularly fails may cost more overall. The goal is to meet business and technical needs without paying for unused capacity or unnecessary work.

Review costs throughout the workload lifecycle: design, launch, measure, adjust, and repeat.

## Common sources of waste

- Development resources left running when not needed.
- Oversized compute for a steady low workload.
- Unattached storage volumes or old snapshots with no owner.
- Objects stored in a high-cost storage class despite infrequent access.
- Unneeded data transfer across Regions or public networks.
- Duplicate logs or excessively long retention.
- Over-provisioned database capacity.
- Idle load balancers, public addresses, or test environments.

Do not delete a resource based only on its name or low utilization. Confirm its owner, dependencies, retention needs, and production role.

## A safe optimization loop

1. **Measure** actual usage and cost for a meaningful period.
2. **Understand** workload patterns, peak demand, and service requirements.
3. **Choose** one change with a clear expected benefit and risk.
4. **Estimate** savings and possible operational impact.
5. **Test** the change in a lower-risk environment.
6. **Apply** it with a rollback plan and owner.
7. **Verify** performance, availability, and actual cost afterward.

Use rightsizing recommendations as evidence to review, not as an unexamined instruction. A short observation window may miss seasonal or scheduled peaks.

## Useful optimization strategies

### Right-size compute

Choose instance or task capacity based on measured load, memory, CPU, and performance. If load varies, scaling may fit better than a single oversized instance.

### Schedule non-production systems

Development and test environments may be stopped outside working hours when the team can safely do so. Protect persistent data and confirm that shutdown does not interrupt shared services.

### Manage storage lifecycle

Set lifecycle policies for data with known access patterns. Retain required backups, expire disposable data, and check retrieval or transition costs before moving objects.

### Reduce data transfer

Place communicating components thoughtfully, use caching where suitable, and review cross-Region or internet egress. Do not trade away availability or security solely to reduce transfer charges.

### Scale to demand

Autoscaling can align capacity to load. Set realistic minimum and maximum capacity, health checks, and scaling signals. Scaling without limits can create unexpected cost during a traffic surge or attack.

## Example: idle test environment

A test server runs continuously but is used only eight hours per weekday. A schedule could stop it outside those hours if the application is stateless or its data is safely stored elsewhere. Before scheduling, verify owners, backups, startup behavior, and whether other teams depend on it.

## Exercises

### Exercise 1: identify likely waste

**Question:** A compute instance uses very little capacity for several weeks, but it serves production traffic. Should it be deleted immediately?

**Answer:** No. Review peak and seasonal patterns, service requirements, and owner information. Consider a tested rightsizing change rather than deleting a production component.

### Exercise 2: choose a storage action

**Question:** A bucket contains old reports that are rarely accessed but must be retained. What can a lifecycle plan help with?

**Answer:** It can transition eligible objects to a more suitable storage tier while respecting retention and retrieval needs. Check transition and retrieval costs first.

### Exercise 3: balance cost and reliability

**Question:** Why should a team avoid lowering a database's capacity below tested demand just to save money?

**Answer:** It may cause slow queries, errors, or outages. Cost changes must be evaluated against workload and reliability requirements.

### Exercise 4: identify a safe first step

**Question:** What information should be checked before stopping a development environment on a schedule?

**Answer:** Owner, dependencies, persistent data, backup and startup behavior, and whether another team uses it outside the planned hours.

## Solved coding challenge: find low-utilization candidates

This Python example flags resources with low average use for human review. It does not decide whether they are safe to change.

```python
resources = [
    {"name": "dev-api", "average_cpu": 8},
    {"name": "prod-api", "average_cpu": 9},
    {"name": "worker", "average_cpu": 62},
]
threshold = 15

for resource in resources:
    if resource["average_cpu"] < threshold:
        print(f"Review candidate: {resource['name']}")
```

**Output:**

```text
Review candidate: dev-api
Review candidate: prod-api
```

The output intentionally says "Review candidate." CPU alone does not show memory use, traffic peaks, availability role, or seasonality. A human must verify these before making a change.

## Key takeaways

- Optimize for workload needs, reliability, and security together.
- Measure long enough to include peaks and regular patterns.
- Check ownership and dependencies before removing resources.
- Storage, compute, schedules, scaling, and data transfer all affect cost.
- Verify actual savings and system health after every change.

## References

- [AWS Well-Architected Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- [AWS Cost Management User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html)
