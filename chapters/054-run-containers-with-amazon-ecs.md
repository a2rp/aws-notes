# Chapter 054 - Run Containers with Amazon ECS

## What ECS manages

Amazon Elastic Container Service (ECS) is a managed container orchestration service. It schedules and runs containerized workloads and helps maintain their desired count.

Important ECS concepts:

- **Cluster:** a logical place to group tasks and services.
- **Task definition:** a blueprint describing containers, image, CPU and memory, networking, roles, logging, and other settings.
- **Task:** a running copy of a task definition.
- **Service:** maintains a desired number of tasks and can connect them to load balancing and scaling.

## Choose compute capacity

ECS can run tasks on AWS Fargate, where AWS manages the underlying compute capacity, or on EC2 instances that you manage as a capacity pool. Fargate reduces host maintenance. EC2 can provide more host control and may fit specialized capacity or cost needs. Compare workload requirements and current pricing.

## Two roles with different purposes

- The **task execution role** lets the ECS agent perform setup actions such as pulling an image and sending logs.
- The **task role** grants permissions to the application code inside the container.

Keep these roles separate and narrow. Do not grant the application access to the execution role's permissions unless it specifically needs them.

## Example: web service deployment

A task definition references an image in ECR, sets a container port, and sends application logs to a log group. An ECS service starts the desired tasks in private subnets and registers them with a load balancer. The target security group permits traffic from the load balancer, while the task role permits only the specific data actions required by the application.

## Health and scaling

A service can replace unhealthy tasks and scale desired count. Health checks should reflect whether the application can serve requests, not merely whether its process exists. Set resource requests, autoscaling targets, and maximum capacity to protect downstream systems and budget.

Use logs and metrics to investigate failed image pulls, startup errors, task restarts, resource pressure, and network access.

## Exercises with answers

### 1. What is a task definition?

**Answer:** A blueprint that describes how a task's containers should run, including images and resource and networking settings.

### 2. What does an ECS service do?

**Answer:** It maintains a desired number of tasks and can connect them with load balancing and scaling behavior.

### 3. What is the difference between a task role and an execution role?

**Answer:** The task role grants the application permissions. The execution role grants the ECS agent permissions needed to prepare and operate the task, such as image pulls and log delivery.

### 4. What should an ECS health check confirm?

**Answer:** That the application is ready to serve its intended traffic, rather than simply that a process exists.

## Solved coding challenge: validate a task deployment plan

Write a simple Python check that ensures a task definition has an image, a task role, and a positive desired count.

~~~python
plan = {
    "image": "registry/bookclub-api@sha256:example",
    "task_role": "BookClubReadRole",
    "desired_count": 2,
}

required = bool(plan.get("image")) and bool(plan.get("task_role"))
valid_count = isinstance(plan.get("desired_count"), int) and plan["desired_count"] > 0
print("ready" if required and valid_count else "review plan")
~~~

**Expected output:**

~~~text
ready
~~~

The example checks a few fields only. A real deployment review should validate the image digest, execution role, ports, resource values, secrets handling, network placement, logging, health checks, and cost.

## Key takeaways

ECS runs containers using task definitions, tasks, and services. Choose Fargate or EC2 based on operations and workload needs. Keep task and execution roles separate, and monitor health, logs, scaling, and cost.

## References

- [Amazon ECS Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [Amazon ECS task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html)
