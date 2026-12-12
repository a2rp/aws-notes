# Chapter 038 - Choose the Right AWS Storage Service

## Start with how the application uses data

Storage services solve different access patterns. Ask:

- Does the application need a disk, a shared file path, or named objects?
- Is access frequent, occasional, or archival?
- How quickly must data be retrieved?
- Which systems need to share it?
- What are the durability, availability, backup, and retention needs?
- How much data and request volume are expected?

Do not choose a service only because its name is familiar. Match the storage model to the way the application reads and writes data.

## Common storage categories

| Storage need | Starting point | Example |
| --- | --- | --- |
| Block device attached to compute | Amazon EBS | Operating system disk or database volume |
| Durable objects accessed through APIs | Amazon S3 | Images, documents, backups, log files |
| Shared file system for Linux clients | Amazon EFS | Shared application content |
| Specialized managed file system | Amazon FSx | Windows file share or high-performance workload |
| Backup and recovery policy | AWS Backup or service-specific backup | Central backup schedules and retention |

This is a starting guide. Exact service support and pricing depend on Region and workload.

## Example: book club application

- The EC2 operating system uses a boot volume.
- Uploaded cover images are stored as objects.
- Several Linux web servers share generated thumbnails through a file system if the application requires shared paths.
- The relational database uses its own persistent storage and managed backups.
- Old reports move to an archive storage class only if retrieval delays and costs are acceptable.

A single application may use several storage types. Avoid placing every kind of data on one instance disk because instance replacement, backup, and scaling become harder.

## Data lifecycle questions

For every data set, document:

1. Owner and sensitivity
2. Read and write patterns
3. Retention period
4. Encryption requirements
5. Backup and recovery method
6. Restore test frequency
7. Deletion and legal hold rules
8. Expected cost dimensions

Lifecycle policies should not delete data before its retention requirement ends. Backup policies should not preserve sensitive information beyond approved limits.

## Exercises with answers

### 1. Which storage type fits an application that needs a mounted shared directory across several servers?

**Answer:** A managed file system such as EFS or an appropriate FSx option, depending on client and protocol requirements.

### 2. Which storage type fits a collection of images accessed by object key?

**Answer:** Object storage such as S3.

### 3. Which storage type is commonly used as a virtual machine disk?

**Answer:** Block storage such as EBS.

### 4. Why is a backup plan different from a storage choice?

**Answer:** Storage describes how data is accessed and retained in normal operation. A backup plan defines protected recovery points, isolation, retention, and restoration testing.

## Solved coding challenge: map workload patterns to storage

Write a rule-based recommendation for three simple patterns.

~~~python
def recommend_storage(access, shared=False):
    if access == "object_api":
        return "object storage"
    if access == "mounted_disk" and shared:
        return "shared file storage"
    if access == "mounted_disk":
        return "block storage"
    return "collect more requirements"

print(recommend_storage("object_api"))
print(recommend_storage("mounted_disk", shared=True))
print(recommend_storage("mounted_disk"))
~~~

**Expected output:**

~~~text
object storage
shared file storage
block storage
~~~

The function uses only access style and sharing. A real design also evaluates capacity, performance, durability, recovery, security, protocol compatibility, and cost.

## Key takeaways

Choose storage by access pattern: block for disks, file for shared paths, and object for named objects. Then plan protection, retention, security, performance, and cost for each data set.

## References

- [AWS Storage services](https://aws.amazon.com/products/storage/)
- [AWS Storage Blog](https://aws.amazon.com/blogs/storage/)
