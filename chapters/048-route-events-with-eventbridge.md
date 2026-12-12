# Chapter 048 - Route Events with EventBridge

## What an event is

An event is a record that something happened, such as `ReviewSubmitted`, `OrderPlaced`, or `ImageUploaded`. Event-driven systems let the producing component publish an event without directly calling every interested component.

Amazon EventBridge receives events on event buses, matches them against rules, and sends matching events to configured targets. This helps connect services while reducing direct dependencies between producers and consumers.

## Event anatomy

An event commonly contains:

- Source: which application or service produced it
- Detail type: the kind of event
- Time and region metadata
- Detail: the application-specific data

Example:

~~~json
{
  "source": "bookclub.reviews",
  "detail-type": "ReviewSubmitted",
  "detail": {
    "reviewId": "rev-17",
    "bookId": "book-42",
    "rating": 5
  }
}
~~~

Do not include credentials or unnecessary sensitive personal data in event payloads. Events can be delivered to multiple systems and stored for replay or troubleshooting depending on configuration.

## Rules and targets

A rule matches event fields and sends matching events to one or more targets, such as a function, queue, or workflow. Keep patterns specific. A rule that matches too broadly can trigger unexpected work or cost.

Example logic:

~~~text
When source is bookclub.reviews
and detail-type is ReviewSubmitted
send the event to the moderation workflow
~~~

Each target needs an appropriate resource policy or role permissions. The publisher's permission to put an event and the target's permission to receive it are different controls.

## Reliability and failure handling

Design consumers to handle duplicate delivery safely. Configure retries, dead-letter handling, monitoring, and replay behavior according to the event source and target. An event being accepted by the bus does not guarantee that every downstream business operation completed successfully.

## Exercises with answers

### 1. What is the benefit of publishing an event instead of calling every consumer directly?

**Answer:** The producer can be less coupled to individual consumers. New consumers can be added with rules without rewriting the producer's core workflow.

### 2. What does an EventBridge rule do?

**Answer:** It matches events using a pattern and routes matching events to configured targets.

### 3. Should event payloads contain access keys?

**Answer:** No. Do not put credentials in events. Use identity roles and approved secret storage.

### 4. Why should consumers be able to handle duplicate events?

**Answer:** Delivery and retry behavior can result in repeated processing. Idempotent consumers help prevent duplicate side effects.

## Solved coding challenge: match a simple event pattern

Write a Python predicate that accepts review-submitted events from one source.

~~~python
def is_review_event(event):
    return (
        event.get("source") == "bookclub.reviews"
        and event.get("detail-type") == "ReviewSubmitted"
    )

event = {"source": "bookclub.reviews", "detail-type": "ReviewSubmitted"}
print(is_review_event(event))
~~~

**Expected output:**

~~~text
True
~~~

This checks two fields only. Real event patterns can match nested values, arrays, and other details. Validate the payload before processing it.

## Key takeaways

EventBridge routes events using rules and targets, helping components communicate through events. Use precise patterns, least-privilege permissions, minimal payloads, idempotent consumers, and clear failure handling.

## References

- [What is Amazon EventBridge?](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [Event buses in Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-bus.html)
