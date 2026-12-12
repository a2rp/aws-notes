# Chapter 024 - Create and Use Amazon Machine Images

## What an AMI is

An Amazon Machine Image (AMI) is a template used to launch EC2 instances. It defines the operating system and can include software and configuration. An AMI may reference one or more storage snapshots and launch permissions.

An AMI is not always available in every Region, and image identifiers are Region-specific. Before using an image, check its owner, operating system, architecture, supported instance types, update status, and intended use.

## Public, shared, and private images

- A **public image** can be available to many AWS accounts. Verify its publisher and contents.
- A **shared image** is made available by another account to selected accounts.
- A **private image** is available within the owning account unless permissions are changed.

Do not trust an image solely because its name looks familiar. Use approved sources and inspect configuration and provenance.

## Golden image workflow

A controlled image workflow can be:

1. Start from an approved base image.
2. Apply operating-system and package updates.
3. Install only required software.
4. Remove temporary credentials and test data.
5. Scan and test the image.
6. Create an image with a clear version and owner.
7. Limit image sharing and record the build process.
8. Rebuild regularly to include updates.

Do not bake passwords, access keys, private keys, or production secrets into an image. Images can be copied or shared, and secrets embedded in a disk can be difficult to remove completely.

## Example: inspect image metadata

A read-only CLI call can inspect an image by ID:

~~~text
aws ec2 describe-images --image-ids ami-example123 --profile study --region ap-south-1
~~~

Replace the example identifier with a real image ID from a trusted source. Review the owner and creation details in the result. Image availability changes over time.

## Example: version a custom image

A team could use a naming convention such as:

~~~text
bookclub-app-linux-2026-12-v03
~~~

Store the source image, build date, patch level, and application version in a release record or tags. A name is a helpful label but does not replace image validation.

## Exercises with answers

### 1. What is the main purpose of an AMI?

**Answer:** It provides a template from which EC2 instances can be launched.

### 2. Why should you verify the owner and contents of an image?

**Answer:** An image can contain software or configuration that affects security and reliability. A familiar-looking name does not prove its source or safety.

### 3. Should an AMI contain a permanent cloud access key for the application?

**Answer:** No. Use a workload role or approved temporary credential mechanism. Do not bake secrets into machine images.

### 4. Why might the same AMI ID not work in another Region?

**Answer:** AMI identifiers are Region-specific. The image may need to be copied or replaced with a suitable image in the target Region.

## Solved coding challenge: select an approved image

Use a simplified list of image metadata and select entries from an approved publisher that match the required architecture.

~~~python
images = [
    {"id": "ami-a", "owner": "approved", "architecture": "x86_64", "patched": True},
    {"id": "ami-b", "owner": "unknown", "architecture": "x86_64", "patched": True},
    {"id": "ami-c", "owner": "approved", "architecture": "arm64", "patched": True},
]

selected = [
    image["id"] for image in images
    if image["owner"] == "approved"
    and image["architecture"] == "x86_64"
    and image["patched"]
]
print(selected)
~~~

**Expected output:**

~~~text
['ami-a']
~~~

The filter requires the expected owner, architecture, and patch status. Real image approval must verify more than these three fields, including provenance, signatures where available, contents, Region, and vulnerability review.

## Key takeaways

An AMI packages a launchable machine baseline. Verify its owner, contents, architecture, Region, and update status. Build and share images through a controlled workflow and keep secrets out of them.

## References

- [Amazon Machine Images](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
- [Create an EBS-backed AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html)
