# Chapter 022 - Understand EC2 Instances and Compute Choices

## Compute runs application work

Compute is the processing capacity that runs a program. AWS offers several compute patterns. The best fit depends on runtime control, scaling, operations, workload duration, and cost model.

- **Amazon EC2:** virtual machines with flexible operating-system and network control. You manage the guest operating system, installed software, and much of the application operations.
- **Containers:** package an application with its runtime dependencies and run it on a container platform. The platform can manage placement and scaling, while you manage images and workload configuration.
- **AWS Lambda:** run functions in response to events without managing a long-running server. You manage function code, permissions, triggers, and runtime settings.
- **Managed application platforms:** deploy application code while the platform handles more of the environment setup and operations.

These categories overlap. Some services can run containers, and some platforms use virtual machines underneath. Focus on which responsibilities you want to manage.

## When EC2 is useful

EC2 is useful when you need operating-system access, custom software, a specific runtime setup, or a workload that does not fit a managed runtime. The trade-off is operational responsibility: patching, hardening, monitoring, backups, and capacity planning need attention.

An EC2 instance has properties such as instance family and size, machine image, storage, networking, and security groups. A larger instance is not automatically the right fix for a slow application. Measure CPU, memory, network, storage, and application behavior first.

## Example: choose a compute model

- A legacy service needs a custom operating-system package: EC2 may fit.
- A small event handler runs when a file arrives: a function may fit.
- A web service is already packaged as a container: a container service may fit.
- A team wants a guided deployment workflow and less server maintenance: a managed application platform may fit.

Compare operational effort and total cost, not only the advertised compute price.

## Instance lifecycle

An instance can be launched, running, stopped, started, rebooted, or terminated. Stopping an instance does not necessarily remove charges for attached storage or other associated resources. Termination removes the instance, but storage deletion behavior depends on configuration. Check attached volumes and retained data before cleanup.

## Exercises with answers

### 1. Which option gives the most direct guest operating-system control: EC2 or a serverless function?

**Answer:** EC2. It gives more control and more operating-system maintenance responsibility.

### 2. A function should run after an object upload. Which compute pattern is a natural starting point?

**Answer:** Event-triggered serverless compute such as a function, subject to the workload's runtime and service requirements.

### 3. Does stopping an instance guarantee that every associated charge stops?

**Answer:** No. Attached storage, addresses, backups, and other resources may continue to incur charges.

### 4. What should you measure before resizing an instance?

**Answer:** Resource metrics and application behavior, including CPU, memory, network, storage, and request latency or errors.

## Solved coding challenge: select a compute pattern

Create a simple rule-based recommendation for three learning cases.

~~~python
def compute_choice(needs):
    if needs.get("event_driven") and needs.get("short_task"):
        return "function"
    if needs.get("container_image"):
        return "container platform"
    if needs.get("os_control"):
        return "virtual machine"
    return "compare managed application options"

print(compute_choice({"event_driven": True, "short_task": True}))
print(compute_choice({"os_control": True}))
~~~

**Expected output:**

~~~text
function
virtual machine
~~~

The rules illustrate a first decision. Real architecture selection also considers duration, concurrency, dependencies, scaling, security, availability, team skills, and cost.

## Key takeaways

EC2 provides flexible virtual-machine control, containers package applications, functions run event-driven code, and managed platforms reduce some operational work. Choose based on workload needs and the responsibilities your team can operate.

## References

- [Amazon EC2 concepts](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Amazon EC2 instance types](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html)
