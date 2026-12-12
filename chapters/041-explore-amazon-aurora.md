# Chapter 041 - Explore Amazon Aurora

## What Aurora is

Amazon Aurora is a relational database engine available through Amazon RDS. It is compatible with selected MySQL and PostgreSQL versions while using an AWS-designed distributed storage architecture. Compatibility does not mean that every feature, extension, query, or behavior is identical to the community engine.

Aurora separates the database compute layer from its distributed storage layer. A cluster has a writer and can have readers. The service manages many storage and replication tasks, while the application still owns schema design, query behavior, identity, network access, and recovery requirements.

## Aurora cluster concepts

- **Cluster:** the database storage and configuration boundary.
- **Writer instance:** handles write operations and can also serve reads.
- **Reader instances:** can serve read traffic and may support failover roles, depending on configuration.
- **Cluster endpoint:** generally directs connections to the current writer.
- **Reader endpoint:** distributes connections among reader instances where configured.

Applications should connect using the appropriate endpoint and handle connection resets during failover. Do not hard-code an instance IP address.

## Aurora and standard RDS choices

Aurora can be a strong fit when its compatibility, scaling, availability, and operational model match the workload. A standard RDS engine may be simpler or more cost-effective for other applications. Compare requirements and current pricing rather than assuming Aurora is always faster or cheaper.

Some Aurora capacity options can adjust compute based on demand, but they still have minimums, limits, and costs. Validate scaling behavior, connection capacity, and cold-start characteristics for your workload.

## Example: read scaling

An online catalog has frequent reads and occasional writes. A writer receives updates, while reader instances can serve eligible read-only queries. The application may route queries to the correct endpoint. Replication and consistency behavior must be understood so a user does not read stale data when the workflow requires the latest write.

## Exercises with answers

### 1. Is Aurora a relational database service or an object store?

**Answer:** It is a relational database engine provided through Amazon RDS.

### 2. What is a cluster endpoint used for?

**Answer:** It provides a connection name for the current writer endpoint behavior, so applications do not need to track a writer instance's IP address.

### 3. Does MySQL compatibility guarantee every MySQL feature behaves exactly the same in Aurora?

**Answer:** No. Check engine-specific compatibility, extensions, versions, and behavior.

### 4. Why should an application handle reconnects after database failover?

**Answer:** Existing connections can be interrupted while the writer role changes. The application must reconnect safely and avoid duplicating non-idempotent operations.

## Solved coding challenge: route reads and writes

Write a simple helper that chooses a configured database endpoint based on operation type.

~~~python
endpoints = {
    "writer": "cluster-writer.example.internal",
    "reader": "cluster-reader.example.internal",
}

def endpoint_for(operation):
    if operation == "write":
        return endpoints["writer"]
    if operation == "read":
        return endpoints["reader"]
    raise ValueError("operation must be read or write")

print(endpoint_for("write"))
print(endpoint_for("read"))
~~~

**Expected output:**

~~~text
cluster-writer.example.internal
cluster-reader.example.internal
~~~

This example routes based on intent. A production application also considers transaction consistency, read-after-write requirements, failover, connection pooling, and endpoint health.

## Key takeaways

Aurora is an RDS relational engine with cluster and endpoint concepts. Evaluate its compatibility and capacity model against workload needs, understand read consistency, and make the application resilient to failover and reconnection.

## References

- [Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Welcome.html)
- [Aurora concepts](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
