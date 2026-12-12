# Chapter 069 - Measure Systems with CloudWatch Metrics

## What you will learn

This chapter explains metrics: numeric measurements collected over time. You will learn how CloudWatch metrics help answer whether a service is healthy, how to choose useful measurements, and how to calculate a simple rate from sample values.

## What is a metric?

A metric is a named measurement with values recorded at times. Examples include request count, CPU usage, queue depth, and response time. A metric helps you see a trend instead of relying on a single observation.

For example, one slow request may be temporary. A rising average response time across many minutes may signal a capacity or dependency problem.

Amazon CloudWatch can collect metrics from AWS services and applications. Metrics can be grouped by dimensions such as resource name, instance identifier, service, or environment. Dimensions help you compare one part of a system with another.

### Metric vocabulary

- **Namespace**: a grouping for related metrics, such as an AWS service or application.
- **Metric name**: what is measured, such as `RequestCount`.
- **Dimension**: a label that identifies a resource or category.
- **Timestamp**: when a value was observed.
- **Statistic**: a calculation over a time period, such as Sum, Average, Minimum, or Maximum.
- **Period**: the time interval used to group data points.

A statistic is meaningful only when its unit and period make sense. Average CPU over five minutes answers a different question from maximum CPU during one hour.

## Select useful metrics

Start with the questions your team needs to answer:

- Is the service available?
- Are users receiving errors?
- Is the application responding quickly enough?
- Is a queue growing faster than workers can process it?
- Is resource usage approaching a limit?

For a web service, a helpful set might include request count, error count, latency, and a resource metric such as CPU or memory. For a queue worker, queue depth, oldest message age, and processing rate can be useful.

Avoid collecting numbers with no owner or action. A dashboard full of charts can still fail to explain whether customers are affected.

## Dimensions and high cardinality

A dimension adds context. A metric grouped by `Environment=production` can be compared with `Environment=development`. But adding a unique dimension value for every user or request can create a large number of unique time series, called high cardinality. This can make metrics harder to manage and may increase cost.

Use dimensions that help operate the system, such as service, environment, or resource. Put detailed per-request information in logs or traces where appropriate.

## Example: calculate an error rate

If an API receives 1,000 requests in a period and 25 return server errors, the error rate is:

```text
25 / 1,000 = 0.025 = 2.5%
```

A percentage is often more informative than the raw error count because traffic volume can change. Choose a time window that matches how quickly the team needs to react.

## Example: interpret a queue

A queue has 12 messages at 10:00, 20 at 10:05, and 45 at 10:10. If processing is otherwise steady, this rising depth suggests incoming work is exceeding processing capacity. Check worker health, message arrival rate, processing time, and dependency errors before increasing capacity blindly.

## Using metrics well

1. Name the service-level question first.
2. Select a metric that answers it.
3. Choose a period and statistic appropriate to the question.
4. Add dimensions that help isolate the affected environment or resource.
5. Compare with a known healthy baseline.
6. Decide what action an unusual value should trigger.

CloudWatch metric availability and resolution vary by service and configuration. Check the metric's unit and reporting behavior before using it for an operational decision.

## Exercises

### Exercise 1: choose a metric

**Question:** A team wants to know if users are receiving more server errors. Which metrics are useful?

**Answer:** Server error count and total request count, so the team can examine both the number and error rate.

### Exercise 2: understand a dimension

**Question:** What does a dimension such as `Environment=production` help you do?

**Answer:** It adds context to a metric so production can be distinguished from other environments.

### Exercise 3: calculate an error rate

**Question:** A service receives 800 requests and 16 return server errors. What is the error rate?

**Answer:** `16 / 800 = 0.02`, or 2%.

### Exercise 4: find an unhelpful chart

**Question:** A dashboard shows CPU but no request, error, or latency information. What user-facing information is missing?

**Answer:** Whether requests are succeeding and how quickly users receive responses. CPU alone cannot establish application health.

## Solved coding challenge: calculate request error rates

This small Python program calculates the error percentage for each service from local sample values.

```python
services = [
    {"name": "catalog", "requests": 800, "errors": 16},
    {"name": "checkout", "requests": 250, "errors": 5},
]

for service in services:
    if service["requests"] == 0:
        rate = 0
    else:
        rate = service["errors"] / service["requests"] * 100
    print(f"{service['name']}: {rate:.1f}% errors")
```

**Output:**

```text
catalog: 2.0% errors
checkout: 2.0% errors
```

The program handles a zero-request case to avoid division by zero. In a real dashboard, also show traffic volume and the observation period so a percentage based on very few requests is not misread.

## Key takeaways

- Metrics are numeric measurements recorded over time.
- Names, units, periods, statistics, and dimensions affect interpretation.
- Pair infrastructure measurements with user-facing service signals.
- Use metrics that lead to a clear operational question or action.
- Compare values with a baseline and avoid unnecessary high-cardinality dimensions.

## References

- [What is Amazon CloudWatch?](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [CloudWatch metrics concepts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)
