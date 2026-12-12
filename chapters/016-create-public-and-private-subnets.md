# Chapter 016 - Create Public and Private Subnets

## What a subnet is

A subnet is a portion of a VPC's IP address range. Every subnet belongs to one Availability Zone. A VPC can contain subnets in multiple AZs so resources can be placed in different locations.

A subnet is often called public when its route table has a route to an internet gateway and resources have a suitable public address and security configuration. A private subnet has no direct route for inbound internet access. The label alone does not create or remove reachability; routes, addresses, and traffic rules work together.

## Public subnet

A public subnet commonly holds internet-facing components such as a public load balancer or a carefully protected bastion replacement. Do not place a database in a public subnet merely because an application needs to reach it.

A public IPv4 address does not bypass security groups or network ACLs. Conversely, a public route without a public address does not make a typical IPv4 instance directly addressable from the internet.

## Private subnet

Private subnets commonly hold application servers, databases, caches, and internal services. An application server might receive incoming requests from a load balancer while having no direct public address.

A private subnet may still need outbound access for updates or external APIs. Depending on requirements, this can use a NAT gateway, a service endpoint, a proxy, or another controlled path. Some options can incur charges. Design outbound connectivity intentionally.

## Example: two AZ, two-tier layout

~~~text
VPC 10.40.0.0/16

AZ A                          AZ B
Public 10.40.1.0/24            Public 10.40.2.0/24
Private 10.40.11.0/24          Private 10.40.12.0/24
~~~

A public load balancer can use public subnets in both AZs. Application instances can use private subnets in both AZs. A database can use private subnets and its own subnet group, depending on the database service's requirements. Security rules should allow only the intended connections.

## Address planning

Choose subnet ranges that:

- Fit inside the VPC CIDR range
- Do not overlap each other
- Leave space for future growth
- Provide enough usable addresses for network interfaces and scaling
- Do not conflict with on-premises or peer networks

Subnets generally cannot be resized by simply changing their existing CIDR. Plan capacity before launch.

## Exercises with answers

### 1. Does the word “public” guarantee that every resource in a subnet can be reached from the internet?

**Answer:** No. Routes, public addressing, security groups, network ACLs, and service configuration all affect reachability.

### 2. Where should a database that must not be directly reachable from the internet usually be placed?

**Answer:** In private subnets, with database ingress allowed only from the application components that need it.

### 3. Why can a private subnet still need an outbound route?

**Answer:** A workload may need to reach external APIs or download updates. The route should be limited and selected based on security and cost requirements.

### 4. Can two subnets in the same VPC use overlapping IPv4 CIDRs?

**Answer:** No. Subnet ranges in a VPC must be distinct and non-overlapping.

## Solved coding challenge: classify subnet routes

Use a simple teaching model: a subnet is marked public if its routes include `0.0.0.0/0` targeting an internet gateway. This does not validate public IP assignment or security rules.

~~~python
subnets = {
    "edge-a": ["10.40.0.0/16 -> local", "0.0.0.0/0 -> igw-example"],
    "app-a": ["10.40.0.0/16 -> local", "0.0.0.0/0 -> nat-example"],
}

for name, routes in subnets.items():
    public_route = any("0.0.0.0/0 -> igw-" in route for route in routes)
    print(f"{name}: {'public route' if public_route else 'no direct IGW route'}")
~~~

**Expected output:**

~~~text
edge-a: public route
app-a: no direct IGW route
~~~

The program checks route text for an internet gateway target. It is a simplified classifier, not a security audit. A production review must inspect address assignment, routing, IPv6 paths, security groups, and network ACLs as well.

## Key takeaways

Subnets divide a VPC range and each belongs to one AZ. Public and private describe routing patterns, not a complete security guarantee. Place only necessary components on public paths and plan private outbound connectivity carefully.

## References

- [Subnets for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [Subnet route tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html)
