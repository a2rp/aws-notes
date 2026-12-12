# Chapter 071 - Create CloudWatch Alarms and Dashboards

## What you will learn

This chapter shows how alarms turn metrics into notifications or automated actions, and how dashboards bring important signals together. You will learn how to choose thresholds, avoid noisy alerts, and practice a small alarm decision in code.

## What is an alarm?

An alarm watches a metric over time and changes state when a configured condition is met. A CloudWatch alarm can be in states such as OK, ALARM, or INSUFFICIENT_DATA. The last state means there is not enough recent data to evaluate the condition, not necessarily that the resource is healthy or broken.

An alarm can notify people or connect to an action such as an Auto Scaling policy, depending on configuration. Notifications are commonly sent through Amazon SNS.

## Define an actionable alarm

Before setting a threshold, answer:

1. Which customer or operational problem does this signal represent?
2. Which metric and statistic reveal the problem?
3. How long must the condition persist before action is needed?
4. Who receives the alert and what should they do?
5. What should happen if data is missing?

A CPU alarm may be useful for diagnosing capacity, but users care about availability, errors, and latency. Pair resource indicators with service-level signals.

### Example: sustained error rate

Suppose an API usually has an error rate below 1%. A brief spike during low traffic may not need an overnight page, while an elevated rate sustained for several periods may. The threshold and evaluation window should reflect the service's normal behavior and response goal.

### Example: queue age

For a background queue, message count can be misleading if messages are processed quickly. The age of the oldest message may better signal that work is delayed. The metric should match the impact customers actually experience.

## Avoid alert fatigue

Too many low-value alerts train people to ignore them. Improve alert quality by:

- Using thresholds based on observed normal behavior.
- Requiring a sustained condition when a brief spike is harmless.
- Routing urgent alerts to an on-call owner and lower-priority issues to a queue.
- Including the resource name, dashboard, and first response step.
- Reviewing false alarms and missed incidents after the event.
- Testing notification delivery and escalation paths.

Do not silence an alert permanently just because it is noisy. Find the reason and adjust the signal or threshold.

## CloudWatch dashboards

A dashboard is a collection of visualizations for important metrics and logs. A useful dashboard answers an operational question at a glance. For an API, start with request volume, error rate, latency, and relevant capacity metrics. For a queue, show incoming and completed work, queue depth, and oldest-message age.

Organize dashboards by service or operational role. Give each graph a clear title, unit, and time range. A dashboard is for understanding; alarms are for notifying when action is needed.

## Example alarm logic

A simple conceptual rule might be:

```text
Metric: checkout server error percentage
Condition: greater than 5 percent
Evaluation: sustained across 3 consecutive periods
Action: notify checkout on-call channel
```

This is only an example. A production threshold must be selected from service behavior and customer impact, and the monitoring configuration must match the metric's actual units and reporting frequency.

## Exercises

### Exercise 1: interpret state

**Question:** An alarm is in INSUFFICIENT_DATA. Does this prove the service is healthy?

**Answer:** No. It means there is not enough metric data to evaluate the configured condition. Check metric reporting and the resource separately.

### Exercise 2: improve an alert

**Question:** A team pages someone every time CPU briefly rises for one minute, even when users see no issue. What can reduce noise?

**Answer:** Review the metric's relationship to customer impact, use a sustained evaluation window, and pair CPU with error or latency signals.

### Exercise 3: select a queue signal

**Question:** Which may better reveal delayed work: current message count or age of the oldest message?

**Answer:** The oldest-message age can be more directly related to how long work is waiting. Both may be useful together.

### Exercise 4: dashboard versus alarm

**Question:** What is the difference between a dashboard and an alarm?

**Answer:** A dashboard displays signals for people to inspect. An alarm evaluates a condition and can notify or trigger a configured action.

## Solved coding challenge: evaluate a simple threshold

This local Python example marks an error rate as needing attention when it exceeds 5 percent.

```python
samples = [1.2, 3.8, 6.1, 5.4]
threshold = 5.0

for period, rate in enumerate(samples, start=1):
    state = "ALARM" if rate > threshold else "OK"
    print(f"period {period}: {rate:.1f}% - {state}")
```

**Output:**

```text
period 1: 1.2% - OK
period 2: 3.8% - OK
period 3: 6.1% - ALARM
period 4: 5.4% - ALARM
```

The sample evaluates each period independently. Real alarms may require multiple evaluation periods, handle missing data, and use actual CloudWatch metrics. A threshold should be based on service needs rather than copied blindly.

## Key takeaways

- Alarms evaluate metric conditions and can notify or trigger configured actions.
- INSUFFICIENT_DATA means the alarm cannot evaluate the condition from available data.
- Good alerts represent meaningful customer or operational impact.
- Dashboards display signals; alarms call for attention.
- Test delivery, ownership, and response instructions to prevent alert fatigue.

## References

- [Using CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [CloudWatch dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html)
