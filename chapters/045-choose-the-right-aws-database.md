# Chapter 045 - Choose the Right AWS Database

## Begin with the data model and access pattern

A database choice should follow the data and the questions an application must answer. Before selecting a product, list entities, relationships, query patterns, consistency needs, traffic, recovery goals, and team skills.

Avoid choosing a database only because it is popular. Moving data between database models can require application and schema changes.

## Common AWS database categories

| Data need | Possible starting point | Example workload |
| --- | --- | --- |
| Relational tables, transactions, joins | Amazon RDS or Aurora | Orders, payments, inventory |
| Key-value or document items with known query patterns | DynamoDB | User settings, session metadata, event state |
| Flexible JSON-like documents and MongoDB-compatible APIs | DocumentDB | Document-oriented catalog or profile data |
| Graph relationships and traversals | Neptune | Social connections or recommendation relationships |
| Time-stamped measurements | Timestream or another suitable time-series design | Device telemetry and operational measurements |
| Analytical warehouse queries over large datasets | Redshift | Business reporting and analytics |
| Low-latency temporary cache | ElastiCache | Frequently read product details |
| Shared file access | EFS or FSx, though these are storage services rather than databases | Shared application files |

This list is a learning map, not a complete service catalog. Features, names, Regions, and engine choices evolve.

## Transactions and relational modeling

Relational databases are a natural fit when data has structured relationships and the application needs transactions and joins. Normalize data to reduce duplication, then use indexes for query performance. RDS and Aurora provide managed relational options with different engine and scaling characteristics.

## Purpose-built NoSQL patterns

DynamoDB suits key-value and document access patterns where the data model is designed around queries. DocumentDB supports MongoDB-compatible workloads, but compatibility should be checked for specific features and versions. Neptune supports graph-shaped relationships. Time-series services optimize for timestamped measurements and retention patterns.

NoSQL does not mean “no schema” or “no planning.” It often means the application has more responsibility for modeling access patterns and consistency behavior.

## Analytics versus transactions

A transaction database handles application operations such as placing an order. An analytical warehouse is designed for large-scale reporting and aggregations. Moving data from application databases into an analytics platform helps protect transactional workloads from expensive reporting queries.

## Example: online bookstore

- Orders and payments need relational transactions.
- Shopping cart state could use a key-value model if access patterns are well understood.
- Product images belong in object storage, not a database table as large binary data by default.
- Search and recommendation may use specialized search or graph patterns.
- Sales trends can be analyzed in a warehouse from curated data.
- Frequently read product summaries may be cached.

A real system can combine services, but each additional database adds operational, security, data movement, and cost complexity.

## Exercises with answers

### 1. Which database model is a natural fit for structured orders requiring transactional updates and joins?

**Answer:** A relational database such as RDS or Aurora.

### 2. Which model fits traversing many relationships, such as “friends of friends”?

**Answer:** A graph database such as Neptune.

### 3. Should a reporting query over years of sales data run against the transactional database by default?

**Answer:** Not necessarily. A warehouse or analytics design can isolate large reporting work from operational transactions.

### 4. Does a document database mean that data design is unnecessary?

**Answer:** No. Applications still need to decide document shape, indexes, access patterns, consistency, and data lifecycle.

## Solved coding challenge: recommend a database model

Write a small rule-based helper for four workload descriptions.

~~~python
def database_model(need):
    models = {
        "transactional_orders": "relational",
        "known_key_lookup": "key-value or document",
        "relationship_traversal": "graph",
        "large_historical_reports": "analytical warehouse",
    }
    return models.get(need, "collect access patterns and constraints")

print(database_model("transactional_orders"))
print(database_model("relationship_traversal"))
~~~

**Expected output:**

~~~text
relational
graph
~~~

The mapping suggests a data model, not a specific final product. A real choice should compare latency, throughput, consistency, size, skills, availability, recovery, and cost.

## Key takeaways

Choose a database from the data model and access patterns. Relational, key-value, document, graph, time-series, analytical, and cache systems solve different problems. Combining databases can be useful, but each one adds design and operational work.

## References

- [AWS purpose-built databases](https://aws.amazon.com/products/databases/)
- [AWS Database Blog](https://aws.amazon.com/blogs/database/)
