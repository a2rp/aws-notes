# Chapter 033 - Secure S3 Buckets and Access Policies

## Start with private data

An S3 bucket can hold public or private data, but most application data should begin private. A bucket's security depends on several layers: account and bucket Block Public Access settings, identity policies, bucket policies, object ownership, encryption, and how the application requests objects.

Keep Block Public Access enabled unless public access is a clear, reviewed requirement. If a static website needs public content, consider a content delivery service with a private bucket origin rather than making the storage bucket broadly public.

## Use policies instead of broad ACLs

A bucket policy is a resource policy written in JSON. It can grant or deny access based on principals, actions, resources, and conditions. Modern S3 buckets commonly use bucket-owner-enforced object ownership, which disables ACLs and uses policies for access management. Check existing integrations before changing ownership settings because older upload workflows may send ACLs.

Avoid policies that grant `s3:*` to `*`. Grant only the required operation and object path to the intended role or service.

## Example: allow one role to read a prefix

This illustrative policy grants one role permission to read objects in a specific prefix. Replace placeholder account and bucket values only after review.

~~~json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReportRoleToReadMonthlyFiles",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:role/ReportReader"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::bookclub-data/reports/monthly/*"
    }
  ]
}
~~~

This statement does not grant listing the bucket, writing files, or reading other prefixes. The role also needs the appropriate identity-based permission, and other controls can still deny access. Validate policy syntax and intended principals before applying it.

## Public access review checklist

- Check account-level and bucket-level Block Public Access settings.
- Review bucket policies and access points for public principals.
- Check object ownership and whether ACLs are enabled.
- Confirm the bucket does not contain data intended to remain private.
- Review access logs and monitoring for unexpected requests.
- Test access as an intended reader and as an unauthorized identity.

A successful test from an administrator does not prove that a normal application role has the correct access. Test the actual identity path.

## Example: separate upload and read roles

A media-processing application may need `PutObject` to an incoming prefix. A web application may need `GetObject` from a published prefix. Separate roles and prefixes reduce the impact if one component is compromised. The upload role should not automatically receive permission to read every object or change bucket configuration.

## Exercises with answers

### 1. What is the safest initial access posture for a new bucket containing application data?

**Answer:** Keep it private, keep public access blocks enabled, and grant only the required identities access.

### 2. Why might changing an existing bucket to disable ACLs break an integration?

**Answer:** An uploader may send ACL headers that are rejected when ACLs are disabled. Review the upload behavior and migrate to policy-based access first.

### 3. Does a bucket policy allowing a role guarantee access?

**Answer:** No. The role's identity permissions and other authorization controls must also allow the request, and explicit denies can block it.

### 4. Why avoid granting `s3:*` to every principal?

**Answer:** It permits broad operations to an unrestricted set of identities, making accidental or malicious access much more damaging.

## Solved coding challenge: flag a public policy pattern

This teaching function flags a policy statement whose principal is the wildcard. It is only a basic review signal and does not fully evaluate policy semantics.

~~~python
statements = [
    {"Principal": {"AWS": "arn:aws:iam::111122223333:role/Reader"}},
    {"Principal": "*"},
]

for index, statement in enumerate(statements, start=1):
    if statement.get("Principal") == "*":
        print(f"Statement {index}: review public access")
~~~

**Expected output:**

~~~text
Statement 2: review public access
~~~

A wildcard principal does not always mean the resource is publicly reachable if conditions or other controls restrict it, but it deserves review. A complete analysis must inspect all statements, conditions, account settings, access points, and identity policies.

## Key takeaways

Keep buckets private by default, use Block Public Access and narrow policies, and review object ownership and ACL behavior. Test with the real intended identity and verify that private data is not accidentally exposed.

## References

- [Amazon S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [Amazon S3 bucket policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html)
