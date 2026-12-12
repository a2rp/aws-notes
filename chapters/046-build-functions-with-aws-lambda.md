# Chapter 046 - Build Functions with AWS Lambda

## What a function is

AWS Lambda runs code in response to events without requiring you to manage a long-running server. An event may come from an API request, an object upload, a queue, a schedule, or another service. Lambda scales the number of function executions according to incoming work, within configured limits and service quotas.

You provide function code and configure a runtime, handler, permissions, memory, timeout, and event source. You still own application logic, input validation, error handling, security, and cost monitoring.

## Function execution basics

A typical invocation follows this flow:

1. An event source invokes the function.
2. Lambda supplies an event payload and execution context.
3. The handler validates input and performs work.
4. The function returns a result or reports an error.
5. The invoking service handles success, retries, or failures according to its integration.

Different event sources have different retry and delivery behavior. A function should be safe to run more than once when duplicates are possible.

## Example: process a review event

~~~python
def handler(event, context):
    review = event.get("review", {})
    rating = review.get("rating")

    if not isinstance(rating, int) or not 1 <= rating <= 5:
        return {"ok": False, "reason": "rating must be from 1 to 5"}

    return {"ok": True, "rating": rating}
~~~

The handler validates the input instead of assuming it is correct. It does not write to a database. A real function needs a role with narrow access to any service it uses.

## Configuration and secrets

Environment variables are useful for non-secret configuration such as a feature flag or resource name. Do not use plain environment variables as a careless place to store long-lived secrets. Use a managed secret service and restrict the function role's access.

The execution role determines the function's AWS permissions. Give each function only the actions and resources it needs. Separate roles can prevent one function from inheriting another function's access.

## Performance and cost controls

Function duration, memory configuration, invocations, data transfer, and related services can affect cost. Set a timeout appropriate to the task, monitor errors and duration, and control concurrency when downstream systems need protection.

A function may reuse an execution environment, but code must not assume that a new environment is created for every request or that in-memory state persists reliably. Initialize reusable clients outside the handler where appropriate, and avoid storing durable user state only in memory.

## Exercises with answers

### 1. What is an event source?

**Answer:** A service or mechanism that provides work and invokes a function, such as an API request, queue message, schedule, or object event.

### 2. Why should a function be safe to invoke more than once?

**Answer:** Some integrations may retry delivery or produce duplicate events. Idempotent processing helps prevent duplicate side effects.

### 3. Which identity controls what AWS resources the function can use?

**Answer:** The function's execution role.

### 4. Should durable application state be stored only in function memory?

**Answer:** No. Execution environments can be reused or replaced. Store durable state in an appropriate database or storage service.

## Solved coding challenge: make an event handler idempotent

Use an in-memory set to demonstrate ignoring a duplicate event ID. A real distributed function should use durable idempotency storage with atomic operations.

~~~python
processed = set()

def handle(event):
    event_id = event["id"]
    if event_id in processed:
        return "duplicate ignored"
    processed.add(event_id)
    return f"processed {event_id}"

print(handle({"id": "evt-17"}))
print(handle({"id": "evt-17"}))
~~~

**Expected output:**

~~~text
processed evt-17
duplicate ignored
~~~

The example demonstrates the idea but a process restart clears the set. Production idempotency needs durable storage and a design that handles concurrent duplicate requests.

## Key takeaways

Lambda runs event-driven functions while the provider manages servers. Configure a narrow execution role, safe event handling, timeouts, retries, concurrency, monitoring, and cost limits. Design for duplicate events and replaceable execution environments.

## References

- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Lambda programming model](https://docs.aws.amazon.com/lambda/latest/dg/concepts.html)
