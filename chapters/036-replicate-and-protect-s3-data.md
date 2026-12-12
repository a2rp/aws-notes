# Chapter 036 - Replicate and Protect S3 Data

## What replication does

S3 replication automatically copies eligible objects from a source bucket to a destination bucket. Same-Region replication keeps copies in one Region, while cross-Region replication places a copy in another Region. Replication can support data residency, lower-latency access, centralized datasets, or disaster recovery.

Replication is asynchronous. A newly written object may not appear at the destination immediately. Design applications to tolerate propagation delay and monitor replication status where supported.

## Replication prerequisites and design

A replication setup generally requires:

- Versioning enabled on source and destination buckets.
- A replication rule that identifies which objects are included.
- A role that allows the service to read source versions and write to the destination.
- Compatible encryption and ownership settings.
- A destination Region and bucket that meet data and recovery requirements.
- Monitoring, cost controls, and a test restore process.

Existing objects are not automatically copied simply because a new rule is created. Use a supported batch replication process if existing data must be replicated.

## Replication is not a complete backup

Replication can copy accidental overwrites or deletions depending on configuration. If an attacker can modify both buckets, replication may spread the damage. Protect destination access separately, use retention controls where appropriate, monitor changes, and test recovery.

## Example: protect important reports

A source bucket stores daily reports in one Region. A replication rule copies a selected prefix to a destination bucket in another Region. The destination bucket has separate access controls and retention settings. The team monitors replication status and tests recovering a report from the destination.

Consider storage, requests, data transfer, encryption key access, and possible retrieval charges. Cross-Region copies can have material costs.

## Exercises with answers

### 1. Is replication always immediate?

**Answer:** No. Replication is asynchronous, so there can be a delay before the destination receives an object.

### 2. Why are versioning and permissions important in replication?

**Answer:** Versioning provides object versions that replication can use, and the replication role needs narrowly scoped permissions to read source data and write destination copies.

### 3. Does creating a replication rule automatically copy every old object?

**Answer:** Not necessarily. Existing objects may require a separate supported batch replication process.

### 4. Why is a destination bucket with separate access controls useful?

**Answer:** It reduces the chance that an issue affecting the source also grants an attacker the same ability to alter or delete recovery copies.

## Solved coding challenge: check replication coverage

Given object keys and configured prefixes, list the objects that match a replication rule.

~~~python
objects = [
    "reports/daily/a.csv",
    "photos/cover.png",
    "reports/monthly/b.csv",
]
replicated_prefixes = ["reports/daily/"]

for key in objects:
    if any(key.startswith(prefix) for prefix in replicated_prefixes):
        print(f"replicate: {key}")
~~~

**Expected output:**

~~~text
replicate: reports/daily/a.csv
~~~

The program checks prefixes only. A real replication rule can include tags, storage class, encryption, version, and other requirements, and the service must have the necessary permissions.

## Key takeaways

Replication copies eligible object changes to another bucket, sometimes in another Region. It is asynchronous and needs versioning, permissions, monitoring, and cost planning. Protect the destination separately and test restoration instead of treating replication as the only backup.

## References

- [Replicating objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [S3 replication requirements](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-requirements.html)
