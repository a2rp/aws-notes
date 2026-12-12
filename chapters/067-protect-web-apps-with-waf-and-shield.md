# Chapter 067 - Protect Web Apps with WAF and Shield

## What you will learn

This chapter introduces two AWS services that help protect internet-facing applications: AWS WAF and AWS Shield. You will learn what each one is meant to do, where rules fit, and how to practice safely.

## Why web protection matters

A public website receives requests from people, browsers, mobile apps, automated crawlers, and sometimes hostile sources. A web application firewall can inspect web requests and allow, block, or count requests based on rules. Network-level protections help reduce the impact of certain denial-of-service events.

No single service prevents every attack. Application code, identity permissions, network configuration, monitoring, backups, and an incident plan remain important.

## AWS WAF

AWS WAF is a web application firewall. You create a web access control list, often called a web ACL, and associate it with a supported resource such as an Application Load Balancer, Amazon CloudFront distribution, Amazon API Gateway API, or other supported entry point.

A web ACL contains rules. A rule can inspect parts of a request, such as a URI path, headers, query string, or source IP address, and apply an action:

- **Allow**: let the request continue.
- **Block**: stop the request at the firewall.
- **Count**: record a match without blocking, useful while evaluating a new rule.
- **Challenge or CAPTCHA**: require an additional browser interaction when appropriate and supported.

Rules can be grouped into rule groups. AWS managed rule groups provide maintained rule sets for common patterns. Review their behavior and test them, because a legitimate request can sometimes match a rule.

### Example: protect an admin path

Suppose an application has an `/admin` path. A team might use identity authentication and an additional WAF rule to restrict access based on the team's design. The WAF rule is an extra layer; it does not replace application authorization. Hiding a URL is not an access control.

### Example: begin in count mode

A team wants to evaluate a rule that blocks suspicious query patterns. It first sets the rule to Count, checks sampled requests and metrics, and looks for false positives. Once behavior is understood, the team can choose whether to enable blocking and monitor the result.

## AWS Shield

AWS Shield helps protect AWS applications from distributed denial-of-service events. Shield Standard protection is included for AWS customers and helps protect supported resources against common network and transport layer DDoS events. AWS Shield Advanced is a paid service with additional protections and response capabilities for eligible use cases.

DDoS attacks try to exhaust a resource by sending large volumes of traffic or specially formed requests. Traffic distribution and application design matter too. Caching, resilient architecture, scaling limits, and a tested response process can reduce impact.

AWS WAF and Shield are related but different:

- WAF evaluates web requests using rules at supported application entry points.
- Shield focuses on DDoS protection for supported resources.
- A secure application often uses both alongside good application and network design.

## A practical rule design process

1. Identify the specific resource and traffic you need to protect.
2. Understand normal requests, including partners, mobile clients, and health checks.
3. Start with a narrow rule and Count mode when uncertain.
4. Inspect metrics and sampled requests to detect false positives.
5. Document why the rule exists and who owns it.
6. Change to Block only after testing and approval.
7. Monitor after deployment and keep a rollback plan.

Avoid overly broad IP blocks. Shared networks, mobile providers, and office gateways can cause many legitimate users to share an address.

## Example rule plan

For a public catalog API, a simple defensive plan could include:

- Allow expected methods such as GET and POST only where the API requires them.
- Limit request sizes according to application needs.
- Apply managed rules in Count mode during an observation period.
- Use rate-based controls for abusive request patterns, tuned to normal traffic.
- Keep authentication and authorization in the API itself.
- Alert on sudden changes in blocked or counted requests.

These are design examples. Exact rule settings depend on the application and supported service configuration.

## Exercises

### Exercise 1: choose the service

**Question:** Which service evaluates HTTP requests against rules that can allow, block, or count them?

**Answer:** AWS WAF.

### Exercise 2: understand Count mode

**Question:** A new rule is uncertain and could block real customers. Which action helps observe matches before blocking?

**Answer:** Count mode. Review its metrics and sampled requests, refine the rule, and move to Block only after testing.

### Exercise 3: WAF or Shield

**Question:** A team needs protection against common DDoS events targeting a supported AWS resource. Which service is designed for DDoS protection?

**Answer:** AWS Shield. WAF can add request filtering, but it serves a different role.

### Exercise 4: find the design weakness

**Question:** A developer says, "Our admin page is safe because we changed its URL to a secret name." Is this enough?

**Answer:** No. An obscure path is not authorization. Protect the route with authentication and access checks. WAF can provide another layer but must not replace application controls.

## Solved coding challenge: classify a small set of requests

This local Python example demonstrates a simple allow-list for methods and paths. It is not a WAF replacement and does not inspect real network traffic.

```python
requests = [
    {"method": "GET", "path": "/catalog"},
    {"method": "DELETE", "path": "/catalog/7"},
    {"method": "GET", "path": "/admin"},
]

allowed_methods = {"GET", "POST"}
blocked_paths = {"/admin"}

for request in requests:
    allowed = (
        request["method"] in allowed_methods
        and request["path"] not in blocked_paths
    )
    action = "ALLOW" if allowed else "REVIEW OR BLOCK"
    print(f"{action}: {request['method']} {request['path']}")
```

**Output:**

```text
ALLOW: GET /catalog
REVIEW OR BLOCK: DELETE /catalog/7
REVIEW OR BLOCK: GET /admin
```

The example checks the method and exact path. Real firewall policies need careful path matching, authentication, authorization, safe logging, and testing for false positives.

## Key takeaways

- AWS WAF inspects web requests using rules and actions.
- Count mode helps evaluate rules before blocking.
- AWS Shield is designed to help protect supported resources from DDoS events.
- Use layered protection, and keep authentication and authorization in the application.
- Test changes and watch for false positives after deployment.

## References

- [What is AWS WAF?](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [AWS Shield Advanced overview](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-overview.html)
