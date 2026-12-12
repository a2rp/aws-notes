# Chapter 057 - Containerize and Deploy an AWS Application

## From source code to a running service

A container deployment turns application source into an image, stores that image in a registry, and runs it as a managed task. A common AWS path uses Docker or another compatible builder, Amazon ECR for images, and ECS with Fargate for runtime capacity.

~~~text
Source code -> build and test -> image -> ECR -> ECS task -> load balancer -> users
~~~

Each step should be repeatable and reviewed. Do not deploy a mutable `latest` tag to production without recording the exact image digest.

## Build a small container

Example Dockerfile:

~~~dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "app.py"]
~~~

Use a supported base image, pin dependencies where practical, run as a non-root user, and exclude local secrets and temporary files with a `.dockerignore` file. Scan the image and test it before publishing.

## Deploy through ECS

A simplified deployment sequence is:

1. Build the image and run unit and container tests.
2. Authenticate to the approved ECR registry using a supported identity flow.
3. Push the image to a repository and record its digest.
4. Update the ECS task definition with the image digest and runtime configuration.
5. Deploy the new task definition to a service.
6. Wait for health checks and observe logs, errors, and latency.
7. Roll back to the last known-good task definition if the deployment is unhealthy.

The task execution role pulls images and sends logs. The task role grants permissions to application code. Keep them separate and narrowly scoped.

## Configuration and secrets

Non-secret settings such as a port or feature mode can be passed as configuration. Credentials should be retrieved from a managed secret store using the task role, rather than copied into the image or repository.

## Exercises with answers

### 1. Why record an image digest?

**Answer:** It identifies the exact immutable image content that was tested and deployed.

### 2. What is the difference between the task execution role and task role?

**Answer:** The execution role supports ECS setup operations such as pulling images. The task role gives the application its AWS permissions.

### 3. Why keep secrets out of the image?

**Answer:** Image layers and registries can be copied or retained. Runtime secret retrieval limits exposure and supports rotation.

### 4. What should happen if the new task fails health checks?

**Answer:** Stop or roll back the deployment according to the release plan and restore the last known-good task definition while investigating logs and configuration.

## Solved coding challenge: create a release manifest

Write a helper that records application version, image digest, and source revision.

~~~python
def release_manifest(version, digest, revision):
    if not all([version, digest, revision]):
        raise ValueError("Version, digest, and revision are required")
    return {
        "version": version,
        "image_digest": digest,
        "source_revision": revision,
    }

print(release_manifest("1.4.2", "sha256:abc123", "commit-89ab"))
~~~

**Expected output:**

~~~text
{'version': '1.4.2', 'image_digest': 'sha256:abc123', 'source_revision': 'commit-89ab'}
~~~

This manifest makes a deployment traceable. A production pipeline should also retain test results, scan status, approver, configuration version, and rollback reference.

## Key takeaways

A container release moves from source to tested image, registry, task definition, and healthy service. Keep builds repeatable, credentials external, roles separate, and image digests recorded so releases can be audited and rolled back.

## References

- [Amazon ECS Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [Amazon ECR User Guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
