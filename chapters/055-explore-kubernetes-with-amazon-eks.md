# Chapter 055 - Explore Kubernetes with Amazon EKS

## Kubernetes and EKS

Kubernetes orchestrates containerized applications using declarative resources. You describe the desired state, such as three application replicas, and the system works to keep the running state close to it.

Amazon Elastic Kubernetes Service (EKS) is a managed Kubernetes service. AWS manages the Kubernetes control plane, while you still configure cluster access, workloads, networking, node capacity, add-ons, security, and upgrades. Worker capacity can use EC2 nodes or supported serverless compute options.

## Core Kubernetes objects

- **Pod:** the smallest deployable unit, containing one or more closely related containers.
- **Deployment:** maintains a desired number of pod replicas and coordinates updates.
- **Service:** provides a stable network endpoint for a set of pods.
- **Namespace:** groups resources within a cluster.
- **ConfigMap and Secret:** provide configuration and sensitive values through supported mechanisms. Protect secrets carefully and understand where they are stored and encrypted.

A cluster is not secure by default just because it is managed. Control who can access the Kubernetes API and what they may do inside the cluster.

## Identity and access

AWS IAM controls authentication to AWS APIs and can participate in EKS access configuration. Kubernetes RBAC controls actions on Kubernetes resources. These are related but distinct layers. A user may be allowed to connect to a cluster but still lack permission to create a deployment, or may have Kubernetes permissions without access to unrelated AWS resources.

Use workload identity mechanisms to grant pods limited access to AWS services. Avoid node-wide permissions that give every pod broad access.

## Example: desired replicas

A deployment might declare three replicas of `bookclub-api`. If one pod stops, the controller attempts to create a replacement. A Service routes traffic to ready pods. A load balancer or ingress component can expose the application outside the cluster.

Readiness and liveness probes serve different purposes: readiness determines whether a pod should receive traffic; liveness can indicate that a process needs restarting. Incorrect probes can cause traffic disruption or restart loops.

## Operate the cluster

Plan Kubernetes version upgrades, node images, add-on compatibility, security patches, logging, metrics, resource requests, and capacity. EKS clusters and supporting compute can incur charges. Remove test clusters and node resources when finished, while retaining data according to policy.

## Exercises with answers

### 1. What does a Deployment maintain?

**Answer:** A desired number of pod replicas and the rollout state of the application.

### 2. What does a Kubernetes Service provide?

**Answer:** A stable network endpoint for a selected set of pods.

### 3. Are IAM and Kubernetes RBAC the same permission system?

**Answer:** No. IAM controls AWS identity and API permissions. Kubernetes RBAC controls actions on Kubernetes resources within the cluster.

### 4. What is the purpose of a readiness probe?

**Answer:** It indicates whether a pod is ready to receive traffic.

## Solved coding challenge: calculate deployment capacity

Write a small Python function that calculates the number of application containers for a deployment when each pod uses two containers.

~~~python
def container_count(replicas, containers_per_pod):
    if replicas < 0 or containers_per_pod < 0:
        raise ValueError("Counts cannot be negative")
    return replicas * containers_per_pod

print(container_count(3, 2))
~~~

**Expected output:**

~~~text
6
~~~

The multiplication estimates container count from replica count. Real resource planning also accounts for sidecars, init containers, rollout surge, daemon workloads, CPU, memory, and node capacity.

## Key takeaways

EKS manages the Kubernetes control plane, but teams operate access, workloads, networking, nodes, add-ons, and upgrades. Understand Kubernetes objects and keep AWS IAM permissions distinct from in-cluster RBAC.

## References

- [What is Amazon EKS?](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
