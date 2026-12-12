# Chapter 058 - Deliver Content with CloudFront

## What a content delivery network does

Amazon CloudFront is a content delivery network (CDN). It serves cached copies of content from edge locations closer to users, reducing repeated origin requests and often improving response time. A distribution defines the delivery configuration, including origins, cache behaviors, supported protocols, and security settings.

An **origin** is the source of content, such as an S3 bucket or application endpoint. A **cache behavior** describes how requests for a path are handled, including which origin to use and which values belong in the cache key.

## Cache keys and freshness

CloudFront can cache a response based on selected request values such as path, query strings, headers, and cookies. Including too many values creates many distinct cache entries and reduces cache reuse. Omitting a value that changes the response can serve the wrong content.

Set cache duration using an appropriate cache policy and origin response headers. Frequently updated content may need a short TTL or invalidation. Versioned asset names such as `app-v12.js` can make new content easier to serve without clearing every old cache entry.

## Keep an S3 origin private

For a private S3 origin, use Origin Access Control (OAC) so CloudFront can request content while direct public bucket access remains blocked. The bucket policy must allow the distribution's access. Choose the recommended signing behavior so requests to the origin are signed and use HTTPS.

Do not use an S3 website endpoint when the design requires OAC. A private bucket plus a controlled CDN path is a common pattern for static assets.

## Example request path

~~~text
Reader -> HTTPS -> CloudFront edge cache
                         | cache hit: return cached object
                         | cache miss:
                         v
                 private S3 origin via OAC
~~~

A successful cache hit avoids contacting the origin for that request. A cache miss fetches from the origin, then may store the response according to cache rules.

## Invalidation and cost

An invalidation asks CloudFront to remove selected cached paths so a later request fetches fresh content. Use precise paths instead of invalidating everything when possible. Data transfer, requests, invalidations, and related services can have charges. Review current pricing and monitor usage.

## Exercises with answers

### 1. What is an origin in CloudFront?

**Answer:** The source from which CloudFront retrieves content when it does not already have a valid cached response.

### 2. Why should a cache key not include every request header by default?

**Answer:** It creates many separate cache entries and reduces reuse. Include only request values that actually change the response.

### 3. What is the purpose of OAC with a private S3 origin?

**Answer:** It lets CloudFront access the bucket through signed requests while the bucket can remain private to direct public requests.

### 4. When might an invalidation be useful?

**Answer:** When content must be refreshed before its existing cache expiration, such as correcting a page or asset.

## Solved coding challenge: estimate cache hit ratio

Calculate the hit ratio from a small request sample.

~~~python
requests = 1000
cache_hits = 820

if requests <= 0:
    raise ValueError("Requests must be positive")
hit_ratio = cache_hits / requests
print(f"Cache hit ratio: {hit_ratio:.0%}")
~~~

**Expected output:**

~~~text
Cache hit ratio: 82%
~~~

The ratio is hits divided by total requests. A real performance review also considers bytes served, origin latency, error rate, cache key design, freshness requirements, and the distribution of hot objects.

## Key takeaways

CloudFront caches content near users and retrieves misses from origins. Design cache keys and TTLs around content freshness. For private S3 content, use OAC and a restrictive bucket policy, then monitor delivery and cost.

## References

- [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [How CloudFront delivers content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
