# Chapter 002 - Understand Cloud Computing Foundations

## What cloud computing means

Cloud computing lets you request technology resources over a network when you need them. Instead of buying a server, waiting for delivery, installing it, and maintaining its hardware, you can provision a virtual server through a provider. You still make design and security decisions, but the provider operates the underlying facilities and physical equipment.

A cloud service may provide compute, storage, databases, networking, identity, analytics, or application tools. You combine services to solve a workload's needs.

## The five ideas to remember

### 1. On-demand access

You can request a resource when your workload needs it. For example, a developer can create a test database for a short experiment and remove it afterward.

### 2. Network access

Authorized users and applications reach cloud resources over networks. A resource can be public, private, or reachable only from a controlled connection. Network reachability does not automatically mean permission to use the resource.

### 3. Shared resource pools

A provider operates large pools of physical hardware and assigns isolated capacity to customers. Isolation and permissions are essential because many customers use the provider's infrastructure.

### 4. Elasticity

Capacity can grow or shrink as demand changes. A ticketing site may need more application capacity while a popular event is on sale and less afterward. Scaling should follow measured demand and safe limits.

### 5. Measured usage

Cloud services commonly track usage such as running time, stored data, requests, or transferred data. Charges depend on the service and its pricing model. Check the current account billing view and service pricing before experimenting; a free offer or credit does not guarantee every use is free.

## Service models

- **Infrastructure as a Service:** You manage operating systems and applications on provider-managed compute and networking. Example: a virtual machine you patch and configure.
- **Platform as a Service:** The provider manages more of the runtime platform so you can focus on application code. Example: deploying an application package to a managed application environment.
- **Software as a Service:** You use a finished application while the provider manages the application platform. Example: a hosted email or collaboration product.

These labels describe responsibility boundaries. Real products may combine characteristics, so examine what you must configure and maintain.

## Deployment choices

- **Public cloud:** Resources run on a cloud provider's infrastructure and are accessed through controlled network paths.
- **Private cloud:** Cloud-like resources are dedicated to one organization, often in its own environment or through a dedicated provider arrangement.
- **Hybrid cloud:** Systems in a private environment connect to cloud services. A company might keep an older internal system while adding cloud-based analytics.

A deployment choice is an architecture decision. It depends on security, regulation, existing systems, skills, latency, and cost.

## Example: a school registration site

During normal weeks, 200 students may visit a registration site. During course selection, 2,000 may arrive in a short period.

A cloud design could scale application capacity for the busy window, keep student records in a managed database, store static images in object storage, and send metrics to an operations dashboard. Elastic capacity helps respond to demand, but limits and alarms are needed so unexpected traffic does not create an uncontrolled bill.

## Example: estimate what can be measured

Suppose a service records:

- 2 virtual machines running for 10 hours each
- 50 GB of stored objects
- 3 million application requests

This is not enough information to calculate a bill because each service has its own rates, region, request types, transfer charges, and discounts. It is enough to identify what usage dimensions to investigate. Never treat a made-up estimate as an invoice.

## Common misconceptions

- “Cloud means no servers.” There are still servers; the provider manages physical infrastructure, while the customer may manage virtual machines or application code.
- “Cloud is automatically cheaper.” It can reduce upfront purchasing, but idle resources, data transfer, and poor sizing can waste money.
- “A resource is private because it is in the cloud.” Privacy depends on identity, network settings, encryption, and service configuration.
- “Elastic means unlimited.” Quotas, service limits, budgets, and safe scaling policies still matter.

## Exercises with answers

### 1. A team needs to run a virtual machine and install its own operating system packages. Which service model is the closest fit?

**Answer:** Infrastructure as a Service. The team manages the guest operating system and software, while the provider manages the physical host and facilities.

### 2. Give two reasons a workload might use hybrid cloud.

**Answer:** It may need to keep an existing internal system while adding cloud capacity, or it may have data, connectivity, latency, or compliance constraints that require both environments.

### 3. Does elasticity guarantee a lower bill?

**Answer:** No. Elasticity can match capacity to demand, but a workload can still scale too far, keep unused resources running, or incur request and data-transfer charges.

### 4. Name three measurements that could affect cloud cost.

**Answer:** Compute time, stored data amount, and number of requests. Network transfer is another common measurement.

## Solved coding challenge: classify a workload

Create a small program that labels each example as `IaaS`, `PaaS`, or `SaaS` based on who mainly manages the application runtime.

~~~python
examples = {
    "virtual machine managed by our team": "IaaS",
    "managed app runtime": "PaaS",
    "hosted email application": "SaaS",
}

for workload, model in examples.items():
    print(f"{workload}: {model}")
~~~

**Expected output:**

~~~text
virtual machine managed by our team: IaaS
managed app runtime: PaaS
hosted email application: SaaS
~~~

The dictionary stores a workload description as the key and its classification as the value. The loop prints every pair. Classification is a learning aid; real products can share responsibilities across several layers.

## Key takeaways

Cloud computing provides network-accessible, measured resources that can be provisioned on demand and adjusted as needed. Understand the service model and responsibility boundary before choosing a product. Plan for permissions, limits, monitoring, and cost from the beginning.

## Further reading

- [Official documentation](https://docs.aws.amazon.com/) - consult the primary documentation for this chapter topic and current details.
