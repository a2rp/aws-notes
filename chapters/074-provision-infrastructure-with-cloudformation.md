# Chapter 074 - Provision Infrastructure with CloudFormation

## What you will learn

This chapter introduces AWS CloudFormation, a service for describing AWS infrastructure in templates and creating it as a managed stack. You will learn the template structure, how changes are reviewed, and why repeatable deployments are safer than undocumented manual setup.

## Infrastructure as code

Infrastructure as code means describing resources in files that can be reviewed, versioned, and reused. Instead of remembering a sequence of console clicks, a team stores the intended configuration and applies it consistently.

Benefits include:

- Repeatable environments.
- Reviewable changes and history.
- Easier recreation after an incident.
- Less drift between development and production.
- A clearer view of which resources belong together.

A template is still code that can make real changes. Review permissions, resource properties, and possible costs before deploying it.

## CloudFormation concepts

- **Template**: a JSON or YAML document describing desired resources and settings.
- **Stack**: a managed group of resources created and updated from a template.
- **Parameter**: an input value supplied when creating or updating a stack.
- **Output**: a value the stack exposes after creation, such as a resource identifier.
- **Change set**: a preview of proposed resource changes before applying them.
- **Drift**: a difference between the template's expected configuration and the actual resource configuration.

CloudFormation tracks resources declared in the stack. Some changes replace a resource, which can affect data or availability. Always inspect the proposed update behavior before applying changes.

## A small template example

This simplified YAML template creates an S3 bucket with public access blocked and versioning enabled.

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: A private learning bucket
Resources:
  LearningBucket:
    Type: AWS::S3::Bucket
    Properties:
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        IgnorePublicAcls: true
        BlockPublicPolicy: true
        RestrictPublicBuckets: true
      VersioningConfiguration:
        Status: Enabled
Outputs:
  BucketName:
    Description: Name of the created bucket
    Value: !Ref LearningBucket
```

This example demonstrates structure, not a ready-to-deploy naming strategy. A real bucket may need a unique name, encryption settings, lifecycle rules, ownership controls, and an explicit data-retention plan. Creating AWS resources can incur charges.

## Create and update safely

A careful workflow is:

1. Write a template with only the resources needed.
2. Validate its syntax and run policy checks.
3. Review permissions and possible costs.
4. Create a change set to inspect intended additions, modifications, and removals.
5. Apply it in a non-production environment first.
6. Verify the resulting resources and application behavior.
7. Review drift and keep the template as the source of intended configuration.

Do not manually change stack resources without recording the change. Manual edits can create drift and make future updates surprising.

## Stack lifecycle and deletion

Stacks can create, update, and delete resources. Deleting a stack may delete its resources. Data resources need particular care: use retention or deletion-protection settings where appropriate, and maintain tested backups. Never assume a template update is harmless without reviewing its impact.

## Exercises

### Exercise 1: template or stack

**Question:** What is the difference between a CloudFormation template and a stack?

**Answer:** The template describes desired resources. The stack is the managed set of resources created or updated from that template.

### Exercise 2: review an update

**Question:** A change set says a database resource will be replaced. Should you apply it immediately?

**Answer:** No. Understand the replacement impact, preserve data, check backup and recovery plans, test in a safe environment, and schedule an approved change.

### Exercise 3: prevent configuration surprises

**Question:** Why can manual edits to a stack resource cause difficulty later?

**Answer:** The actual resource may no longer match the template. This creates drift and can make a future update behave unexpectedly.

### Exercise 4: keep data safe

**Question:** What should you check before deleting a stack that owns a bucket with important data?

**Answer:** Confirm retention and deletion behavior, verify tested backups, confirm ownership and retention requirements, and get the required approval before deletion.

## Solved coding challenge: check a template inventory

The following Python example checks whether a small local resource inventory includes required labels. It does not call AWS or validate a real CloudFormation template.

```python
resources = [
    {"name": "LearningBucket", "type": "storage", "owner": "platform"},
    {"name": "ApiFunction", "type": "compute", "owner": "platform"},
    {"name": "Db", "type": "database"},
]

for resource in resources:
    missing = []
    for key in ("type", "owner"):
        if key not in resource:
            missing.append(key)
    if missing:
        print(f"{resource['name']} is missing: {', '.join(missing)}")
```

**Output:**

```text
Db is missing: owner
```

The check helps illustrate how automated review can catch incomplete metadata before deployment. Production validation should also inspect security settings, resource policies, encryption, cost, and change behavior.

## Key takeaways

- CloudFormation describes AWS resources in versioned templates.
- A stack is the managed collection created from a template.
- Change sets help review a proposed update before applying it.
- Updates may replace resources, and stack deletion can remove data.
- Test templates, control drift, and protect important data before deployment.

## References

- [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [CloudFormation concepts](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-overview.html)
