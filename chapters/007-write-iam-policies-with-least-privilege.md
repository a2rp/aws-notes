# Chapter 007 - Write IAM Policies with Least Privilege

## What a policy does

An IAM policy is a JSON document that describes permissions. A policy can allow or deny actions on resources, sometimes only when conditions are met. Policies can be attached to identities such as users, groups, or roles, and some policies are attached to resources.

A common policy statement has these parts:

- `Effect`: `Allow` or `Deny`
- `Action`: the operations being controlled
- `Resource`: the resource identifiers those operations apply to
- `Condition`: optional requirements that must be true

A policy is evaluated together with other applicable policies and service rules. A written `Allow` is not always enough if an explicit deny or another boundary applies.

## Least privilege

Least privilege means giving an identity only the access it needs to perform its task, for only as long as it needs that access. Begin with the task, not with a broad managed permission set.

Ask:

1. Which exact actions are required?
2. Which exact resources are needed?
3. Which principal needs the access?
4. Is access needed only in a particular environment or context?
5. How will the access be tested and reviewed?

Avoid `Action: "*"` and `Resource: "*"` unless a narrowly justified administrative requirement truly needs them. A broad policy can turn a leaked credential or a small mistake into a much larger incident.

## Example: read objects from one folder

A report service needs to read files under one prefix in one bucket. This example limits the object read action to that prefix:

~~~json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadMonthlyReports",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::bookclub-data/reports/monthly/*"
    }
  ]
}
~~~

This policy does not grant permission to list every object in the bucket, write objects, or read other prefixes. If the application also needs to list the folder, that is a separate permission with a bucket-level resource and appropriate conditions. Grant only what the application actually uses.

## Example: separate development and production

A developer's test role can update test resources but should not change production. Separate accounts or resource boundaries can make this separation clearer. Naming a resource `test` is not itself a security boundary; permissions must enforce the intended separation.

## Explicit deny and careful testing

An explicit `Deny` can override an `Allow`. This can be useful for guardrails, but a mistake in a deny policy may block legitimate work. Test changes with a review process and a non-production scenario when possible. Use policy simulation and access logs to understand decisions, but do not treat a successful sample request as proof that every unwanted action is blocked.

## Exercises with answers

### 1. Which policy element names an operation such as reading an object?

**Answer:** `Action`, for example `s3:GetObject`.

### 2. Which resource is narrower for a report reader: a specific object prefix or every resource in the account?

**Answer:** The specific object prefix. It limits the reader to the data needed for the task.

### 3. Why is `Action: "*"` risky for a routine application role?

**Answer:** It allows a very large set of operations. If the role is misused or compromised, the possible impact is much greater than necessary.

### 4. Does an `Allow` always guarantee that an action succeeds?

**Answer:** No. An explicit deny, permission boundary, organization control, resource policy, service condition, or other authorization requirement may still prevent it.

## Solved coding challenge: build a minimal policy document

Create a Python dictionary that represents permission for a backup task to write objects to a single backup prefix. Print it as formatted JSON.

~~~python
import json

policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "WriteBackupsOnly",
            "Effect": "Allow",
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::bookclub-backups/daily/*",
        }
    ],
}

print(json.dumps(policy, indent=2))
~~~

The program produces a JSON policy document. The permission is restricted to writing objects under one prefix. Before using a real policy, verify every action and resource pattern against the task and test it using a safe review process.

## Key takeaways

Policies describe actions, resources, effects, and optional conditions. Start from the workload's exact task and restrict access to the smallest useful scope. Review the complete authorization context and test changes before production use.

## Further reading

- [Official documentation](https://docs.aws.amazon.com/) - consult the primary documentation for this chapter topic and current details.
