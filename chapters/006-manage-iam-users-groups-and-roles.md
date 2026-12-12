# Chapter 006 - Manage IAM Users, Groups, and Roles

## Identity and access basics

AWS Identity and Access Management (IAM) helps control who or what can access AWS resources and which actions are allowed. An identity can be a human, an application, or an automated process.

- An **IAM user** is a long-lived identity in one account. It can have a password for console access and, when needed, programmatic credentials. For people, centrally managed sign-in and temporary role access are often preferable to creating many long-lived users.
- An **IAM group** is a way to attach common permissions to a set of IAM users. Groups do not sign in and cannot be nested.
- An **IAM role** is an identity with permissions that can be assumed for a limited session by a trusted principal. Roles are commonly used by applications, services, and people who need temporary access.

Authentication answers “Who are you?” Authorization answers “What are you allowed to do?” A successful sign-in does not automatically grant permission to every action.

## Users and groups

Suppose a small team has three support analysts who need to read application logs. A group named `SupportReadOnly` can receive the required read permissions, and the named users can be added to the group. When one analyst leaves, remove that user's access without changing the policy for the whole team.

Do not give every person the same username and password. Individual identities make it possible to review and attribute actions.

## Roles and temporary credentials

An application running on a cloud compute service should use a role assigned to that workload instead of embedding a permanent access key in its source code. The service provides temporary credentials to the application, and the role policy limits what those credentials can do.

A human can also assume a role to perform a specific task. The role trust policy controls who may assume it; the permissions policy controls what the role may do after assumption. Both sides matter.

## Example: separate trust from permissions

Imagine a role named `ReportReader`:

- **Trust question:** Which account, user, or service is allowed to assume the role?
- **Permission question:** Which report objects can the role read?

If the role's permissions are narrow but the trust policy allows an unexpected principal to assume it, the role is still unsafe. Review both policies.

## Example: role for a workload

A nightly report process needs to read one input location and write one output location. The role should grant only those operations and resource paths. It should not have broad administrator permission merely because that makes the first test easier.

Keep credentials out of code:

~~~text
Unsafe:  access_key = "literal-secret-value"
Safer:   request temporary credentials from the assigned role
~~~

The second line is an architectural idea. A real application uses the SDK's supported credential provider for its environment.

## Choosing an identity type

| Need | Common fit | Reason |
| --- | --- | --- |
| A set of IAM users share the same permissions | Group | Attach common permissions once |
| An application needs AWS access | Role | Temporary credentials without embedded long-lived keys |
| A user needs a defined task session | Role | Assume the role for limited-duration access |
| An external identity provider signs in users | Federated role access | Reuse centrally managed identity and temporary sessions |

Use the narrowest model that meets the actual access requirement. Some organizations use IAM Identity Center or another identity provider instead of creating IAM users for each employee.

## Exercises with answers

### 1. Which identity is usually the better fit for an application running on an AWS compute service: permanent user access keys or a role?

**Answer:** A role, because the workload can receive temporary credentials and avoid storing permanent keys in code or configuration files.

### 2. What is the difference between a role trust policy and a role permissions policy?

**Answer:** The trust policy says who or what may assume the role. The permissions policy says which actions the role session may perform.

### 3. Why use named identities rather than a shared team login?

**Answer:** Named identities improve accountability, make access removal specific to one person, and support individual review and MFA.

### 4. Can an IAM group sign in or contain another group?

**Answer:** No. A group is a way to organize IAM users and attach shared permissions; it is not a sign-in identity and groups cannot be nested.

## Solved coding challenge: choose the suitable identity

Create a small decision helper for three situations.

~~~python
def choose_identity(use_case):
    choices = {
        "application": "role with temporary credentials",
        "shared_user_permissions": "group of named users",
        "short_task_session": "assumed role",
    }
    return choices.get(use_case, "review the access requirement")

for case in ["application", "shared_user_permissions", "short_task_session"]:
    print(f"{case}: {choose_identity(case)}")
~~~

**Expected output:**

~~~text
application: role with temporary credentials
shared_user_permissions: group of named users
short_task_session: assumed role
~~~

The function maps a use case to a reasonable starting point. Real access design also checks the trusted principal, exact actions, exact resource scope, session duration, and review process.

## Key takeaways

Users represent long-lived identities, groups organize common permissions for users, and roles provide assumable identities with temporary sessions. Prefer named human access and roles for workloads. Always review both who can assume a role and what that role can do.

## Further reading

- [Official documentation](https://docs.aws.amazon.com/) - consult the primary documentation for this chapter topic and current details.
