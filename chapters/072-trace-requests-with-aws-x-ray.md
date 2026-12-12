# Chapter 072 - Trace Requests with AWS X-Ray

## What you will learn

This chapter introduces distributed tracing and AWS X-Ray. You will learn how a trace follows one request through multiple services, how segments and subsegments describe the work, and how traces help locate latency and failures.

## Why traces help

A web request may pass through a load balancer, an API, a function, and a database. Metrics can show that overall latency increased, and logs can show individual messages. A trace connects the steps for one request so you can see where time was spent or where an error occurred.

A trace is like a travel itinerary for a request. Each stop records work done by a component and how long it took.

## Trace vocabulary

- **Trace**: the full path of one request across components.
- **Segment**: work recorded by a service or component.
- **Subsegment**: a smaller operation inside a segment, such as a database call.
- **Trace ID**: an identifier used to connect pieces of one trace.
- **Sampling**: choosing which requests to record, often to control overhead and data volume.

A trace may include timing, service names, errors, and selected metadata. Avoid putting secrets or unnecessary personal data into trace annotations or metadata.

## How AWS X-Ray fits

AWS X-Ray helps collect and view traces from supported applications and integrations. Your application or instrumentation libraries record trace information, and the service presents traces and service maps to help you understand the request path.

Tracing must be configured. Merely creating a trace viewer does not automatically instrument every application. Check the supported SDK or automatic instrumentation approach for the runtime and service you use, and review permissions and sampling settings.

## Example: find a slow checkout

Suppose a checkout request takes 2.4 seconds. Its trace shows:

```text
API handler:       120 ms
Inventory service: 180 ms
Payment provider:  1,950 ms
Database write:    90 ms
Other work:        60 ms
```

The payment call accounts for most of the time. The team can investigate that dependency, add an appropriate timeout, or improve the integration. Without a trace, the team might spend time optimizing the database even though it is not the bottleneck.

## Errors and service maps

A service map visualizes services and their connections. It can help show where errors or delays cluster. Use the map as a starting point, then inspect representative traces and application logs. A map summarizes behavior and may not explain every individual request.

## Sampling and cost awareness

Recording every request can create unnecessary data volume, especially in a high-traffic system. Sampling helps choose a representative set of traces. Ensure important or unusual traffic is still observable through a suitable sampling strategy, and watch data retention and service charges.

## A troubleshooting workflow

1. Start with a metric or report that identifies a service and time window.
2. Select a representative trace for an affected request.
3. Follow the trace from the entry point to downstream dependencies.
4. Compare duration, error status, and retries for each segment.
5. Use logs with the same trace or request identifier for detail.
6. Fix the slow or failing component and verify with new traces and metrics.

## Exercises

### Exercise 1: pick the right tool

**Question:** A team knows requests are slow but does not know which downstream service adds the delay. What helps show the path of one request?

**Answer:** Distributed tracing, such as traces collected and viewed with AWS X-Ray.

### Exercise 2: interpret timing

**Question:** In the checkout example, which component takes the most time?

**Answer:** The payment provider call at 1,950 ms.

### Exercise 3: understand sampling

**Question:** Why might a high-traffic application sample requests instead of recording every request?

**Answer:** Sampling controls trace volume and overhead while still providing representative visibility. The strategy should preserve visibility into important traffic and failures.

### Exercise 4: protect trace data

**Question:** Should a trace annotation contain a user's password to help investigate login problems?

**Answer:** No. Traces should not contain passwords, tokens, or unnecessary sensitive personal data.

## Solved coding challenge: find the slowest service segment

The program finds the slowest component in a simplified trace.

```python
segments = {
    "api": 120,
    "inventory": 180,
    "payment": 1950,
    "database": 90,
}

slowest = max(segments, key=segments.get)
print(f"Slowest segment: {slowest} ({segments[slowest]} ms)")
```

**Output:**

```text
Slowest segment: payment (1950 ms)
```

The program compares durations and returns the key with the largest value. In a real trace, consider parallel work, retries, and parent-child relationships before assuming segment durations can simply be added together.

## Key takeaways

- A distributed trace follows one request across multiple components.
- Segments and subsegments show timing and outcomes at different steps.
- Traces complement metrics and logs by connecting a request path.
- Sampling helps manage trace volume, and sensitive data should stay out of traces.
- Use traces to locate a bottleneck, then confirm the fix with new telemetry.

## References

- [AWS X-Ray Developer Guide](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html)
- [X-Ray concepts](https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html)
