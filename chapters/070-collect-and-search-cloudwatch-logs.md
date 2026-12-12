# Chapter 070 - Collect and Search CloudWatch Logs

## What you will learn

In this chapter, you will learn what logs contain, how CloudWatch Logs organizes them, and how to search records for useful clues. You will practice writing structured log messages and answering simple troubleshooting questions.

## What is a log?

A log is a time-ordered record of events. An application might record that a request started, a payment was accepted, or a dependency call failed. Logs add details that a metric usually cannot provide.

A metric can tell you that errors increased. A log can help explain which operation failed, which request was involved, and what error was returned.

## CloudWatch Logs concepts

- **Log event**: an individual record with a timestamp and message.
- **Log stream**: a sequence of events from one source, such as a container or application process.
- **Log group**: a collection of streams that share retention, access, and monitoring settings.
- **Retention**: how long events remain available before expiration.
- **Metric filter**: a pattern that counts matching log events and can publish a metric.
- **Subscription**: a way to send matching log events to another supported destination for processing.

Choose log groups that make ownership and retention clear. For example, separate production application logs from development logs, and avoid giving unrelated teams broad access to sensitive records.

## Write useful application logs

A helpful log entry answers what happened and provides enough context to investigate. Prefer structured records with stable field names:

```json
{
  "time": "2026-12-09T10:14:22Z",
  "level": "ERROR",
  "service": "checkout",
  "requestId": "req-204",
  "operation": "reserveInventory",
  "message": "Inventory service timed out"
}
```

This example includes a request identifier so related events can be connected. Avoid recording passwords, access tokens, full payment card numbers, or other secrets. Protect personal information and follow the organization's retention rules.

## Search logs with a question

Before searching, state what you want to learn. Examples:

- Which errors occurred between 10:00 and 10:15?
- How many requests timed out in the last hour?
- Which request IDs appear around a failed checkout?
- Did an error begin after a deployment?

CloudWatch Logs Insights provides a query language for filtering and summarizing log events. A simple conceptual query might filter records by error level and display the time and message. Query syntax depends on the fields in your logs.

```text
fields @timestamp, level, service, message
| filter level = "ERROR"
| sort @timestamp desc
| limit 20
```

The query selects fields, keeps error events, sorts the newest first, and limits the result size. If the log message is plain text instead of structured data, searching may be less precise.

## Logs, metrics, and traces together

- Metrics show trends and counts.
- Logs show detailed event context.
- Traces show how one request moves across services.

A useful investigation connects them. Start with an error-rate spike, find a representative request in logs, and follow its trace across dependencies.

## Retention and access

Logs can contain sensitive operational details. Set retention to match your investigation and compliance needs. Restrict access to people who need it, encrypt where appropriate, and avoid storing secrets. Very long retention is not automatically better because it can add cost and expand data exposure.

## Exercises

### Exercise 1: choose the record type

**Question:** Which record is best for finding the exact error message from one failed request?

**Answer:** A log event, often searched by its request ID and timestamp.

### Exercise 2: identify unsafe logging

**Question:** An application writes a user's password into an error log to simplify debugging. Is that safe?

**Answer:** No. Passwords and secrets should not be logged. Remove the secret from the record and follow the team's process for handling any already exposed data.

### Exercise 3: choose a retention approach

**Question:** Should every log group keep all events forever?

**Answer:** No. Define retention based on operational, investigation, legal, and cost requirements. Limit access and expire records when they are no longer needed.

### Exercise 4: improve the search

**Question:** A team searches all logs for the word "failed" but gets unrelated results. What can improve the search?

**Answer:** Use structured fields such as `level`, `service`, `operation`, and `requestId`, then filter on the relevant fields and time range.

## Solved coding challenge: produce safe structured log records

The program below builds a JSON log record and intentionally omits a password field.

```python
import json

record = {
    "level": "ERROR",
    "service": "checkout",
    "request_id": "req-204",
    "operation": "reserveInventory",
    "message": "Inventory service timed out",
}

print(json.dumps(record, sort_keys=True))
```

**Output:**

```json
{"level": "ERROR", "message": "Inventory service timed out", "operation": "reserveInventory", "request_id": "req-204", "service": "checkout"}
```

Structured records are easier to filter than inconsistent text. Add only the context needed for troubleshooting and keep secrets and unnecessary personal information out of the log.

## Key takeaways

- Logs explain individual events and complement metrics and traces.
- CloudWatch Logs organizes events into streams and groups.
- Structured fields and request IDs make searches more useful.
- Protect log access, choose a retention period, and never log credentials.
- Start every search with a clear troubleshooting question.

## References

- [Working with CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [CloudWatch Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html)
