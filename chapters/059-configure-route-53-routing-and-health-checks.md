# Chapter 059 - Configure Route 53 Routing and Health Checks

## DNS routing policies

Route 53 routing policies decide which DNS answer to return for a query. Common policies include:

- **Simple:** return a basic record response.
- **Weighted:** distribute responses among records according to configured weights.
- **Latency-based:** direct users toward a Region with lower measured network latency.
- **Failover:** return a primary or secondary destination based on health status.
- **Geolocation or geoproximity:** route based on user location or configured geographic proximity.
- **Multivalue answer:** return multiple healthy values for a query.

DNS routing is not a precise per-request load balancer. Resolver caching, client behavior, and TTL affect how often a new answer is requested.

## Health checks

A health check can test an endpoint or evaluate another health signal. A failover record can use health status to decide whether to return a primary destination. Choose a check path that represents application readiness and does not fail during normal brief work.

A green health check does not prove that the entire application works. The database, authentication provider, queue, and dependent services may still be unavailable. Test user journeys and dependencies separately.

## Example: weighted rollout

A team deploys a new site version and wants to send a small share of DNS queries to it:

~~~text
Stable version: weight 95
New version:    weight 5
~~~

The team monitors errors and latency before increasing the new version's weight. Due to caching, actual live requests may not match the configured percentages exactly.

## Example: regional failover

A primary endpoint runs in one Region and a recovery endpoint runs in another. A health check can influence DNS failover. Before relying on it, confirm that the recovery environment has current data, sufficient capacity, required secrets, valid certificates, and the necessary service dependencies.

## Exercises with answers

### 1. Which routing policy can send an approximate share of DNS queries to multiple endpoints?

**Answer:** Weighted routing.

### 2. Does a weight of 5 guarantee exactly five percent of application requests reach the new version?

**Answer:** No. DNS caching and client behavior mean configured weights are approximate for live requests.

### 3. What should be ready before using DNS failover?

**Answer:** The backup must have current enough data, sufficient capacity, valid configuration, and tested dependencies.

### 4. Does a healthy endpoint check prove a complete user journey succeeds?

**Answer:** No. It checks only the configured signal. Test the full application and dependencies separately.

## Solved coding challenge: normalize weighted records

Write a function that converts arbitrary positive weights into percentages for display.

~~~python
def percentages(weights):
    if not weights or any(weight < 0 for weight in weights):
        raise ValueError("Weights must be non-empty and non-negative")
    total = sum(weights)
    if total == 0:
        raise ValueError("At least one weight must be positive")
    return [round(weight * 100 / total, 1) for weight in weights]

print(percentages([95, 5]))
~~~

**Expected output:**

~~~text
[95.0, 5.0]
~~~

The calculation normalizes weights to a percentage. This describes DNS response weighting, not an exact guarantee of user traffic distribution.

## Key takeaways

Route 53 policies shape DNS answers using weights, latency, location, or health. DNS caching makes traffic splits approximate, and failover only helps when the recovery application and its data are ready.

## References

- [Amazon Route 53 routing policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
- [Amazon Route 53 health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks.html)
