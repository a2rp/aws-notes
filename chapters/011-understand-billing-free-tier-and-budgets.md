# Chapter 011 - Understand Billing, Free Offers, and Budgets

## How cloud costs happen

Cloud services can charge for different units: compute time, storage amount, requests, data transfer, database capacity, logs, or features enabled. A resource that is no longer receiving traffic may still incur charges while it exists. Some charges are regional, while other features have broader scope.

Before creating a resource, identify:

- The service and Region
- The usage unit and expected amount
- Whether charges continue while idle
- Data-transfer, backup, or monitoring costs
- How to find and remove the resource

Pricing and free offers change. Check the current account plan and service pricing in your account before using a service. Credits and free allowances have eligibility rules and limits. Do not assume every service or every usage pattern is free.

## Budgets and alerts

A budget tracks cost or usage against a target and can send an alert when an actual or forecasted amount reaches a threshold. Budgets are useful for practice accounts, teams, and projects. Alerts are not always immediate because billing data can arrive with a delay. A budget alert is not necessarily a hard spending cap.

A simple alert plan might include:

- A monthly cost target
- An early warning threshold, such as 50 percent
- A second threshold, such as 80 percent
- A final review threshold at the full target
- A named person who receives and acts on alerts

Choose thresholds to fit your project. The example percentages are illustrative, not a universal recommendation. Forecast alerts may need sufficient usage history, and budget data may not update in real time.

## Tags support cost review

Tags such as `Project=BookClub`, `Owner=TeamA`, and `Environment=Training` help organize resources and may support cost allocation reporting when configured. Tags do not automatically stop a resource or guarantee that every cost can be attributed. Use consistent keys and values, and check that the relevant billing reports are set up.

## Example: estimate a practice deployment

A learner plans to run a VM, store images, and collect logs for a weekend. Before deploying, make a worksheet:

| Resource | Usage to estimate | Cleanup question |
| --- | --- | --- |
| VM | Running hours and instance size | Is it stopped or terminated afterward? |
| Disk | Allocated storage and snapshot copies | Are volumes and snapshots removed when no longer needed? |
| Object storage | Stored GB, requests, and transfer | Are test objects deleted or governed by lifecycle rules? |
| Logs | Ingested and retained volume | Is retention limited to the practice need? |

The table helps identify variables but does not calculate a real bill. Use current pricing information for the selected Region and workload.

## Example: alert response

A budget email reports that a project reached its warning threshold. The owner should review the cost details, identify the service and usage causing the increase, verify whether it is expected, and stop or resize resources if appropriate. Do not ignore a forecast alert simply because current charges are lower; the forecast is an early signal to investigate.

## Exercises with answers

### 1. Why can a stopped or unused service still create a charge?

**Answer:** Some attached resources, storage, reserved capacity, snapshots, or other components can continue to incur charges even when the main compute process is stopped. Check each resource type.

### 2. Does a budget alert guarantee that usage stops at the threshold?

**Answer:** No. A budget can notify or support configured actions, but it may not act as an immediate universal spending cap. Billing updates and alert delivery can also be delayed.

### 3. Name three cost dimensions to check before deployment.

**Answer:** Compute duration, stored data, and data transfer. Requests, backups, logging, and Region are also relevant.

### 4. What does a `Project` tag help with, and what does it not do by itself?

**Answer:** It can help organize and allocate resources and costs when reporting is configured. By itself it does not stop spending or guarantee complete cost attribution.

## Solved coding challenge: calculate a simple estimate

This exercise uses pretend rates only. It does not represent current AWS pricing. Calculate an estimate from hours, storage units, and user-supplied rates.

~~~python
def estimate(hours, storage_gb, compute_rate, storage_rate):
    if min(hours, storage_gb, compute_rate, storage_rate) < 0:
        raise ValueError("Inputs must not be negative")
    return hours * compute_rate + storage_gb * storage_rate

cost = estimate(
    hours=12,
    storage_gb=5,
    compute_rate=0.10,
    storage_rate=0.02,
)
print(f"Illustrative estimate: ${cost:.2f}")
~~~

**Expected output:**

~~~text
Illustrative estimate: $1.30
~~~

The formula multiplies each usage quantity by its pretend rate and adds the results. A real estimate must include all applicable service, Region, request, transfer, and tax details. Always compare estimates with actual billing data.

## Key takeaways

Identify cost dimensions before creating resources, use budgets and alerts as early warnings, and review charges regularly. Free offers and prices vary by account, service, Region, and time. A cleanup plan is part of cost control.

## Further reading

- [Official documentation](https://docs.aws.amazon.com/) - consult the primary documentation for this chapter topic and current details.
