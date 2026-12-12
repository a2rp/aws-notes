# Chapter 056 - Deploy Apps with Elastic Beanstalk and App Runner

## Managed application deployment

Managed application platforms reduce the amount of infrastructure a developer must configure directly. They can deploy application code or container images, provision runtime resources, and provide health and scaling features. You still need to understand the resources created, access boundaries, configuration, and charges.

## Elastic Beanstalk

AWS Elastic Beanstalk helps deploy web applications on supported platforms. You provide application code and choose an environment configuration. Elastic Beanstalk provisions and coordinates underlying AWS resources, which can include compute, load balancing, scaling, and monitoring components.

You can inspect and manage the underlying resources. Learn which resources the environment creates, how its health checks work, how environment variables and secrets are handled, and how to update the platform version.

## App Runner service status

AWS App Runner has been closed to new customers. Existing customers can continue using their services, but AWS has said it does not plan to introduce new features. New projects should evaluate other deployment options such as ECS Express Mode or Elastic Beanstalk based on workload needs. Existing App Runner customers planning migration should review their application image, roles, networking, health checks, domain, and traffic-shift plan.

ECS Express Mode can provide a managed path from a container image to an ECS service with supporting infrastructure. It still creates underlying resources such as compute, load balancing, networking, and scaling that can incur charges.

## Example: choose a deployment path

- A team wants to deploy supported application code with a managed environment: evaluate Elastic Beanstalk.
- A team already builds container images and wants a simplified ECS setup: evaluate ECS Express Mode.
- An existing App Runner customer needs to move: containerize source-based workloads if needed, deploy a parallel target, test it, shift traffic gradually, and keep a rollback path.

Do not start a migration by deleting the old environment. Verify the new application and data path first.

## Exercises with answers

### 1. Does a managed deployment platform eliminate the need to review the underlying resources?

**Answer:** No. The team still needs to understand identity, networking, scaling, data protection, and cost for the resources the platform creates.

### 2. Can a new customer start a new App Runner project?

**Answer:** AWS has closed App Runner to new customers. New projects should evaluate supported alternatives such as ECS Express Mode or Elastic Beanstalk.

### 3. What is one advantage of Elastic Beanstalk?

**Answer:** It can deploy supported web applications while coordinating underlying resources such as compute and scaling.

### 4. Why shift traffic gradually during a migration?

**Answer:** It allows the team to observe behavior, limit impact, and roll back if the new environment has problems.

## Solved coding challenge: plan a safe traffic shift

Write a helper that calculates a gradual traffic allocation while ensuring old and new weights add up to 100.

~~~python
def traffic_split(new_weight):
    if not 0 <= new_weight <= 100:
        raise ValueError("Weight must be from 0 through 100")
    return {"old": 100 - new_weight, "new": new_weight}

print(traffic_split(25))
~~~

**Expected output:**

~~~text
{'old': 75, 'new': 25}
~~~

The function checks a single percentage. A real migration also accounts for DNS caching, health, session behavior, data synchronization, rollback readiness, and the cost of running both environments temporarily.

## Key takeaways

Managed platforms simplify deployment but still create resources that need security, operations, and cost review. Elastic Beanstalk remains a managed application option. App Runner is closed to new customers, so new workloads should evaluate current alternatives and existing customers should plan migrations carefully.

## References

- [AWS App Runner Developer Guide](https://docs.aws.amazon.com/apprunner/latest/dg/what-is-apprunner.html)
- [AWS Elastic Beanstalk Developer Guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html)
