# Chapter 044 - Cache Data with ElastiCache

## What a cache does

A cache keeps frequently used data in fast memory so an application can avoid repeating expensive work, such as a database query. A cache can improve response time and reduce database load, but it is usually not the source of truth. Cached data may expire, be evicted, or disappear during maintenance or failure.

Amazon ElastiCache provides managed in-memory cache engines including Valkey, Redis OSS, and Memcached. Engine features, versions, and deployment choices vary. Choose based on data structures, scaling, persistence needs, client compatibility, and current service support.

## Cache-aside pattern

In the cache-aside pattern:

1. The application checks the cache for a key.
2. If the value exists, return it.
3. If it is missing, read from the database.
4. Store the result in the cache with an expiration time.
5. Return the result.

Example pseudocode:

~~~text
value = cache.get("book:17")
if value is missing:
    value = database.read_book(17)
    cache.set("book:17", value, ttl=300 seconds)
return value
~~~

A time to live (TTL) limits how long an item remains in the cache. Choose a TTL based on freshness needs, not only performance.

## Cache invalidation and stale values

When data changes, the application may update or delete the cached value. If it forgets, users can see stale data until the TTL expires. Use clear ownership of cache updates, and design for cache misses because every cached item can disappear.

A sudden expiry of many keys can send a surge of requests to the database. Use staggered TTLs, request coalescing, or other protective patterns when appropriate. Monitor cache hit rate, evictions, memory, connections, and database load.

## Network and security

Place a cache in private network paths. Permit cache traffic only from application security groups. Use authentication and encryption features supported by the chosen engine and deployment. Do not put confidential data in a cache unless the access and retention controls are understood.

## Example: cache a book record

~~~python
def get_book(book_id, cache, database):
    key = f"book:{book_id}"
    value = cache.get(key)
    if value is not None:
        return value
    value = database.read_book(book_id)
    if value is not None:
        cache.set(key, value, ttl_seconds=300)
    return value
~~~

This is pseudocode using method names for explanation. A real SDK or cache client has its own API and error behavior. The application should fall back safely when the cache is unavailable, while protecting the database from a sudden request surge.

## Exercises with answers

### 1. Is the cache usually the system of record?

**Answer:** No. It is commonly a temporary copy of data whose source of truth is a database or another durable store.

### 2. What does TTL control?

**Answer:** How long a cached item is allowed to remain before it expires.

### 3. What problem can occur when many keys expire at the same time?

**Answer:** A large number of requests can miss the cache simultaneously and overload the database, sometimes called a cache stampede.

### 4. Should cache traffic be allowed from every network source?

**Answer:** No. Limit access to the application components that need it and use supported authentication and encryption controls.

## Solved coding challenge: implement a tiny cache-aside example

Use a Python dictionary to demonstrate a cache. The `database` dictionary stands in for a durable store.

~~~python
cache = {}
database = {"book:17": "The Blue Garden"}

def get_value(key):
    if key in cache:
        return cache[key], "cache"
    value = database.get(key)
    if value is not None:
        cache[key] = value
    return value, "database"

print(get_value("book:17"))
print(get_value("book:17"))
~~~

**Expected output:**

~~~text
('The Blue Garden', 'database')
('The Blue Garden', 'cache')
~~~

The first call reads the database and fills the cache. The second call returns the cached value. This toy cache has no TTL, size limit, concurrency controls, or failure handling.

## Key takeaways

Caching can reduce latency and database work, but cached data can be stale or missing. Design TTLs and invalidation deliberately, secure the network path, and measure both cache behavior and database impact.

## References

- [What is Amazon ElastiCache?](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html)
- [Amazon ElastiCache User Guide](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html)
