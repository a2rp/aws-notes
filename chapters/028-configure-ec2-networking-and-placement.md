# Chapter 028 - Configure EC2 Networking and Placement

## Network interface basics

An Elastic Network Interface (ENI) is a virtual network interface for an EC2 instance. It has properties such as a private IP address, security groups, and a subnet association. An instance receives a primary network interface when launched. Some instance types support additional interfaces.

An instance's primary private IPv4 address comes from its subnet range. It is used for communication inside the VPC and connected private networks. A public IPv4 address can allow internet communication when routes and controls permit. Public IPv4 behavior can change when an instance is stopped and started, so do not assume the address is permanent.

An Elastic IP address is a public IPv4 address that can be associated with a resource for a stable address requirement. Public IPv4 addresses and Elastic IPs may incur charges, including when not attached or used, depending on current pricing rules. Check current charges before allocating one.

## Secondary interfaces and addresses

Additional network interfaces or secondary private IPs can support network appliances, application separation, or specific routing designs. They add complexity. Confirm that the instance type and operating system support the intended interface behavior and that security groups and routes are correct.

## Placement groups

Placement groups influence how related instances are positioned on underlying hardware:

- **Cluster:** packs instances close together in one AZ for low-latency, high-throughput communication.
- **Spread:** places a small group on distinct hardware to reduce correlated failures.
- **Partition:** divides instances into logical partitions so groups can be isolated across hardware.

Choose a strategy based on workload behavior. A cluster can improve communication but concentrates instances within an AZ. A spread group emphasizes separation and has placement limits. A partition group supports larger distributed systems that understand partition placement.

Placement groups do not replace multi-AZ architecture, application replication, or backups.

## Example: network and placement plan

A web application can use one private ENI per application instance with a security group allowing inbound application traffic only from the load balancer. If multiple instances exchange latency-sensitive data, a cluster placement group may be evaluated. If three critical controllers need hardware separation, a spread group may be more appropriate.

## Exercises with answers

### 1. What is an ENI?

**Answer:** A virtual network interface associated with a subnet and network properties such as IP addresses and security groups.

### 2. Is a public IPv4 address always a permanent address?

**Answer:** No. A typical automatically assigned public address can change after stop and start. Use a stable address feature only when needed and consider its charges.

### 3. Which placement strategy targets low-latency communication among tightly coupled instances?

**Answer:** Cluster placement.

### 4. Which strategy is intended to separate a small number of important instances across distinct hardware?

**Answer:** Spread placement.

### 5. Do placement groups guarantee that an application remains available during an AZ outage?

**Answer:** No. They affect instance placement. Application availability requires appropriate cross-AZ design, data behavior, routing, and recovery procedures.

## Solved coding challenge: recommend a placement strategy

Write a simple helper that maps workload goals to a starting placement strategy.

~~~python
def placement_for(goal):
    strategies = {
        "low_latency": "cluster",
        "separate_critical_nodes": "spread",
        "distributed_partitions": "partition",
    }
    return strategies.get(goal, "no special placement group")

for goal in ["low_latency", "separate_critical_nodes", "distributed_partitions"]:
    print(f"{goal}: {placement_for(goal)}")
~~~

**Expected output:**

~~~text
low_latency: cluster
separate_critical_nodes: spread
distributed_partitions: partition
~~~

The mapping is a learning aid. Before using a placement group, verify instance compatibility, limits, capacity availability, AZ behavior, and the cost and resilience trade-offs.

## Key takeaways

EC2 networking uses ENIs, IP addresses, security groups, and subnet routes. Placement groups influence physical placement for particular workloads. Select them for a clear reason and do not confuse placement strategy with a complete availability design.

## References

- [EC2 instance networking](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-network.html)
- [Placement groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html)
