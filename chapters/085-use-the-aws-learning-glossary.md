# Chapter 085 - Use the AWS Learning Glossary

## How to use this glossary

Use this glossary while studying the chapters. Each term has a plain-language explanation and, where helpful, a short example. Similar terms are compared so you can distinguish them in practice.

## Cloud and account foundations

- **AWS account**: a boundary for resources, permissions, and billing. A team may use separate accounts for development and production.
- **Region**: a geographic area that contains AWS infrastructure. Choose a Region based on users, data needs, service availability, and cost.
- **Availability Zone**: an isolated location within a Region. Spreading application resources across zones can reduce some failure risks.
- **Shared Responsibility Model**: AWS is responsible for security of the cloud, while customers are responsible for security in the cloud. The exact customer tasks vary by service.
- **Tag**: a key-value label on a resource, such as `environment=dev`.
- **Quota**: a service limit. Plan capacity and request increases where appropriate before a limit blocks growth.

## Identity and security

- **IAM**: AWS Identity and Access Management, used to control identities and permissions.
- **Principal**: an identity that can make a request, such as a user, role, or AWS service.
- **Role**: an identity with permissions that an authorized principal or service can assume.
- **Policy**: a document that describes allowed or denied actions and resources.
- **Least privilege**: grant only the access needed for a task. For example, allow a function to read one bucket prefix instead of every bucket.
- **MFA**: an additional authentication factor beyond a password.
- **KMS key**: a managed cryptographic key used to protect data and control encryption operations.
- **Secret**: sensitive information such as a database password or API token. Store it in a secret manager, not source code.
- **Finding**: a security observation that needs review. A finding is a signal, not automatic proof of an incident.

## Networking

- **VPC**: a logically isolated virtual network in an AWS Region.
- **CIDR block**: an address range written with a prefix, such as `10.0.0.0/16`.
- **Subnet**: a range of IP addresses within a VPC, associated with a route table and a specific Availability Zone.
- **Route table**: rules that determine where network traffic is directed.
- **Internet gateway**: a VPC component that supports communication between a VPC and the internet when routes and security controls allow it.
- **NAT gateway**: a managed component commonly used to let resources in private subnets initiate outbound internet connections without accepting unsolicited inbound connections.
- **Security group**: a stateful virtual firewall associated with a resource's network interface.
- **Network ACL**: a stateless subnet-level traffic control list.
- **Load balancer**: a service that distributes requests among targets.
- **DNS**: the naming system that maps human-readable names to network records.

## Compute and storage

- **EC2 instance**: a virtual server in AWS.
- **AMI**: an Amazon Machine Image used as a template to launch EC2 instances.
- **EBS volume**: block storage that can be attached to an EC2 instance.
- **Snapshot**: a point-in-time backup copy of supported storage or data.
- **S3 bucket**: a container for objects in Amazon S3. A bucket is not the same as a mounted disk.
- **Object**: data stored in S3, along with a key and metadata.
- **Lifecycle rule**: an instruction to transition or expire eligible objects over time.
- **EFS**: a managed file system that can be mounted by supported compute resources.
- **Container image**: a package containing an application and its runtime dependencies.
- **ECR**: a managed registry for container images.

## Databases and serverless services

- **RDS**: a managed relational database service.
- **Aurora**: a relational database engine compatible with selected database systems and managed within AWS.
- **DynamoDB**: a managed NoSQL database that uses tables, items, and keys.
- **Partition key**: a key value used to distribute and locate data in DynamoDB.
- **Index**: an alternate way to query data, designed around an access pattern.
- **Lambda function**: code that runs in response to events without managing a persistent server directly.
- **API Gateway**: a managed service for creating and operating APIs.
- **SQS queue**: a message queue that lets producers and consumers work at different rates.
- **SNS topic**: a publish-subscribe messaging resource that distributes notifications to subscribers.
- **Event-driven architecture**: a design in which components communicate through events rather than requiring every component to call another synchronously.

