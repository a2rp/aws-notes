# Chapter 021 - Resolve Names with Route 53 and DNS

## DNS turns names into destinations

The Domain Name System (DNS) helps clients find services by human-readable names. A browser asks a resolver for a name such as `books.example.test`, and DNS returns records that help it connect to the destination.

Amazon Route 53 is AWS's DNS and domain-routing service. It can host DNS records and support health checks and routing policies. DNS answers are cached according to their time to live (TTL), so changes may take time to be observed everywhere.

## Common record types

- **A:** maps a name to an IPv4 address.
- **AAAA:** maps a name to an IPv6 address.
- **CNAME:** points one DNS name to another DNS name. A CNAME generally cannot be used at the zone apex.
- **TXT:** stores text values, often used for ownership or email configuration checks.
- **MX:** identifies mail servers for a domain.
- **Alias records:** Route 53 feature that can point to selected AWS resources and can be used in cases such as a zone apex where a CNAME is not suitable.

Choose the record type based on the destination and requirements. DNS names and records do not grant application access; the destination still needs correct network and security settings.

## Hosted zones and name servers

A hosted zone contains DNS records for a domain or subdomain. A public hosted zone serves public DNS queries when the domain's registrar points to the zone's name servers. A private hosted zone serves names to associated VPCs. A private zone does not automatically become available to every connected network; resolver and network configuration matter.

## Routing policies

Route 53 supports multiple routing approaches, such as simple, weighted, latency-based, failover, and geolocation routing. These policies help direct DNS answers based on a design. They are not a substitute for application health or data consistency.

Example weighted traffic split:

~~~text
books.example.test -> endpoint A, weight 90
books.example.test -> endpoint B, weight 10
~~~

This can send an approximate share of DNS queries toward each endpoint. Client-side DNS caching means it does not guarantee an exact percentage of live requests.

## Health checks and failover

A health check can evaluate an endpoint or other health signal. A failover record can return a primary destination when healthy and a secondary destination when the health check reports a problem. Test the full recovery path, including whether the secondary system has current data and sufficient capacity.

## Exercises with answers

### 1. What does DNS do for a client?

**Answer:** It resolves a name to records that help the client locate a destination.

### 2. Which record type maps a name to an IPv6 address?

**Answer:** AAAA.

### 3. Why can a DNS change take time to appear everywhere?

**Answer:** Resolvers and clients cache DNS answers for their TTL and may keep using a cached value until it expires.

### 4. Does DNS failover guarantee that the backup application is ready?

**Answer:** No. The backup must be healthy, have needed data, and have enough capacity. DNS only changes which destination is returned to clients.

## Solved coding challenge: choose a DNS record type

Write a small Python helper that recommends a record type for common needs.

~~~python
def record_for(target):
    choices = {
        "ipv4": "A",
        "ipv6": "AAAA",
        "another_name": "CNAME",
        "verification_text": "TXT",
    }
    return choices.get(target, "check the DNS requirement")

for target in ["ipv4", "ipv6", "another_name", "verification_text"]:
    print(f"{target}: {record_for(target)}")
~~~

**Expected output:**

~~~text
ipv4: A
ipv6: AAAA
another_name: CNAME
verification_text: TXT
~~~

The function maps simple needs to record types. It does not decide whether a record is allowed at a particular name or whether a Route 53 alias is more suitable.

## Key takeaways

DNS maps names to destinations, and Route 53 can host zones and route queries. TTL caching affects how quickly changes are seen. Health checks and failover records help with traffic direction but do not make the backup workload ready on their own.

## References

- [Amazon Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Amazon Route 53 Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html)
