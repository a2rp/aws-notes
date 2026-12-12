# Chapter 017 - Configure Route Tables

## What a route table does

A route table contains rules that determine where network traffic goes. Each route has a destination range and a target. When a subnet sends traffic, the router selects the most specific matching route. This is called longest-prefix matching.

A VPC route table includes a local route for communication within the VPC. Additional routes can direct traffic to an internet gateway, NAT gateway, virtual private gateway, transit gateway, VPC endpoint, or another supported target.

## Main route table and custom tables

A VPC has a main route table. A subnet uses the main table unless it is explicitly associated with another route table. You can create separate route tables for different subnet roles, such as public, application-private, and isolated database subnets.

Keep the layout understandable. If a route table is changed, every associated subnet may be affected. Review associations before editing a route.

## Example: public and private routes

A simplified public route table:

~~~text
Destination       Target
10.40.0.0/16      local
0.0.0.0/0         internet gateway
~~~

A private route table that sends selected IPv4 internet-bound traffic through NAT:

~~~text
Destination       Target
10.40.0.0/16      local
0.0.0.0/0         NAT gateway
~~~

An isolated database subnet might have only the local route and specific required endpoints. Whether that is sufficient depends on the database and application design.

## Longest-prefix matching example

Assume a route table has:

~~~text
10.0.0.0/16       local
10.0.8.0/24       transit gateway
0.0.0.0/0         NAT gateway
~~~

Traffic for `10.0.8.25` matches both the `/16` and `/24` routes. The `/24` route is more specific, so it is selected. Traffic for `10.0.9.25` matches the `/16` local route. Traffic for a public address such as `198.51.100.20` matches the default route.

## Route safety

A route changes connectivity. Before editing:

1. Record the current route table and subnet associations.
2. Identify the source and destination of the traffic.
3. Confirm the target exists and is attached correctly.
4. Review security groups and network ACLs as separate controls.
5. Apply the change in a test environment if possible.
6. Verify the path and prepare a rollback.

A route to an internet gateway does not automatically make every resource public. A route to NAT generally allows initiated outbound connections, but does not create an inbound path to private instances.

## Exercises with answers

### 1. What is the VPC local route used for?

**Answer:** It enables routing between resources using addresses inside the VPC's local CIDR ranges.

### 2. Which route wins for `10.0.8.25`: `10.0.0.0/16` or `10.0.8.0/24`?

**Answer:** `10.0.8.0/24`, because it is the more specific matching route.

### 3. Does a route to an internet gateway alone make an instance reachable from the internet?

**Answer:** No. Address assignment, security groups, network ACLs, and the application must also permit the intended communication.

### 4. Why inspect subnet associations before changing a route table?

**Answer:** The table may affect multiple subnets. A change could break connectivity for every associated subnet.

## Solved coding challenge: choose the most specific route

This small Python example chooses the most specific matching route for an IPv4 address.

~~~python
import ipaddress

routes = [
    ("10.0.0.0/16", "local"),
    ("10.0.8.0/24", "transit gateway"),
    ("0.0.0.0/0", "NAT gateway"),
]

def next_hop(address):
    ip = ipaddress.ip_address(address)
    matches = [
        (ipaddress.ip_network(cidr), target)
        for cidr, target in routes
        if ip in ipaddress.ip_network(cidr)
    ]
    return max(matches, key=lambda item: item[0].prefixlen)[1]

print(next_hop("10.0.8.25"))
print(next_hop("198.51.100.20"))
~~~

**Expected output:**

~~~text
transit gateway
NAT gateway
~~~

The function collects matching CIDRs and chooses the one with the largest prefix length. Real route selection has additional details, including route state and target availability.

## Key takeaways

Route tables decide where traffic is sent. Subnet associations determine which table is used, and the most specific matching destination is selected. Treat route edits as connectivity changes and verify the full path.

## References

- [Configure route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [Manage subnet route tables](https://docs.aws.amazon.com/vpc/latest/userguide/WorkWithRouteTables.html)
