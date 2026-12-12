# Chapter 064 - Track Account Activity with CloudTrail

## What CloudTrail records

AWS CloudTrail records activity in an AWS account, including actions made through the console, CLI, SDKs, and service integrations. A record can help answer who performed an action, what operation occurred, when it happened, and which resources were involved.

CloudTrail events are important for investigation and audit. They are not a complete application log and do not capture every detail of what your application did internally.

## Management and data events

- **Management events** describe control-plane operations such as creating a network or changing an IAM policy.
- **Data events** describe activity on supported resources such as reading or writing an object or invoking a function. Data events can have separate selection and cost considerations.

Some services also emit other event categories. Select the events that meet the investigation and compliance needs without assuming every event type is enabled by default.

## Event history and trails

Event history provides recent management event visibility for an account and Region. A trail can deliver selected events to durable storage and other destinations for longer retention, analysis, or organization-wide collection. Configure appropriate encryption, access restrictions, retention, and monitoring for the trail destination.

Avoid storing audit logs in a bucket that ordinary application roles can modify. Protect logs from unauthorized deletion and limit access to people who need them.

## Example investigation

An unexpected security group rule appears. Investigators can search for the API event that changed the rule, identify the principal and source context, compare the resource state before and after, and review whether the activity was expected. Logs support investigation, but other evidence may be needed to determine intent and impact.

## Exercises with answers

### 1. What does CloudTrail primarily help record?

**Answer:** AWS account activity and API events from consoles, SDKs, CLI tools, and service activity.

### 2. Is reading an S3 object typically a management event or a data event?

**Answer:** It is a data event for a supported resource and must be selected in the trail configuration if it is needed.

### 3. Why restrict access to the bucket that stores audit logs?

**Answer:** To reduce the chance that an application or unauthorized user can alter or delete evidence.

### 4. Does CloudTrail explain every internal decision made by application code?

**Answer:** No. It records AWS account activity, not every application-level event or decision.

## Solved coding challenge: classify audit events

Use a simple Python mapping to classify sample operations.

~~~python
operations = {
    "CreateSecurityGroup": "management",
    "PutObject": "data",
    "InvokeFunction": "data",
}

for operation, category in operations.items():
    print(f"{operation}: {category} event")
~~~

**Expected output:**

~~~text
CreateSecurityGroup: management event
PutObject: data event
InvokeFunction: data event
~~~

The mapping is a teaching example. Actual event classification depends on the service and API. Confirm the event category before configuring a trail.

## Key takeaways

CloudTrail helps investigate AWS account activity. Understand management and data events, configure trails for the needed retention, protect the log destination, and use CloudTrail alongside application logs and resource state.

## References

- [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [CloudTrail event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