## Operations and deployment

- **Metric**: a numeric measurement over time, such as request count or latency.
- **Log event**: a time-stamped record of something that happened.
- **Trace**: a connected view of one request across multiple services.
- **Alarm**: a condition that monitors a metric and changes state or triggers a configured action.
- **Runbook**: documented steps for a repeatable operational task or incident.
- **Infrastructure as code**: describing infrastructure in versioned files that can be reviewed and applied repeatedly.
- **CloudFormation stack**: a managed set of AWS resources created or updated from a template.
- **CI/CD**: practices and automation for integrating, testing, and delivering software changes.
- **Artifact**: a packaged output from a build that can be tested or deployed.
- **Rollback**: returning to a previous known-good application or configuration state.

## Reliability and cost

- **High availability**: designing a service to remain usable despite some failures.
- **Horizontal scaling**: adding more instances or workers.
- **Vertical scaling**: increasing the capacity of one instance.
- **RPO**: the maximum acceptable data loss, expressed as a time period.
- **RTO**: the target time to restore service after a disruption.
- **Budget alert**: a notification when cost or usage reaches a threshold. It is not automatically a universal spending cap.
- **Right-sizing**: matching resource capacity to measured workload needs.
- **Migration wave**: a group of workloads scheduled to move together during a migration program.

## Common comparisons

| Terms | Difference |
| --- | --- |
| Region and Availability Zone | A Region is a geographic area; an Availability Zone is an isolated location within it. |
| Security group and network ACL | A security group is stateful and associated with network interfaces; a network ACL is stateless and applies at subnet boundaries. |
| EBS and S3 | EBS provides block storage for compute; S3 stores objects in buckets. |
| Metric and log | A metric summarizes numeric behavior; a log records detailed events. |
| RPO and RTO | RPO limits data loss; RTO sets the recovery time target. |
| Role and policy | A role is an identity; a policy defines permissions. |
| Rehost and refactor | Rehost moves with few changes; refactor redesigns the application. |

## Exercises

### Exercise 1: choose the storage term

**Question:** You need a container for image files identified by object keys. Which term fits?

**Answer:** An S3 bucket stores objects, each identified by a key.

### Exercise 2: distinguish subnet controls

**Question:** Which is stateful, a security group or a network ACL?

**Answer:** A security group is stateful. A network ACL is stateless.

### Exercise 3: distinguish recovery goals

**Question:** A business accepts 15 minutes of data loss but needs the service back in 90 minutes. What are the targets?

**Answer:** RPO is 15 minutes and RTO is 90 minutes.

### Exercise 4: select the right observability signal

**Question:** Which is best for following one request through an API, a function, and a database call?

**Answer:** A trace connects the request path. Metrics and logs provide complementary signals.

## Solved coding challenge: quiz yourself on terms

This Python program checks answers to a small glossary quiz and reports the score.

```python
questions = {
    "numeric measurement over time": "metric",
    "maximum acceptable data loss": "rpo",
    "identity that can be assumed": "role",
}

answers = ["metric", "rpo", "role"]
score = 0

for expected, answer in zip(questions.values(), answers):
    if answer.strip().lower() == expected:
        score += 1

print(f"Score: {score}/{len(questions)}")
```

**Output:**

```text
Score: 3/3
```

The dictionary stores expected answers and the list stores learner responses. Try changing one answer to confirm that the score decreases.

## Key takeaways

- Learn terms by connecting them to a design decision or example.
- Roles are identities; policies describe permissions.
- Metrics, logs, and traces answer different operational questions.
- RPO describes data loss; RTO describes recovery time.
- Revisit this glossary as you complete the capstones and study plan.

## References

- [AWS General Reference glossary](https://docs.aws.amazon.com/general/latest/gr/glos-chap.html)
- [AWS Documentation](https://docs.aws.amazon.com/)
