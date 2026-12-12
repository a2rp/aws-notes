# Chapter 061 - Use IAM Roles for Applications and Workloads

## Why workloads need identity

An application may need to read an object, write a log, or query a database. It needs an identity so AWS can authorize those actions. An IAM role provides temporary credentials to an approved workload instead of requiring a permanent access key in application code.

A role has two important parts:

- **Trust policy:** identifies which principal or service may assume the role.
- **Permissions policy:** defines what the resulting session may do.

Both policies must be correct. A narrowly scoped permission policy is not safe if an unexpected principal can assume it.

## Common workload role patterns

- EC2 applications use an instance profile that carries a role.
- Lambda functions use an execution role.
- ECS tasks use task roles for application permissions and a separate execution role for agent operations.
- CI systems can use federated identity and short-lived sessions instead of long-lived keys.

The exact association method depends on the compute service. Assign access to the individual workload rather than sharing one broad role across unrelated systems.

## Example: application reads one data prefix

A book thumbnail function needs to read objects from one source prefix and write thumbnails to another. Its role should grant those precise object actions and paths. It does not need permission to create buckets, alter IAM, or read unrelated customer records.

When the function is retired, remove its role association and review the role for reuse or deletion.

## Temporary credential flow

~~~text
Approved workload -> assumes trusted role -> receives temporary credentials
                 -> signs service request -> policy evaluates action and resource
~~~

Temporary credentials expire. The supported SDK or service agent can refresh them as appropriate. Do not print them in logs or save them in files.

## Exercises with answers

### 1. What does a trust policy control?

**Answer:** Which principal or service may assume the role.

### 2. What does a permissions policy control?

**Answer:** Which actions the role session may perform on which resources, subject to other controls.

### 3. Why use a separate role for each workload?

**Answer:** It limits the impact of compromise and makes access easier to review and remove independently.

### 4. Why are temporary credentials preferable to an access key in a repository?

**Answer:** They expire and can be delivered through an approved identity flow without embedding a durable secret in source code.

## Solved coding challenge: review role scope

Write a simple check that warns when a workload role has wildcard actions or resource scope.

~~~python
policy = {
    "Action": ["s3:GetObject"],
    "Resource": ["arn:aws:s3:::bookclub-data/covers/*"],
}

broad = "*" in policy["Action"] or "*" in policy["Resource"]
print("review broad role scope" if broad else "scope appears specific")
~~~

**Expected output:**

~~~text
scope appears specific
~~~

This is a basic text check. A real policy review must understand wildcard placement, actions, conditions, policy evaluation, resource policies, and the role trust relationship.

## Key takeaways

Assign each workload a role with a narrow trust policy and permissions policy. Use temporary credentials, keep workload roles separate, and remove access when the workload no longer needs it.

## References

- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [Temporary security credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)
