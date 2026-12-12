# Chapter 080 - Design for High Availability and Scaling

## What you will learn

This chapter explains high availability, fault tolerance, and scaling. You will learn how to reduce single points of failure, distribute workloads, and choose scaling signals that match real demand.

## Availability and resilience

A highly available service is designed to continue operating when part of the system fails. No design can promise that every component will always be available. The goal is to reduce the chance and impact of failure and restore service within an acceptable time.

A single server in one location is a single point of failure. If that server stops, the entire service may stop. Multiple instances in separate Availability Zones can reduce dependence on one facility, when the application and data layer are designed to support it.

## Horizontal and vertical scaling

- **Vertical scaling**: increase the capacity of one machine, such as giving it more CPU or memory.
- **Horizontal scaling**: add more instances or workers and distribute work among them.

Vertical scaling is straightforward but has limits and may require a restart. Horizontal scaling can handle larger or changing demand, but requires the application to share or externalize state and coordinate work safely.

## Availability Zones and Regions

Availability Zones are separate locations within an AWS Region with independent infrastructure. Deploying across multiple zones can improve resilience to a zone-level issue. A multi-Region design can address some larger regional disruptions, but increases complexity, data replication concerns, latency, and cost.

Choose the design from recovery goals and business needs. Do not assume every application needs multi-Region active-active architecture.

## Load balancing and health

A load balancer distributes requests among targets. Health checks help avoid sending traffic to targets that should not receive work. Targets should be replaceable when practical, and the application should not rely on local instance state that disappears during replacement.

## Autoscaling

Autoscaling adjusts capacity according to defined conditions or schedules. A good policy considers:

- The metric that reflects demand, such as requests per target or queue backlog.
- Minimum and maximum capacity.
- How quickly new capacity starts and becomes ready.
- Cooldown or stabilization behavior.
- What happens during a sudden surge.
- Cost limits and monitoring.

CPU alone may be a poor scaling signal if the true bottleneck is database connections or queue age. Pick a metric that corresponds to work demand.

## Example: stateless web service

A web application stores session data in a shared data store rather than on a single server. Multiple application instances run across zones behind a load balancer. An Auto Scaling group adds instances when the number of requests per target rises and removes excess capacity after demand falls.

This design can scale horizontally because any healthy instance can serve a request. The database and shared store still need their own availability plan.

## Exercises

### Exercise 1: identify a single point of failure

**Question:** A critical service runs on one instance in one Availability Zone. What is a major risk?

**Answer:** Failure of that instance or zone may make the entire service unavailable. Multiple targets across zones can reduce this risk when the application supports it.

### Exercise 2: choose a scaling direction

**Question:** A web service needs to add capacity by running more identical workers. Is this horizontal or vertical scaling?

**Answer:** Horizontal scaling.

### Exercise 3: select a queue metric

**Question:** A worker fleet processes messages. What metric could signal that work is waiting too long?

**Answer:** Queue depth and especially the age of the oldest message can help indicate backlog and delay.

### Exercise 4: evaluate multi-Region

**Question:** Is a multi-Region active-active setup always the best first design for a small internal tool?

**Answer:** No. It adds cost and operational complexity. Choose a recovery design based on business impact, recovery goals, and team capability.

## Solved coding challenge: calculate desired worker capacity

This Python example estimates workers from a simple backlog target. It rounds up so every message is assigned to a worker group.

```python
import math

backlog = 137
messages_per_worker = 50
minimum_workers = 2

needed = math.ceil(backlog / messages_per_worker)
desired = max(minimum_workers, needed)
print(f"Desired workers: {desired}")
```

**Output:**

```text
Desired workers: 3
```

This simplified calculation ignores processing speed, message arrival rate, startup time, and cost caps. Real autoscaling policies need tested signals and bounded capacity.

## Key takeaways

- High availability reduces the impact of component failures.
- Horizontal scaling adds instances; vertical scaling enlarges one instance.
- Multiple Availability Zones can reduce zone-level risk.
- Autoscaling needs relevant signals, safe limits, and readiness checks.
- Multi-Region designs should match recovery requirements and operational capacity.

## References

- [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
