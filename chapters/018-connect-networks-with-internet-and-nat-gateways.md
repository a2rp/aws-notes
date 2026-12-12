# Chapter 018 - Connect Networks with Internet and NAT Gateways

## Internet gateway

An internet gateway (IGW) is a VPC component that supports communication between a VPC and the internet when routes and addresses allow it. The gateway must be attached to the VPC. A public subnet route table commonly has a default route to the IGW.

For an IPv4 instance to communicate directly with the internet, it generally needs a public IPv4 address or an appropriate public address mapping, a route to the IGW, and security rules that allow the traffic. Every part of the path matters.

## NAT gateway

A NAT gateway allows resources in private subnets to initiate certain outbound IPv4 connections without accepting unsolicited inbound internet connections through that path. It is normally placed in a public subnet, uses an address suitable for internet routing, and has a route to an IGW. Private subnet route tables send internet-bound traffic to the NAT gateway.

NAT gateways are managed services and can incur hourly and data-processing charges. They do not make private instances directly accessible from the internet. Plan availability and cost, including whether one per AZ is appropriate for the workload.

## IPv6 egress

IPv6 networking uses different routing behavior. An egress-only internet gateway can allow outbound IPv6 connections while blocking internet-initiated connections. Do not assume IPv4 and IPv6 routes behave identically. Review both address families and security rules.

## Example: request paths

~~~text
Public user -> IGW -> public load balancer
                           |
                           v
                    private application
                           |
                      private database

Private application -> NAT gateway -> IGW -> public update service
~~~

The load balancer may be public, while application and database components remain on private paths. Security groups should allow the application port from the load balancer and the database port from the application only.

## Example: a private subnet route

~~~text
Destination       Target
10.40.0.0/16      local
0.0.0.0/0         NAT gateway in public subnet
~~~

This route lets matching outbound IPv4 traffic use the NAT gateway. It does not by itself permit the traffic in a security group or guarantee a working return path. The NAT gateway's subnet also needs a valid route to the IGW.

## Common mistakes

- Adding an IGW route but forgetting a public address assignment.
- Placing a NAT gateway in a private subnet without the needed public route.
- Assuming NAT provides inbound access to private instances.
- Ignoring NAT gateway charges and data processing.
- Configuring IPv4 while forgetting that a workload also has IPv6 addresses and routes.

## Exercises with answers

### 1. What is the main use of an internet gateway?

**Answer:** It provides a VPC connection to the internet when routing, addressing, and traffic controls permit communication.

### 2. Can an internet host start a new connection to a private instance through a NAT gateway?

**Answer:** Not through the NAT gateway's normal outbound translation path. The private instance initiates the connection, and return traffic is allowed for that flow.

### 3. What route does a typical private IPv4 subnet use for outbound internet traffic through NAT?

**Answer:** A default route such as `0.0.0.0/0` targeting the NAT gateway, with the NAT gateway's subnet routed to an IGW.

### 4. Why check IPv6 separately?

**Answer:** IPv6 has different address and gateway behavior. An IPv4 NAT design does not automatically control IPv6 paths.

## Solved coding challenge: trace a simple network path

Write a Python function that checks whether the components required for a public IPv4 path are present.

~~~python
def public_path(route_to_igw, public_address, inbound_rule):
    return route_to_igw and public_address and inbound_rule

cases = [
    (True, True, True),
    (True, False, True),
]

for case in cases:
    print("reachable path configured" if public_path(*case) else "path incomplete")
~~~

**Expected output:**

~~~text
reachable path configured
path incomplete
~~~

This boolean example highlights that all three conditions matter in the simplified model. A real network review must also check routes, return paths, network ACLs, listener configuration, host firewall, and application health.

## Key takeaways

An IGW supports VPC internet connectivity. A NAT gateway gives private IPv4 workloads a controlled outbound path. Neither component replaces route planning, address configuration, security rules, monitoring, or cost review.

## References

- [Internet gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
