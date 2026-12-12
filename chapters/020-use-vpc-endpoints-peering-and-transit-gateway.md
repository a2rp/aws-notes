# Chapter 020 - Use VPC Endpoints, Peering, and Transit Gateway

## Connect to services without a public internet path

A VPC endpoint provides a path from a VPC to supported AWS services or endpoint services. It can help keep service traffic on private network paths and reduce the need for internet gateways or NAT for that traffic.

Common endpoint patterns include:

- **Gateway endpoints:** route traffic for supported services through route tables. They are commonly used for object and key-value storage services.
- **Interface endpoints:** create private network interfaces in selected subnets, powered by AWS PrivateLink. They use security groups and service-specific DNS behavior.

Endpoint availability, Region support, pricing, and policy options vary. Check the current details for the target service before using an endpoint.

## Connect VPCs with peering

VPC peering connects two VPCs using private IP addresses. The VPCs need non-overlapping address ranges and routes in both directions. Security groups and network ACLs must also permit the traffic.

Peering is not transitive. If VPC A peers with VPC B, and B peers with C, that does not automatically allow A to reach C through B. Each VPC needs the intended direct relationship or a different network design.

## Use Transit Gateway as a hub

Transit Gateway can connect multiple VPCs and on-premises networks through a central routing hub. It can simplify a large network compared with maintaining many individual peering connections, but introduces route tables, attachments, governance, and potential charges to plan.

## Example: choose a connection method

- One VPC needs private access to a supported AWS service: consider the appropriate VPC endpoint.
- Two small VPCs need direct communication and have non-overlapping CIDRs: peering may fit.
- Many VPCs and offices need shared, centrally managed connectivity: evaluate a transit gateway design.

The right choice depends on network size, routing requirements, security boundaries, operations, and cost.

## Example: endpoint access controls

A workload role might be allowed to read a specific bucket, while an endpoint policy adds another restriction on traffic through that endpoint. Endpoint policies do not replace IAM identity policies or resource policies. Evaluate all controls together.

## Exercises with answers

### 1. What is the purpose of a VPC endpoint?

**Answer:** It provides a VPC path to supported services or endpoint services without requiring the same public internet path used by a public endpoint.

### 2. Is VPC peering transitive?

**Answer:** No. A peering relationship between A and B does not automatically route A to C through B.

### 3. What must be checked before peering two VPCs?

**Answer:** Their CIDR ranges must not overlap, routes must exist in both directions, traffic controls must allow the connection, and the design must account for non-transitivity.

### 4. When might a hub design be easier than many peering links?

**Answer:** When multiple VPCs and networks need centrally managed connectivity and routing.

## Solved coding challenge: estimate mesh connection growth

A full mesh of `n` VPCs needs `n * (n - 1) / 2` pairwise links. Write a Python function to compare link counts for small meshes.

~~~python
def mesh_links(vpc_count):
    if vpc_count < 0:
        raise ValueError("Count cannot be negative")
    return vpc_count * (vpc_count - 1) // 2

for count in [2, 4, 6]:
    print(f"{count} VPCs: {mesh_links(count)} links")
~~~

**Expected output:**

~~~text
2 VPCs: 1 links
4 VPCs: 6 links
6 VPCs: 15 links
~~~

The formula counts each pair once. This illustrates why a hub may simplify connectivity as the network grows, but it does not account for routing, redundancy, service limits, or cost.

## Key takeaways

Endpoints provide private paths to supported services. Peering directly connects two non-overlapping VPCs but is not transitive. Transit Gateway provides a hub for larger connectivity designs. Review routes, permissions, security, service availability, and cost together.

## References

- [AWS PrivateLink and VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
