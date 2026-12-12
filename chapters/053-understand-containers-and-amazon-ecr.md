# Chapter 053 - Understand Containers and Amazon ECR

## What a container is

A container packages an application with its runtime and dependencies so it can run consistently in different environments. A container image is the packaged template. A running container is an instance of that image.

Containers share the host operating-system kernel, unlike a full virtual machine that runs its own guest operating system. This makes containers useful for packaging and deploying applications, but isolation and host security still matter.

## Image layers and tags

Container images are assembled from layers. A tag such as `bookclub-api:1.4` is a human-friendly label, but a tag can be moved to point at a different image. A digest identifies exact image content. Production deployments should use a controlled build and record the digest that was tested.

Avoid putting secrets in a Dockerfile or image layer. Removing a secret in a later layer may not remove it from the earlier image history.

## Amazon ECR

Amazon Elastic Container Registry (ECR) stores container images and related artifacts. Repositories can be private or public. Access is controlled by identity and repository policies. Use image scanning and lifecycle rules where appropriate, and remove obsolete images according to retention requirements.

## Example: a minimal Dockerfile

~~~dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY app.py .
CMD ["python", "app.py"]
~~~

This sample is for learning only. For production, use an approved base image, pin versions or digests, run as a non-root user where practical, reduce unnecessary packages, and scan the resulting image.

## Example: safe build and publish sequence

~~~text
docker build -t bookclub-api:1.4 .
# authenticate to the approved registry using a supported identity flow
docker tag bookclub-api:1.4 <registry>/bookclub-api:1.4
docker push <registry>/bookclub-api:1.4
~~~

The registry placeholder is not a real address. Confirm account, Region, repository, and image contents before pushing. Registry storage and image transfer can incur charges.

## Exercises with answers

### 1. What is the difference between an image and a container?

**Answer:** The image is a packaged template. A container is a running instance created from an image.

### 2. Why is a digest useful for deployment?

**Answer:** It identifies exact image content, while a tag can be moved to refer to a different image.

### 3. Should a database password be copied into a Dockerfile?

**Answer:** No. Use a secret-management mechanism at runtime and grant the workload only the needed access.

### 4. What can an ECR lifecycle policy help control?

**Answer:** It can remove or expire selected old images to manage repository growth and retention.

## Solved coding challenge: create a safe image tag

Write a helper that creates a readable tag from an application name and version while rejecting spaces.

~~~python
def image_tag(app, version):
    if " " in app or " " in version:
        raise ValueError("Image tag parts cannot contain spaces")
    return f"{app}:{version}"

print(image_tag("bookclub-api", "1.4.2"))
~~~

**Expected output:**

~~~text
bookclub-api:1.4.2
~~~

This creates a readable label. A production release should also record the image digest, source revision, base image, scan results, and build provenance.

## Key takeaways

Containers package an application and its dependencies into images. ECR stores images under controlled access. Use trusted base images, avoid secrets in layers, scan images, and deploy an identified digest from a repeatable build.

## References

- [What is Amazon ECR?](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [Amazon ECR User Guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
