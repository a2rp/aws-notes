# Chapter 029 - Scale EC2 with Auto Scaling Groups

## Why use an Auto Scaling group

An Auto Scaling group (ASG) manages a group of EC2 instances according to a desired capacity and configured limits. It can replace unhealthy instances and adjust capacity based on schedules or scaling policies.

A common setup uses:

- A launch template describing the image, instance type, security groups, role, and storage.
- Minimum, desired, and maximum capacity values.
- Subnets in multiple AZs.
- Health checks that help determine whether instances are healthy.
- A scaling policy based on a measured signal such as average CPU or request demand.

An ASG can help with availability and changing demand, but it does not guarantee application correctness. Instances need to start reliably, receive configuration, and access required data.

## Desired capacity and limits

- **Minimum:** the group should not scale below this count.
- **Desired:** the target count the group attempts to maintain.
- **Maximum:** an upper bound that limits scaling.

Example: minimum 2, desired 3, maximum 8. The group starts with a target of three instances, can scale down no lower than two, and should not scale above eight through that group configuration.

Maximum capacity is a safety control, but it can also limit performance during a surge. Choose limits with expected demand, account quotas, and budget in mind.

## Scaling policies

A target tracking policy tries to maintain a metric near a target. Step policies add or remove capacity based on thresholds. Scheduled scaling adjusts capacity at known times, such as a daily class registration window.

Choose metrics that represent demand or user experience. CPU can be useful for CPU-bound work but may not reflect a database bottleneck or slow external dependency. Combine scaling with monitoring and load testing.

## Example: scheduled class registration

A school expects heavy traffic from 8 AM to 10 AM. A scheduled policy can raise desired capacity before 8 AM and reduce it after the event, while retaining a safe minimum. If demand is unpredictable, a reactive policy based on request count or latency can complement the schedule.

The service should be stateless or store session data in a shared service so requests can move between instances. If a user session exists only in one instance's memory, replacing or scaling instances can disrupt that session.

## Exercises with answers

### 1. What is the purpose of an ASG maximum capacity?

**Answer:** It sets an upper bound on the group's configured size, helping limit uncontrolled scaling while also defining the maximum available capacity.

### 2. Why should an application be stateless or use shared session storage when scaling horizontally?

**Answer:** Requests may be sent to different instances, and instances can be replaced. Local-only session data may disappear or be unavailable to the next instance.

### 3. Is CPU always the best scaling metric?

**Answer:** No. It depends on the workload. Request rate, queue depth, latency, or another metric may better represent demand.

### 4. What happens when an instance becomes unhealthy?

**Answer:** An appropriately configured group can replace it to maintain desired capacity, subject to health checks and capacity availability.

## Solved coding challenge: calculate bounded desired capacity

Write a helper that applies a scaling change while respecting minimum and maximum limits.

~~~python
def bounded_capacity(current, change, minimum, maximum):
    proposed = current + change
    return max(minimum, min(proposed, maximum))

print(bounded_capacity(3, 2, 2, 8))
print(bounded_capacity(3, -5, 2, 8))
~~~

**Expected output:**

~~~text
5
2
~~~

The helper clamps the proposed capacity to the configured range. A production scaling system also considers metrics, warm-up times, health, quotas, deployment state, and budget.

## Key takeaways

Auto Scaling groups maintain a target fleet within configured limits and can replace unhealthy instances or respond to demand. Use launch templates, multi-AZ placement, suitable health checks, meaningful metrics, and budget-aware limits.

## References

- [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Create an Auto Scaling group](https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-your-first-auto-scaling-group.html)
