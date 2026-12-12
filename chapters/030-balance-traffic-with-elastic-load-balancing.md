# Chapter 030 - Balance Traffic with Elastic Load Balancing

## What a load balancer does

A load balancer receives client traffic and sends it to registered targets such as EC2 instances, containers, IP addresses, or functions, depending on the load balancer type. It can distribute traffic across AZs, check target health, terminate TLS, and provide a stable entry point.

A load balancer does not fix slow application code or an unhealthy database. Monitor both the load balancer and the targets behind it.

## Common load balancer types

- **Application Load Balancer (ALB):** operates at the HTTP and HTTPS application layer. It supports rules based on host, path, headers, and other request attributes.
- **Network Load Balancer (NLB):** operates at the transport layer for TCP, TLS, UDP, and related use cases requiring high performance or network-level behavior.
- **Gateway Load Balancer (GWLB):** helps deploy and scale virtual network appliances in a traffic path.

Choose based on protocol, routing needs, target type, performance, and operational model. Verify current service capabilities for the chosen Region and target.

## Listeners and target groups

A listener checks for connection requests on a protocol and port. Listener rules can forward requests to target groups. A target group defines the destinations and health-check settings.

Example flow:

~~~text
Client HTTPS request
      |
Load balancer listener on 443
      |
Rule for /api/*
      |
API target group across AZs
~~~

If targets fail health checks, the load balancer can stop sending new traffic to them. Configure health checks to test the application's real readiness without making the check fragile.

## TLS and security

For HTTPS, a load balancer can use a certificate from the certificate service and forward traffic to targets over the configured protocol. Decide whether traffic should be encrypted between the load balancer and the target as well. Restrict target security groups so only the load balancer can reach application ports.

## Example: path-based routing

- `/api/*` forwards to an API target group.
- `/images/*` forwards to a media target group.
- Other paths forward to the website target group.

This can route different application components through one listener. Ensure each target group has appropriate health checks, scaling, and security rules.

## Exercises with answers

### 1. Which load balancer type commonly supports HTTP path-based routing?

**Answer:** Application Load Balancer.

### 2. What is a listener?

**Answer:** A configuration that checks for incoming connections on a protocol and port and applies rules to the traffic.

### 3. Why use health checks?

**Answer:** They help identify targets that should not receive new traffic because they are not healthy or ready.

### 4. Should application targets allow inbound traffic from every internet address when a public load balancer is used?

**Answer:** Usually no. Restrict target ingress to the load balancer security group or other required trusted source.

## Solved coding challenge: route a request by path

Write a small Python function that maps a URL path to a target group.

~~~python
def target_for(path):
    if path.startswith("/api/"):
        return "api-targets"
    if path.startswith("/images/"):
        return "media-targets"
    return "website-targets"

for path in ["/api/books", "/images/cover.png", "/about"]:
    print(f"{path} -> {target_for(path)}")
~~~

**Expected output:**

~~~text
/api/books -> api-targets
/images/cover.png -> media-targets
/about -> website-targets
~~~

This demonstrates path-based routing logic. Real load balancer rules have priority, conditions, default actions, and target health behavior that should be tested before launch.

## Key takeaways

Elastic Load Balancing provides managed entry points and distributes traffic across targets. Select a type based on protocol and routing requirements, configure listeners and target groups carefully, and restrict target access to trusted traffic sources.

## References

- [What is Elastic Load Balancing?](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
