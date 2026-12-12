# Chapter 019 - Control Traffic with Security Groups and Network ACLs

## Two layers of network filtering

Amazon VPC provides security groups and network access control lists (network ACLs) to control traffic. They solve related but different problems.

- A **security group** is associated with network interfaces and acts as a stateful virtual firewall. You define allowed inbound and outbound traffic. Return traffic for an allowed connection is tracked automatically.
- A **network ACL** is associated with a subnet and is stateless. It evaluates inbound and outbound rules separately. Return traffic must be allowed in the opposite direction too.

Security groups allow rules; they do not use explicit deny rules in the same way as network ACLs. Network ACL rules are numbered and evaluated in order until a matching rule is found. A subnet can use a network ACL while each interface has one or more security groups.

## Example: web and database tiers

A safe starting design for a web application might be:

- Public load balancer security group: allow HTTPS from expected clients.
- Application security group: allow the application port only from the load balancer security group.
- Database security group: allow the database port only from the application security group.
- Network ACL: provide an additional subnet-level boundary where useful.

Do not open database ports to all IPv4 addresses. “It works” is not proof that a rule is safe.

## Stateful return traffic

If a client opens a connection to a server and the security group allows it, response traffic is permitted by the stateful tracking. A network ACL is stateless, so its inbound and outbound rules must allow both directions of the conversation, including the relevant ephemeral client ports where applicable.

This distinction is a common source of confusion when a security group appears correct but a network ACL blocks a response.

## Least access examples

Instead of a broad rule like “all traffic from everywhere,” use a specific protocol, port, and trusted source. For example, a database rule can reference the application security group as its source rather than a large public address range.

Use public access only where required. Review IPv4 and IPv6 rules, because a restrictive IPv4 rule does not necessarily restrict IPv6 traffic.

## Exercises with answers

### 1. Which control is stateful: a security group or a network ACL?

**Answer:** A security group is stateful. A network ACL is stateless.

### 2. Where is a security group associated?

**Answer:** With a network interface, and therefore with the resource network interface using it.

### 3. Where is a network ACL associated?

**Answer:** With a subnet.

### 4. Why should a database port not be open to every address?

**Answer:** It unnecessarily exposes the database connection surface. Restrict access to the application components that require it.

### 5. A security group allows a request, but a network ACL blocks the response. What may happen?

**Answer:** The connection can still fail because the network ACL is stateless and must allow traffic in both directions.

## Solved coding challenge: review risky ingress rules

Write a small Python checker for a simplified rule list. It flags any inbound rule open to every IPv4 address. It does not evaluate IPv6 or protocol-specific risks.

~~~python
rules = [
    {"port": 443, "source": "0.0.0.0/0"},
    {"port": 22, "source": "203.0.113.10/32"},
]

for rule in rules:
    if rule["source"] == "0.0.0.0/0":
        print(f"Review public ingress on port {rule['port']}")
~~~

**Expected output:**

~~~text
Review public ingress on port 443
~~~

The result is a review prompt, not proof that the rule is wrong. A public HTTPS listener may be intentional. A complete checker should parse CIDRs, inspect IPv6 ranges, identify protocols, and compare rules with the workload's requirements.

## Key takeaways

Security groups filter at the network-interface level and track connection state. Network ACLs filter at subnet level and are stateless. Use narrow rules, restrict sources, consider IPv6, and verify both directions of a network path.

## References

- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
