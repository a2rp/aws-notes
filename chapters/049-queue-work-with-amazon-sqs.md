# Chapter 049 - Queue Work with Amazon SQS

## What a message queue does

Amazon Simple Queue Service (SQS) stores messages until a consumer processes them. A producer can send work and continue, while one or more consumers retrieve messages later. This decouples the timing of the two systems and helps absorb bursts.

A queue is not a database for permanent business records. It is a work buffer. The application still needs durable storage for the authoritative data and a plan for failed messages.

## Message lifecycle

1. A producer sends a message.
2. The message remains available in the queue.
3. A consumer receives it and the queue hides it for a visibility timeout.
4. The consumer processes the work.
5. On success, the consumer deletes the message.
6. If processing fails or times out, the message may become visible again.

Because a message can be delivered more than once, consumers should be idempotent. Set the visibility timeout long enough for normal processing, but monitor work that takes longer than expected.

## Standard and FIFO queues

Standard queues provide high-throughput delivery with at-least-once behavior and best-effort ordering. A message can appear more than once or arrive out of order.

FIFO queues preserve ordering within a message group and support deduplication features with different throughput behavior. Use them when ordering is a business requirement, not by default.

## Dead-letter queues

A dead-letter queue (DLQ) stores messages that failed processing repeatedly after a configured receive limit. It prevents a bad message from blocking normal work and gives operators a place to inspect and redrive failures. Set an appropriate retention period and alert on DLQ messages.

## Example: resize uploaded images

An upload event sends a message containing the object key. Image workers process messages from the queue, create thumbnails, and delete successfully processed messages. If a worker fails, the message becomes visible after the timeout and can be retried. A repeated failure moves it to a DLQ for inspection.

Do not put secret credentials or full sensitive objects in the message. Store data in an appropriate service and send a reference with limited exposure.

## Exercises with answers

### 1. Why does SQS hide a received message temporarily?

**Answer:** The visibility timeout gives the consumer time to process it without other consumers receiving it at the same time.

### 2. What happens if a consumer finishes successfully but does not delete the message?

**Answer:** The message can become visible again after the visibility timeout and be processed again.

### 3. What is a DLQ for?

**Answer:** It holds messages that repeatedly fail so operators can investigate and decide whether to fix, discard, or redrive them.

### 4. Should an application assume a standard queue delivers each message exactly once and in perfect order?

**Answer:** No. Design for at-least-once delivery and best-effort ordering.

## Solved coding challenge: make a worker idempotent

Demonstrate a worker that records processed message IDs and avoids repeating a side effect. In a real distributed system, use durable storage and atomic writes.

~~~python
processed_ids = set()

def process(message):
    message_id = message["id"]
    if message_id in processed_ids:
        return "already processed"
    processed_ids.add(message_id)
    return f"processed {message_id}"

print(process({"id": "job-8"}))
print(process({"id": "job-8"}))
~~~

**Expected output:**

~~~text
processed job-8
already processed
~~~

The in-memory set is only a teaching aid because it is lost when the worker restarts. A robust design stores an idempotency key durably and ensures concurrent consumers cannot apply the same side effect twice.

## Key takeaways

SQS buffers work between producers and consumers. Understand visibility timeouts, retries, deletion, ordering, deduplication, and DLQs. Design consumers for duplicate delivery and monitor queue age and failed work.

## References

- [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Amazon SQS standard queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
