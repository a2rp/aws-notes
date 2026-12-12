# Chapter 043 - Use DynamoDB Indexes and Capacity Settings

## Why indexes exist

A DynamoDB table's primary key supports specific access patterns. A secondary index provides another key structure so an application can query data in a different way.

- A **global secondary index (GSI)** can use a different partition key and sort key from the base table.
- A **local secondary index (LSI)** uses the base table's partition key with a different sort key and must be planned when the table is created.

Indexes make additional queries possible, but they use storage and can add write work and cost. Choose the attributes and projections based on real query needs.

## Query versus scan

A **Query** looks up items by a partition key and can narrow results with a sort-key condition. A **Scan** reads across a table or index and filters results afterward. Scans can be useful for small administrative tasks, but they can become expensive and slow for large tables.

Example access patterns:

~~~text
Query member reviews by MEMBER#42
Query a book index by BOOK#17
Scan all records only for a controlled small dataset or maintenance task
~~~

Do not build a user-facing search feature around repeated full-table scans.

## Capacity modes

DynamoDB supports capacity modes including on-demand and provisioned capacity. On-demand adapts to usage without setting a fixed read and write capacity target, while provisioned mode uses configured capacity that should be monitored and adjusted. The best fit depends on predictability, traffic, scaling behavior, and current pricing.

A hot partition can still limit throughput if many requests target the same partition key. A well-distributed key design and realistic load testing help avoid uneven access.

## Index projection

An index projection determines which attributes are copied into the index. Project only attributes needed by index queries when possible. Projecting every attribute can increase index storage and write costs.

## Example: list latest book reviews

A table keyed by member may not efficiently find reviews by book. A GSI can use `bookId` as its partition key and review timestamp as its sort key. Then the application can query one book's reviews, optionally in time order.

If the application needs a field not projected into the index, it may need an additional fetch from the base table. Include only what the access pattern needs and measure the resulting behavior.

## Exercises with answers

### 1. Which index can use a different partition key from the base table?

**Answer:** A global secondary index.

### 2. Why can a full table scan be costly at scale?

**Answer:** It reads broadly across the table even if only a small number of records match the filter.

### 3. What is an index projection?

**Answer:** The set of attributes stored in the secondary index alongside its key attributes.

### 4. What is a hot partition in simple terms?

**Answer:** A partition key receives a disproportionate share of traffic, creating uneven load and possible throttling.

## Solved coding challenge: design a query index

Given an access request for all reviews of a book ordered by date, produce a simple index specification.

~~~python
def index_for_book_reviews():
    return {
        "index_name": "BookReviewsByDate",
        "partition_key": "bookId",
        "sort_key": "reviewDate",
        "projected_attributes": ["memberId", "rating", "summary"],
    }

print(index_for_book_reviews())
~~~

**Expected output:**

~~~text
{'index_name': 'BookReviewsByDate', 'partition_key': 'bookId', 'sort_key': 'reviewDate', 'projected_attributes': ['memberId', 'rating', 'summary']}
~~~

The model supports querying reviews by book and date. A production design should review write distribution, index size, projected fields, consistency behavior, and cost.

## Key takeaways

Secondary indexes add query patterns but also storage and write work. Prefer queries over broad scans, choose projections carefully, and monitor capacity, hot keys, and throttling.

## References

- [Secondary indexes in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html)
- [DynamoDB read/write capacity modes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html)
