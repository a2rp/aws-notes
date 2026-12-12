# Chapter 052 - Build a Serverless Application

## What serverless means

Serverless does not mean that no servers exist. It means the provider manages more of the infrastructure lifecycle, while the team focuses on application logic, events, permissions, and data.

A serverless application may use API Gateway for HTTP requests, Lambda for compute, DynamoDB for data, S3 for files, and queues or event buses for background tasks. These components still need secure configuration and operational ownership.

## Example architecture: book review API

~~~text
Browser or mobile app
        |
    API Gateway
        |
      Lambda ------> DynamoDB
        |
        +----------> EventBridge or SQS for background work

Uploaded images -> S3 -> event -> thumbnail function
~~~

The API function validates a request and writes a review. A background consumer can handle moderation or notifications. Object uploads can use a direct upload design so large files do not pass through the function unnecessarily.

## Design considerations

- Give each function a narrow execution role.
- Validate every request and authorize access to each record.
- Design for timeouts, retries, duplicate events, and partial failure.
- Use queues when work should be buffered or retried independently.
- Store durable state in an appropriate database or object store.
- Set concurrency and quotas to protect downstream dependencies.
- Monitor errors, latency, throttles, queue age, and cost.
- Define the architecture in code so deployments can be reviewed and repeated.

Serverless services can scale automatically, but excessive traffic can still create cost or overload a dependent database. Add limits and alarms.

## Example: separate synchronous and background work

The API should quickly validate and record a review, then return a response. A separate queue worker can perform image scanning or notification work. This keeps the user-facing request short and allows background processing to retry independently.

Do not return success until the action the user expects is durably accepted. If the queue send fails after the database write, define how the system reconciles that partial state.

## Exercises with answers

### 1. Does serverless mean the application has no servers?

**Answer:** No. The provider manages more of the infrastructure, but servers still run the workload.

### 2. Why split long background work from a synchronous API request?

**Answer:** It can reduce request latency and let background work retry or scale independently.

### 3. Why limit function concurrency?

**Answer:** To protect downstream services and control resource use during sudden traffic spikes.

### 4. What does each function's execution role control?

**Answer:** Which AWS actions and resources that function can access.

## Solved coding challenge: validate and enqueue a review

Write pseudocode in Python that validates a review and returns a background task description only for valid input.

~~~python
def submit_review(event):
    review = event.get("review", {})
    rating = review.get("rating")
    book_id = review.get("book_id")

    if not book_id or not isinstance(rating, int) or not 1 <= rating <= 5:
        return {"status": 400, "message": "invalid review"}

    task = {"type": "moderate_review", "book_id": book_id}
    return {"status": 202, "task": task}

print(submit_review({"review": {"book_id": "b-17", "rating": 4}}))
~~~

**Expected output:**

~~~text
{'status': 202, 'task': {'type': 'moderate_review', 'book_id': 'b-17'}}
~~~

The example returns a task description but does not actually send it to a queue. A production design should persist the review, enqueue work reliably, authorize the caller, and prevent duplicate submissions.

## Key takeaways

A serverless application combines managed APIs, functions, storage, databases, and event services. Design permissions, retries, idempotency, concurrency, monitoring, and cost controls across the entire request flow.

## References

- [AWS Serverless Developer Guide](https://docs.aws.amazon.com/serverless/latest/devguide/welcome.html)
- [Designing Lambda applications](https://docs.aws.amazon.com/lambda/latest/dg/concepts-application-design.html)
