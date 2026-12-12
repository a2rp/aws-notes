# Chapter 032 - Store Objects with Amazon S3

## What object storage means

Amazon Simple Storage Service (Amazon S3) stores data as objects inside buckets. An object contains data, a key, and metadata. The key is the object's name within the bucket, often written with slash-separated prefixes such as `covers/2026/book-1.jpg`.

A bucket is created in a selected Region and has a globally unique name within the applicable namespace. Bucket names are visible in resource identifiers, so avoid names that reveal sensitive details.

Object storage is different from a mounted disk. Applications use service APIs to upload, read, and manage objects. It is useful for images, documents, backups, logs, static website assets, and data lake files.

## Buckets, keys, and prefixes

S3 does not use ordinary folders in the same way as a local file system. A key such as `reports/2026/january.csv` is one object name. Interfaces can display prefixes like folders, but the key is the important identifier.

Example inventory:

~~~text
Bucket: bookclub-learning-data
Key: covers/reading-list.png
Key: reviews/2026/week-01.json
~~~

Keep key naming consistent. Avoid including passwords, private email addresses, or confidential information in keys and metadata.

## Access and protection

By default, begin with private access. Grant access through IAM and bucket policies only where needed. Review public access settings, encryption, logging, versioning, and lifecycle requirements. A public-read setting should be a deliberate, reviewed decision, not a quick fix for an application error.

S3 can store objects in different storage classes to balance access patterns, retrieval needs, and cost. Some classes charge for retrieval or have minimum storage duration rules. Choose based on how often data is accessed and how quickly it must be available.

## Example: upload a practice object

A CLI upload can copy a local file to a bucket:

~~~text
aws s3 cp ./cover.png s3://bookclub-learning-data/covers/cover.png --profile study --region ap-south-1
~~~

This command writes data and can incur storage and request charges. Verify the bucket, profile, Region, and destination key before use. Remove test objects when no longer needed, unless versioning or retention rules keep prior copies.

## Example: select a storage pattern

- Frequently accessed profile images may need fast retrieval.
- Old reports may be retained but rarely opened, so an archival class may be worth evaluating.
- Critical data should have a versioning and backup plan, not just a storage class selection.

Storage class is one part of a data lifecycle design. Access control, encryption, retention, and recovery are separate decisions.

## Exercises with answers

### 1. What are the main parts of an S3 object?

**Answer:** Object data, a key, and metadata.

### 2. Is `reports/2026/january.csv` necessarily a real directory path inside S3?

**Answer:** No. It is an object key with a prefix that interfaces commonly display like folders.

### 3. Why begin with private bucket access?

**Answer:** It reduces accidental exposure. Access can then be granted narrowly to approved identities and workloads.

### 4. What should you consider before using an archival storage class?

**Answer:** Retrieval frequency and delay, retrieval charges, minimum storage duration, retention, and recovery needs.

## Solved coding challenge: build object keys

Write a helper that creates a predictable key from a folder, year, and file name.

~~~python
def object_key(prefix, year, filename):
    clean_prefix = prefix.strip("/")
    clean_name = filename.lstrip("/")
    return f"{clean_prefix}/{year}/{clean_name}"

print(object_key("reviews/", 2026, "week-01.json"))
~~~

**Expected output:**

~~~text
reviews/2026/week-01.json
~~~

The helper normalizes leading and trailing slashes for this simple input. A real application should validate filenames, prevent unsafe path assumptions, and avoid placing private identifiers in object keys.

## Key takeaways

S3 stores objects identified by keys in buckets. Choose names carefully, keep access private by default, and plan encryption, versioning, lifecycle, retrieval, and cleanup according to the data's use.

## References

- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Working with Amazon S3 buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingBucket.html)
