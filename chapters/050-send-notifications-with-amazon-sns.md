# Chapter 050 - Send Notifications with Amazon SNS

## Publish and subscribe

Amazon Simple Notification Service (SNS) is a managed publish-subscribe messaging service. A producer publishes a message to a topic. Subscribers such as queues, functions, or supported notification endpoints can receive the message.

SNS is useful when one event needs to notify multiple consumers. SQS is useful when work should wait in a queue for a worker to process. They can be combined: SNS fans out a message to multiple SQS queues, and each queue has its own consumers and retry behavior.

## Topic, subscription, and message

- A **topic** is a named communication channel.
- A **subscription** connects an endpoint to the topic.
- A **message** is the content published by a producer.

A topic policy and subscriber permissions control who can publish and receive. Confirm subscriptions when required and monitor delivery failures.

## Example: fan out a book review event

When a review is submitted, the application publishes one event. Separate subscribers can:

- Put a moderation task into a queue.
- Update a reporting system.
- Send a notification to a review team.

Each consumer can process independently. The producer should not assume every subscriber completed its task simply because the publish request succeeded.

## Filters and payloads

Subscription filter policies can deliver only messages that match a subscriber's interest. For example, a moderation queue can receive events where `rating` is below a review threshold. Filter policies reduce unnecessary work, but the receiving application should still validate its input.

Keep messages minimal. Avoid passwords, access keys, or unnecessary private information. Pass an identifier or reference when the subscriber can safely retrieve the needed data.

## Exercises with answers

### 1. What does SNS provide?

**Answer:** A publish-subscribe pattern for delivering messages from a topic to subscribed endpoints.

### 2. How can SNS and SQS work together?

**Answer:** SNS can fan out a published event to multiple SQS queues, and each queue can buffer work for its own consumers.

### 3. Does successful publishing prove every subscriber completed its processing?

**Answer:** No. Delivery and downstream processing are separate steps. Monitor delivery and consumer failures.

### 4. Why should a notification message avoid containing a password?

**Answer:** Messages can reach multiple subscribers and may be retained or logged. Secrets should be retrieved through a controlled secret mechanism.

## Solved coding challenge: filter subscribers by event type

Write a Python helper that routes a notification to interested subscribers.

~~~python
subscribers = {
    "moderation": {"ReviewSubmitted", "ReviewFlagged"},
    "analytics": {"ReviewSubmitted", "MeetingBooked"},
}

def recipients(event_type):
    return [name for name, interests in subscribers.items() if event_type in interests]

print(recipients("ReviewSubmitted"))
print(recipients("MeetingBooked"))
~~~

**Expected output:**

~~~text
['moderation', 'analytics']
['analytics']
~~~

The helper checks each subscriber's event-type set. Real SNS subscriptions can use filter policies, but still require secure topic and endpoint permissions and delivery monitoring.

## Key takeaways

SNS distributes published messages to subscribers. Use it for fan-out, combine it with SQS for independent buffering, keep payloads minimal, and monitor both delivery and downstream processing.

## References

- [Amazon SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [Amazon SNS message delivery](https://docs.aws.amazon.com/sns/latest/dg/sns-message-delivery.html)
