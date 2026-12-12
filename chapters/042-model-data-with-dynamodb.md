# Chapter 042 - Model Data with DynamoDB

## What DynamoDB is

Amazon DynamoDB is a managed NoSQL database that stores items in tables. An item is a collection of attributes. Tables do not require every item to have identical attributes, but the primary key design is essential for how data is stored and retrieved.

DynamoDB is designed for predictable, low-latency access at scale. It works best when you know the application's access patterns before choosing keys. It is not a relational database with arbitrary joins and ad hoc SQL queries.

## Partition key and sort key

A table's primary key can be:

- **Partition key only:** uniquely identifies each item.
- **Partition key plus sort key:** allows multiple related items for one partition key, ordered or uniquely identified by the sort key.

Example table for a club:

~~~text
Partition key: MEMBER#42
Sort key:      PROFILE
Sort key:      REVIEW#2026-12-09#BOOK#17
Sort key:      REVIEW#2026-12-10#BOOK#22
~~~

A query can retrieve related items for one partition key and optionally constrain the sort key. A scan reads broadly and may be less efficient for large tables.

## Design from access patterns

Write down exact questions the application must answer:

- Get one member profile by member ID.
- List recent reviews by member.
- Find reviews for a book.

Then choose keys and indexes that support those operations. A global secondary index (GSI) provides an alternate key structure for additional query patterns, but it adds storage and write considerations. Indexes should be designed, not added without understanding their effect.

## Example: club review item

~~~json
{
  "PK": "MEMBER#42",
  "SK": "REVIEW#2026-12-09#BOOK#17",
  "bookId": "17",
  "rating": 5,
  "comment": "A thoughtful story"
}
~~~

This item can be grouped with other records for the same member. A separate index may be needed to find all reviews for a book. The key design should reflect actual query needs.

## Capacity and consistency basics

DynamoDB offers capacity and billing modes with different behavior and cost models. On-demand capacity can be easier for variable workloads, while provisioned capacity can fit predictable demand when monitored and managed. Review current pricing and table configuration.

Strongly consistent and eventually consistent reads have different behavior and availability across operations and indexes. Design the application for the consistency it requires; do not assume every query immediately sees every write.

## Exercises with answers

### 1. What does the partition key help determine?

**Answer:** It identifies and distributes items and is a required part of the table's primary key.

### 2. When is a composite primary key useful?

**Answer:** When multiple related items share a partition key and need distinct sort keys, such as a member profile and that member's reviews.

### 3. Why should access patterns be identified before choosing keys?

**Answer:** DynamoDB query efficiency depends on the key and index design. A poor key may force broad scans or fail to support necessary queries.

### 4. Does a GSI come with no storage or write impact?

**Answer:** No. Indexes consume storage and can affect write capacity and cost.

## Solved coding challenge: generate composite keys

Create a helper that builds partition and sort keys for a book review.

~~~python
def review_keys(member_id, date, book_id):
    partition_key = f"MEMBER#{member_id}"
    sort_key = f"REVIEW#{date}#BOOK#{book_id}"
    return partition_key, sort_key

print(review_keys("42", "2026-12-09", "17"))
~~~

**Expected output:**

~~~text
('MEMBER#42', 'REVIEW#2026-12-09#BOOK#17')
~~~

The function creates predictable keys that can be queried together by member. A complete model must also define uniqueness, index requirements, item size, write patterns, and how to handle updates.

## Key takeaways

DynamoDB data modeling starts with access patterns. Choose partition and sort keys that support those queries, add indexes deliberately, and understand capacity, consistency, and cost behavior.

## References

- [Introduction to Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [DynamoDB core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)
