# Chapter 035 - Use S3 Versioning and Lifecycle Rules

## Object versioning

Versioning keeps multiple versions of an object in a bucket. When an object with the same key is uploaded again, S3 can retain the earlier version and make the new version current. Deleting an object in a versioned bucket commonly adds a delete marker, which hides the current object from ordinary listing while older versions may remain.

Versioning can help recover from accidental overwrites or deletes. It can also increase storage use because old versions remain until explicitly removed or expired by lifecycle rules.

## Lifecycle rules

Lifecycle rules automate actions based on object age, prefix, tags, or other supported filters. Common actions include transitioning eligible objects to a different storage class, expiring current versions, expiring noncurrent versions, and removing incomplete multipart uploads.

A lifecycle rule is a retention decision. Review the data's legal, business, and recovery requirements before expiring data. Some storage classes have minimum storage durations or retrieval charges, so a transition can cost more if objects are deleted soon afterward.

## Example: simple retention plan

A team stores daily reports:

- Keep current reports in a frequently accessed class while they are active.
- Transition older reports if retrieval is infrequent and the archive access delay is acceptable.
- Expire obsolete reports only after the approved retention period.
- Remove old noncurrent versions according to the recovery policy.

The actual days and storage classes should be chosen from the organization's retention and cost requirements, not copied from an arbitrary example.

## Restore an earlier version

To recover an overwritten object, identify the expected key and version, verify that the version is correct, and restore or copy it according to the recovery procedure. Test this process before an incident. A version in the same bucket may not protect against deletion of the whole account or a malicious administrator.

## Example: versioning decision

Versioning is useful when users frequently update files and need recovery from accidental overwrite. It is less useful if all prior versions are never needed and storage growth is unmanaged. Pair versioning with lifecycle and monitoring.

## Exercises with answers

### 1. What can happen when a key is uploaded again in a versioned bucket?

**Answer:** A new version becomes current while the prior version can remain stored.

### 2. What may a delete operation add to a versioned bucket?

**Answer:** A delete marker that hides the object from ordinary current-object views while prior versions may still exist.

### 3. Why is versioning not a complete backup strategy by itself?

**Answer:** Versions may remain in the same account and bucket and can be affected by broader deletion or compromise. Backups should include access isolation, retention, and tested recovery.

### 4. Why review storage class retrieval and minimum-duration rules before lifecycle transitions?

**Answer:** Retrieval can have delays or charges, and early deletion can have additional costs depending on the storage class.

## Solved coding challenge: calculate retained storage versions

Given object versions with their sizes in megabytes, calculate total retained storage.

~~~python
versions = [
    {"key": "report.csv", "version": 1, "mb": 4},
    {"key": "report.csv", "version": 2, "mb": 5},
    {"key": "cover.png", "version": 1, "mb": 8},
]

total_mb = sum(item["mb"] for item in versions)
print(f"Retained versions: {len(versions)}")
print(f"Total size: {total_mb} MB")
~~~

**Expected output:**

~~~text
Retained versions: 3
Total size: 17 MB
~~~

The sum includes every listed version, not just the current one. A real cost estimate must account for storage class, actual billing units, metadata, requests, and lifecycle behavior.

## Key takeaways

Versioning supports recovery from object changes, while lifecycle rules manage transitions and expiration. Together they need a deliberate retention plan, cost review, and tested restore procedure.

## References

- [Retaining multiple versions with S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [Managing your storage lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
