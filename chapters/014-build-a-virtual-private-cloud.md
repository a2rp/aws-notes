# Chapter 014 - Build a Virtual Private Cloud

## What a VPC is

A Virtual Private Cloud (VPC) is a logically isolated network for AWS resources in a Region. It gives you control over an IP address range, subnets, route tables, and network controls. A VPC is regional, while each subnet belongs to one Availability Zone.

A VPC is not automatically private just because it has that name. Whether a resource can communicate with the internet or another network depends on routes, gateways, and security controls.

## Plan before creating

Write a simple network plan first:

- Choose a private IP range that does not overlap with networks you may connect later.
- Decide how many AZs the workload should use.
- Divide the range into subnet ranges.
- Decide which components need inbound or outbound connectivity.
- Plan route tables and traffic controls.
- Name and tag resources consistently.

CIDR ranges are explained in the next chapter. For now, remember that subnet ranges must fit inside the VPC range and should not overlap each other.

## Example: a two-tier learning network

A book club application might use:

~~~text
VPC: 10.20.0.0/16
  Public subnet in AZ A: 10.20.1.0/24
  Private subnet in AZ A: 10.20.11.0/24
  Public subnet in AZ B: 10.20.2.0/24
  Private subnet in AZ B: 10.20.12.0/24
~~~

The public subnets may contain a public entry point such as a load balancer. Application servers and databases can be placed in private subnets if their design does not require direct public addresses. A private subnet still needs a planned route for required outbound connections, such as package updates, and that route can have costs.

## Default VPC and custom VPC

An account may include a default VPC in a Region. It can be convenient for first experiments, but its defaults may not match a production design. A custom VPC lets you plan address ranges, subnets, and routes intentionally. Do not delete a default network just because it is unused without checking whether other resources depend on it.

## Design principles

- Use private address ranges that do not conflict with connected networks.
- Spread important resources across AZs when the availability requirement calls for it.
- Put only necessary public-facing components in public subnets.
- Keep databases and internal application components off direct public paths.
- Use the smallest useful inbound access scope.
- Document routes and dependencies before changing them.

## Exercises with answers

### 1. Is a VPC global or regional?

**Answer:** A VPC is regional. Its subnets are each associated with one AZ in that Region.

### 2. Does a public IP alone guarantee that a resource is reachable from the internet?

**Answer:** No. Routing and security controls must also permit the path, and service configuration must support it.

### 3. Why plan address ranges before connecting networks?

**Answer:** Overlapping IP ranges can make routing ambiguous or prevent networks from communicating correctly.

### 4. Where would you place a database that should not accept direct internet connections?

**Answer:** In private subnets with routes and security rules designed for the application to reach it, while blocking direct public access.

## Solved coding challenge: validate non-overlapping subnet plans

This simplified Python example checks whether two IPv4 CIDR networks overlap. It does not provision any AWS resources.

~~~python
import ipaddress

ranges = [
    ipaddress.ip_network("10.20.1.0/24"),
    ipaddress.ip_network("10.20.11.0/24"),
]

for index, first in enumerate(ranges):
    for second in ranges[index + 1:]:
        print(f"{first} and {second} overlap: {first.overlaps(second)}")
~~~

**Expected output:**

~~~text
10.20.1.0/24 and 10.20.11.0/24 overlap: False
~~~

The nested loops compare each pair once. A complete planner should also verify that every subnet is inside the VPC range and that address capacity is sufficient.

## Key takeaways

A VPC is the foundation for a workload's network layout. Plan ranges, AZs, subnet roles, routes, and traffic controls before deploying compute or databases. Public reachability is a result of the whole network path, not a single setting.

## References

- [What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
