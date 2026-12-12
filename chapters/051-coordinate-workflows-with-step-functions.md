# Chapter 051 - Coordinate Workflows with Step Functions

## What a workflow does

AWS Step Functions coordinates a sequence of tasks using a state machine. A workflow can call functions and other services, branch based on data, wait, retry a temporary failure, or handle an error path.

Instead of putting every step into one large function, a workflow makes progress and transitions visible. You still need to design timeouts, permissions, error handling, and state data carefully.

## Common state types

- **Task:** performs work, often by invoking a function or service integration.
- **Choice:** selects a path based on input.
- **Wait:** pauses for a time or until a defined point.
- **Parallel:** runs branches concurrently.
- **Map:** processes a collection of items.
- **Succeed or Fail:** ends an execution with a result.

A state machine definition describes states and transitions. Keep state data small and avoid placing secrets or large data blobs in workflow input when a reference to durable storage is safer.

## Example: approve a book event

~~~text
Start
  -> Validate request
  -> Choice: capacity available?
       yes -> Reserve seats -> Send confirmation -> Succeed
       no  -> Send waitlist notice -> Succeed
~~~

If seat reservation temporarily fails, the task can retry with a backoff policy. If it fails permanently, a catch path can notify an operator or release any partial reservation.

## Retries and idempotency

Retries can help with transient errors, but retrying a task may repeat a side effect. Use idempotency keys or a check-before-create pattern for operations such as payments, reservations, and resource provisioning. Set a maximum retry count and design a clear failure route.

## Exercises with answers

### 1. What does a Choice state do?

**Answer:** It selects a transition based on conditions in the workflow data.

### 2. Why set retry limits?

**Answer:** To avoid infinite retries, unbounded cost, and excessive load on a failing dependency.

### 3. Why must a task that creates a reservation be idempotent?

**Answer:** A retry could create the same reservation twice unless the operation detects and safely handles duplicate requests.

### 4. When is a Map state useful?

**Answer:** When the workflow needs to process items from a collection, subject to the workflow's supported concurrency and service limits.

## Solved coding challenge: model an approval flow

Write a tiny Python decision function that maps a request to the next workflow state.

~~~python
def next_state(request):
    if not request.get("valid"):
        return "RejectInvalidRequest"
    if request.get("seats_available", 0) > 0:
        return "ReserveSeat"
    return "AddToWaitlist"

print(next_state({"valid": True, "seats_available": 3}))
print(next_state({"valid": True, "seats_available": 0}))
~~~

**Expected output:**

~~~text
ReserveSeat
AddToWaitlist
~~~

The function represents one Choice step. A complete workflow would include retries, error handling, notifications, permissions, and checks to prevent duplicate reservations.

## Key takeaways

Step Functions coordinates tasks and branches as a visible state machine. Use explicit retries and failure paths, keep state data appropriate, and make side-effecting tasks safe to repeat.

## References

- [AWS Step Functions Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)
- [Step Functions state machine concepts](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-statemachines.html)
