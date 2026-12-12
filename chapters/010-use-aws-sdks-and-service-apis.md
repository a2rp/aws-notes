# Chapter 010 - Use AWS SDKs and Service APIs

## CLI, SDK, and API

An AWS service API is an interface that accepts requests and returns responses. The AWS CLI is a terminal tool for making many of those requests. An AWS SDK is a library for a programming language that helps an application call service APIs without manually building every request.

The SDK can help with request signing, retries, serialization, credential discovery, and service-specific data types. You still need to handle permissions, errors, timeouts, data validation, and safe retries correctly.

## A typical SDK request

A program usually follows this pattern:

1. Load credentials from an approved source such as a role or sign-in profile.
2. Create a client for a service and Region.
3. Call an operation with the required input.
4. Handle a successful response or a meaningful error.
5. Avoid printing secret values or sensitive response data.

The SDK should not contain hard-coded access keys. In a cloud runtime, use an assigned role. In local development, use an approved temporary sign-in or profile.

## Example: list objects with Python

This illustrative example uses the AWS SDK for Python. The bucket name and Region are placeholders. The identity running the code needs permission to list the bucket.

~~~python
import boto3

session = boto3.Session(profile_name="study", region_name="ap-south-1")
s3 = session.client("s3")

try:
    result = s3.list_objects_v2(Bucket="example-learning-bucket")
    for item in result.get("Contents", []):
        print(item["Key"])
except Exception as error:
    print(f"Request failed: {type(error).__name__}")
~~~

This prints object keys only. The broad exception is included to keep the example short; production code should handle expected service and network exceptions separately, log a request identifier where available, and avoid exposing sensitive details.

## Example: use a role in a workload

When an application runs in an AWS environment with an assigned role, the SDK's default credential provider can retrieve temporary credentials. The application code can create a service client without storing keys:

~~~python
import boto3

s3 = boto3.client("s3", region_name="ap-south-1")
~~~

This works only if the environment has a valid credential source and the role permits the intended action. A client constructor does not grant permissions.

## Errors and retries

An API call may fail because of invalid input, missing permissions, a network timeout, a service limit, or a temporary service issue. Do not retry every failure in a tight loop. Use the SDK's retry behavior and add application-level retries only when appropriate.

For operations that create or charge for resources, a timeout does not always mean the service did nothing. Before repeating a request, check whether the resource was created. For safe retry design, understand whether an operation is idempotent or supports an idempotency token.

## Exercises with answers

### 1. What does an SDK do for an application?

**Answer:** It provides language-level clients and helpers for calling service APIs, including request formatting and credential integration.

### 2. Does creating a service client give the code permission to access the service?

**Answer:** No. The active identity must already have the required permissions, and resource policies or other controls may also apply.

### 3. Why should credentials not be embedded in SDK source code?

**Answer:** Source can be copied, committed, logged, or exposed. Use temporary credentials from a supported identity source instead.

### 4. Why should an application check for a resource after a timed-out create request?

**Answer:** The service might have completed the request even though the client did not receive the response. Repeating blindly could create duplicates or extra cost.

## Solved coding challenge: handle an empty response safely

Write a small Python function that extracts keys from an object-list response and returns an empty list when no `Contents` field is present.

~~~python
def object_keys(response):
    items = response.get("Contents", [])
    return [item["Key"] for item in items if "Key" in item]

example = {"Contents": [{"Key": "books/a.txt"}, {"Key": "books/b.txt"}]}
print(object_keys(example))
print(object_keys({}))
~~~

**Expected output:**

~~~text
['books/a.txt', 'books/b.txt']
[]
~~~

The function safely defaults to an empty list and ignores malformed entries without a key. Production code should also validate the response shape, handle pagination, and avoid assuming that one response contains every matching object.

## Key takeaways

SDKs help programs call AWS APIs using familiar language constructs. Credentials come from an external identity source, permissions are still required, and applications must handle errors, pagination, timeouts, and safe retries.

## Further reading

- [Official documentation](https://docs.aws.amazon.com/) - consult the primary documentation for this chapter topic and current details.
