# Chapter 037 - Use Shared File Storage with EFS and FSx

## File storage versus object and block storage

A shared file system organizes data as directories and files that multiple clients can access through a file protocol. This differs from block storage, which presents a disk to a machine, and object storage, which uses bucket and object APIs.

Amazon Elastic File System (EFS) provides managed file storage commonly used by Linux workloads. Amazon FSx offers managed file systems designed for specific protocols and workloads, such as Windows file shares or high-performance parallel processing. The exact options, performance characteristics, and Regions vary by file system type.

## When shared file storage helps

Shared file storage can be useful when multiple application instances need access to the same files, when an existing application expects a file system, or when a workload needs a specific protocol or performance pattern.

For example, several EC2 web servers can read shared image assets from a common file system. That can simplify file sharing, but it also introduces network, access-point, throughput, backup, and availability decisions.

## Network and access requirements

A client must be able to reach the file system through the required network path. Security groups and network ACLs must permit the file protocol from the intended clients. Mount targets and client placement should match the AZ and resilience design.

Use file-system access controls and operating-system permissions together. Network reachability is not the same as file-level authorization.

## Example: choose a storage type

- A VM needs a boot disk and database files: block storage may fit.
- An application reads and writes shared directory paths from multiple servers: shared file storage may fit.
- A website serves many static pictures through an API or delivery layer: object storage may fit.

Some workloads combine storage types. Choose each based on access pattern, sharing, performance, durability, and cost.

## Exercises with answers

### 1. Which storage model presents directories and files to clients?

**Answer:** File storage.

### 2. Why might several web instances use a shared file system?

**Answer:** They may need consistent access to shared files without copying them separately to every instance.

### 3. Does allowing a file protocol through a security group automatically grant a user permission to read every file?

**Answer:** No. Network rules allow the path, while file-system and operating-system permissions control access to files.

### 4. What should you compare before selecting EFS or an FSx file system?

**Answer:** Required protocol, client operating system, performance, sharing model, availability, Region support, data protection, and cost.

## Solved coding challenge: match access patterns to storage

Create a simple recommendation function for common storage needs.

~~~python
def storage_for(need):
    options = {
        "shared_directories": "managed file storage",
        "independent_disk": "block storage",
        "named_objects": "object storage",
    }
    return options.get(need, "review the access pattern")

for need in ["shared_directories", "independent_disk", "named_objects"]:
    print(f"{need}: {storage_for(need)}")
~~~

**Expected output:**

~~~text
shared_directories: managed file storage
independent_disk: block storage
named_objects: object storage
~~~

The helper makes an initial distinction based on access pattern. Real selection needs to consider protocol, client compatibility, throughput, latency, availability, protection, and pricing.

## Key takeaways

EFS and FSx provide managed file-system choices for shared directory-based workloads. Select a file system based on protocol and client requirements, then configure network access and file permissions separately.

## References

- [Amazon EFS User Guide](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
- [Amazon FSx for Windows File Server](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/what-is.html)
