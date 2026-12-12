# Chapter 078 - Track AWS Costs and Set Budgets

## What you will learn

This chapter explains how to make cloud spending visible, organize cost ownership, and use budgets to detect unexpected changes. You will learn why a budget is an alerting aid rather than a hard spending cap.

## How cloud costs add up

AWS services may charge based on different measures, such as time used, requests, stored data, data transferred, or provisioned capacity. A small resource running continuously can cost more than expected, and a development environment left on overnight can keep accumulating charges.

The exact rates depend on the service, Region, configuration, and current pricing. Estimate costs before launching resources and review actual usage afterward.

## Make costs understandable

A useful cost process starts with clear ownership:

- Add consistent tags such as application, owner, environment, and cost center where supported.
- Separate environments or workloads when it helps analysis.
- Review costs by service, account, Region, and tag.
- Compare actual usage with expected demand.
- Investigate sudden increases rather than assuming they are normal.

Tags help organize cost reports, but they do not change the price of a resource and may not be applied retroactively to all billing data. Keep tag names and values consistent.

## Budgets and alerts

AWS Budgets lets you define a cost, usage, or reservation-related budget and receive notifications when actual or forecasted usage reaches configured thresholds. A budget alert helps a team notice a trend. It does not automatically stop all resources or guarantee that charges cannot exceed the amount.

For example, a learning account might set notifications at 50%, 80%, and 100% of a monthly estimate. The owner should investigate at the early thresholds, not wait until the final alert.

### Alert ownership

An alert is useful only if someone receives it and knows what to do. Assign an owner, document the expected response, and test delivery. Use a separate notification path for urgent production spending than for routine development estimates if the organization needs that distinction.

## Cost anomaly investigation

When a bill or forecast rises unexpectedly:

1. Identify the affected time period, account, Region, and service.
2. Compare with recent usage and planned changes.
3. Check for new resources, increased traffic, data transfer, or forgotten test environments.
4. Confirm whether the change is expected before deleting anything.
5. Reduce or stop unnecessary usage safely.
6. Record the cause and add a prevention step, such as a budget alert or resource expiration process.

Do not remove production resources just because a report looks unfamiliar. Confirm ownership and customer impact first.

## Example monthly estimate

A sample project expects these monthly amounts:

```text
Compute:       $40
Storage:       $12
Database:      $28
Data transfer: $10
Estimated total: $90
```

If the 80% threshold is reached at $72, the owner can inspect usage before reaching the expected limit. This estimate is illustrative and does not represent current AWS prices.

## Exercises

### Exercise 1: budget or spending cap

**Question:** Does a cost budget guarantee that AWS stops every resource when the budget amount is reached?

**Answer:** No. A budget can notify when thresholds are reached. It is not automatically a universal spending cap.

### Exercise 2: add cost ownership

**Question:** Which tags could help identify who owns a development resource?

**Answer:** Tags such as `owner`, `application`, and `environment` can help, if the organization applies them consistently.

### Exercise 3: respond to a spike

**Question:** A cost alert shows a sudden increase in compute. What should you check first?

**Answer:** Identify the account, Region, service, and time range, then inspect new or changed resources and compare them with deployments or traffic changes.

### Exercise 4: assign an alert

**Question:** Why is an unowned budget alert ineffective?

**Answer:** Nobody is responsible for investigating it or taking action. Assign an owner and define what to check when the alert arrives.

## Solved coding challenge: compare estimated cost to a budget

This Python program adds sample category estimates and reports whether the total crossed a threshold.

```python
costs = {
    "compute": 40,
    "storage": 12,
    "database": 28,
    "transfer": 10,
}
budget = 100
threshold = budget * 0.8

total = sum(costs.values())
print(f"Estimated total: ${total}")
if total >= threshold:
    print("Review usage: threshold reached")
else:
    print("Within review threshold")
```

**Output:**

```text
Estimated total: $90
Review usage: threshold reached
```

The values are fictional. The program demonstrates threshold logic only. Real cost analysis should use current billing data, account for timing, and distinguish actual charges from estimates.

## Key takeaways

- Cloud charges depend on service usage and configuration.
- Tags and account structure help assign cost ownership.
- Budgets alert on thresholds but do not guarantee a universal spending stop.
- Investigate unusual cost changes by time, service, account, Region, and resource.
- Give each alert an owner and a documented response.

## References

- [Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [AWS Budgets User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
