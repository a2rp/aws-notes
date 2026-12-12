# Chapter 086 - Follow the AWS Syllabus and Study Plan

## Course map

This final chapter organizes the AWS notes into a practical sequence. Work through the chapters in order when you are new to cloud computing. If you already know a section, review its exercises and continue when you can explain the ideas and make safe design choices.

## Syllabus

### Part 1: Cloud and account foundations

Study Chapters 001-013. Learn cloud concepts, Regions and Availability Zones, shared responsibility, account protection, IAM, the CLI and SDKs, billing, tagging, and the Well-Architected perspective.

**Checkpoint:** Explain why a role is safer for an application than a long-lived personal access key, and identify who is responsible for protecting an AWS resource.

### Part 2: Networking

Study Chapters 014-021. Learn VPCs, CIDR ranges, subnets, route tables, gateways, traffic controls, endpoints, private connections, and DNS.

**Checkpoint:** Draw a public entry point, private application subnet, and private database subnet. Explain how a request reaches the application without exposing the database publicly.

### Part 3: Compute and storage

Study Chapters 022-038. Learn EC2, images, connection methods, EBS, snapshots, scaling, load balancing, S3, file storage, and storage selection.

**Checkpoint:** Choose between block storage, object storage, and shared file storage for three example workloads.

### Part 4: Databases

Study Chapters 039-045. Learn RDS, backups, Aurora, DynamoDB keys and indexes, caching, and database selection.

**Checkpoint:** Match a relational application, key-value lookup, and frequently repeated read to suitable database or cache approaches.

### Part 5: Serverless and event-driven systems

Study Chapters 046-052. Learn Lambda, API Gateway, EventBridge, SQS, SNS, Step Functions, and serverless application patterns.

**Checkpoint:** Explain when to use a queue between two services and how a workflow differs from a single function.

### Part 6: Containers and application delivery

Study Chapters 053-060. Learn container images, ECR, ECS, EKS, application deployment choices, CloudFront, Route 53 routing, and TLS certificates.

**Checkpoint:** Describe a request path from a user to an HTTPS application and identify the role of DNS, certificates, and content delivery.

### Part 7: Security and operations

Study Chapters 061-073. Learn workload roles, secrets, encryption, audit trails, configuration tracking, threat detection, web protection, CloudWatch metrics and logs, tracing, health checks, and runbooks.

**Checkpoint:** Given an alert, explain how to identify the resource owner, gather evidence, choose a safe response, and record what happened.

### Part 8: Infrastructure, delivery, and cost

Study Chapters 074-079. Learn CloudFormation, CDK, build pipelines, release strategies, budgets, and cost optimization.

**Checkpoint:** Explain how a change is reviewed, tested, deployed gradually, and monitored while keeping credentials out of source control.

### Part 9: Reliability, recovery, and migration

Study Chapters 080-082. Learn availability, scaling, backups, RPO, RTO, recovery patterns, and migration strategies.

**Checkpoint:** Choose recovery objectives for a sample service and select a migration approach that fits its business constraints.

### Part 10: Capstones and review

Complete Chapters 083-086. Design a secure web application, plan a serverless API, revisit key terms, and use this study plan to identify gaps.

## Suggested six-week schedule

The schedule is flexible. Spend more time on networking, identity, and data design if those ideas are new.

| Week | Focus | Practice outcome |
| --- | --- | --- |
| 1 | Chapters 001-021 | Draw an account and network layout with public and private boundaries. |
| 2 | Chapters 022-045 | Compare compute, storage, and database choices for a sample application. |
| 3 | Chapters 046-060 | Design a request flow using a serverless or container option. |
| 4 | Chapters 061-073 | Write a security response checklist and a monitoring dashboard plan. |
| 5 | Chapters 074-082 | Outline deployment, cost controls, scaling, and disaster recovery. |
| 6 | Chapters 083-086 | Complete both capstones and explain the design decisions aloud. |

## Study method for each chapter

1. Read the explanation and write down unfamiliar terms.
2. Trace each example by hand before running any code.
3. Answer the exercises without looking at the solutions first.
4. Compare your reasoning with the answer and fix misunderstandings.
5. Complete the coding challenge and modify one input or condition.
6. Summarize the chapter in a few sentences using your own example.
7. For hands-on AWS work, use a controlled account, estimate cost, and remove practice resources safely when finished.

## Final readiness checklist

You are ready to build a small AWS learning project when you can:

- Explain account, Region, Availability Zone, and shared responsibility.
- Use IAM roles and least-privilege permissions in a design.
- Draw a network with appropriate public and private paths.
- Select compute, storage, and databases from workload needs.
- Explain how a request reaches an application and how data is protected.
- Describe where metrics, logs, traces, alarms, and findings help.
- Outline a repeatable infrastructure and software deployment process.
- Estimate cost and assign an owner to budget alerts.
- State RPO and RTO and explain how a restore is tested.
- Investigate a finding or incident using evidence and a written process.

## Exercises

### Exercise 1: outline a secure request path

**Question:** A browser needs to submit an order. Name a safe high-level path through an AWS application.

**Answer:** The browser connects over HTTPS to a controlled application entry point, such as a load balancer or API. The application authenticates and authorizes the request, validates it, and uses a workload role to access private data services.

### Exercise 2: choose monitoring signals

**Question:** A team wants to detect service errors and locate which dependency caused a slow request. Which signals help?

**Answer:** Error count or rate and latency metrics reveal trends, logs provide event details, and a distributed trace can show the request path and timing across dependencies.

### Exercise 3: plan recovery

**Question:** A business allows at most one hour of data loss and wants recovery within four hours. State its objectives and one way to test them.

**Answer:** RPO is one hour and RTO is four hours. Perform a timed restore in an isolated environment, validate data and application behavior, and record whether the targets were met.

### Exercise 4: prepare a release

**Question:** What should a team confirm before sending a new version to all users?

**Answer:** Tests and reviews passed, the artifact is known, the rollout has an owner and rollback plan, relevant health and customer metrics are monitored, and the new version is compatible with data and dependencies.

## Solved coding challenge: track study progress

This Python program calculates completion and lists the remaining chapters from a short sample plan.

```python
chapters = [
    {"number": 1, "title": "Cloud foundations", "done": True},
    {"number": 2, "title": "Networking", "done": True},
    {"number": 3, "title": "Databases", "done": False},
    {"number": 4, "title": "Security operations", "done": False},
]

completed = sum(1 for chapter in chapters if chapter["done"])
percent = completed / len(chapters) * 100
remaining = [chapter for chapter in chapters if not chapter["done"]]

print(f"Progress: {completed}/{len(chapters)} ({percent:.0f}%)")
print("Next:", remaining[0]["title"])
```

**Output:**

```text
Progress: 2/4 (50%)
Next: Databases
```

The program counts completed chapters and selects the first unfinished one. To use this with the full course, create one record per chapter and update its `done` value after you can explain the topic and solve its practice.

## Key takeaways

- Follow the learning path from cloud foundations through networking, services, security, operations, and architecture.
- Attempt exercises before reviewing their answers, then modify each coding challenge.
- Estimate cost and verify security, ownership, and recovery before using real resources.
- Use the capstones to connect concepts and explain your design decisions.

## You have completed the course

Finishing the notes gives you a foundation, not automatic production expertise. Keep practicing architecture decisions, review current service behavior before deployment, and learn from measured results in safe environments. Start with a small project, document what you build, and improve it one verified step at a time.
## References

- [AWS Skill Builder](https://skillbuilder.aws/)
- [AWS Training and Certification](https://aws.amazon.com/training/)
