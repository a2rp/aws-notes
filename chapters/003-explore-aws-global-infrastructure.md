# Chapter 003 - Explore AWS Global Infrastructure

## The hierarchy: Regions, Availability Zones, and edge locations

AWS services run in a physical global infrastructure. You choose locations for many resources, so it helps to understand the basic map.

- A **Region** is a separate geographic area where AWS operates infrastructure. Region names use codes such as `us-east-1` or `eu-west-1`.
- An **Availability Zone (AZ)** is an isolated location inside a Region. It consists of one or more data centers with independent infrastructure. AZs in one Region are connected with high-bandwidth, low-latency networking.
- **Edge locations** are sites used by services such as content delivery to bring content closer to users. They are not the same thing as a Region or an AZ.

A Region can contain multiple AZs. A multi-AZ design can continue serving traffic if one AZ has a problem, provided the application and its data are designed to fail over too. Simply creating resources in two AZs does not automatically make an application highly available.

## Choosing a Region

Consider these questions:

1. **User latency:** Which Region is reasonably close to the people using the application?
2. **Data location:** Are there legal, contractual, or organizational rules about where data may be stored?
3. **Service availability:** Does the Region offer the services and features the design needs?
4. **Resilience:** Would the workload need a second Region for disaster recovery?
5. **Cost:** Do service rates, data transfer, or support needs differ for the chosen locations?
6. **Operations:** Can the team monitor, support, and recover the workload there?

Do not choose only by looking at a map. Confirm service availability and current requirements for the exact Region and account.

## Region and AZ identifiers

Region code: `ap-south-1`

This code identifies a Region. An AZ name visible in an account may look like `ap-south-1a`. AZ names are mapped identifiers, and the letter is not a reliable way to compare the same physical AZ across different accounts. AWS also provides AZ IDs, which identify the same physical AZ consistently across accounts. When a design needs cross-account AZ alignment, use AZ IDs rather than assuming that two accounts' `...a` names mean the same location.

## Example: put a web application across AZs

Suppose a small online store has:

- Two application servers in separate AZs in one Region
- A load balancer that sends requests to healthy servers
- A database configured for the required availability pattern
- Monitoring that alerts the team if requests fail

If one server fails, the load balancer can direct traffic to the healthy server. If an entire AZ has an issue, the design may keep serving users from the other AZ. The database, session storage, DNS, and application dependencies must also support the intended recovery behavior.

A drawing can make the design easier to review:

~~~text
Readers
   |
Regional entry point
   |------------------|
 AZ A                AZ B
 App server          App server
   |                    |
   +------ shared or replicated data ------+
~~~

The diagram is conceptual. The exact AWS services and data replication behavior depend on the workload.

## Example: use edge delivery for static content

A site has images and style files used around the world. An origin stores the source files in a Region. A content delivery service can cache copies at edge locations, reducing the distance many users travel to retrieve common files. Dynamic requests and private data need separate design decisions; caching everything without checking authorization can expose content.

## Regional versus global design

Some resources are regional: their data and configuration belong to a selected Region. Some services have global control planes or global reach. Always check the service's scope. A console page can show resources from one selected Region and hide resources in another, which may make a resource appear missing when the console is simply looking elsewhere.

## Exercises with answers

### 1. Explain the difference between a Region and an Availability Zone.

**Answer:** A Region is a geographic area. An AZ is an isolated infrastructure location within that Region. A Region typically contains multiple AZs.

### 2. A site has two application servers, both in one AZ. Is it protected from an AZ outage?

**Answer:** No. Both servers depend on the same AZ. To improve AZ resilience, the architecture needs capacity in another AZ and the traffic, data, and dependencies must support failover.

### 3. What should a team check before selecting a Region?

**Answer:** User latency, data residency obligations, service availability, cost, resilience needs, and operational support capability.

### 4. Why can AZ names ending in the same letter be misleading across accounts?

**Answer:** AZ names can be mapped differently per account. AZ IDs provide a consistent identifier for the same physical AZ across accounts.

### 5. Why might a resource seem missing in the console?

**Answer:** The console may be set to a different Region from the one where the resource was created, or the service may have a different scope.

## Solved coding challenge: validate a Region code format

Write a simple checker for a beginner exercise. It accepts a code such as `us-east-1` and verifies the general pattern: lowercase letters, a hyphen, lowercase letters, another hyphen, and a number. This checks shape only. It does not prove that the Region exists or is enabled.

~~~python
import re

region = "us-east-1"
pattern = r"^[a-z]+-[a-z]+-\d+$"

if re.fullmatch(pattern, region):
    print("Region code has the expected shape")
else:
    print("Check the Region code format")
~~~

**Output:**

~~~text
Region code has the expected shape
~~~

The regular expression checks a text pattern. A real application should use an up-to-date source of supported Regions rather than relying only on a format check.

## Key takeaways

Regions are geographic areas, AZs are isolated locations within a Region, and edge locations bring selected services closer to users. Choose locations based on user experience, data rules, service availability, resilience, cost, and operations. Multi-AZ resilience must include the full request path and its dependencies.


## Further reading

- [Official documentation](https://docs.aws.amazon.com/) - consult the primary documentation for this chapter topic and current details.
