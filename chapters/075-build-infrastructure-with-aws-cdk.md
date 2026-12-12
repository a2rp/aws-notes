# Chapter 075 - Build Infrastructure with AWS CDK

## What you will learn

This chapter introduces the AWS Cloud Development Kit, commonly called the AWS CDK. You will learn how application code can define infrastructure, how constructs fit together, and how synthesis turns that code into a deployable template.

## What is the AWS CDK?

The AWS CDK is an infrastructure-as-code framework. You define cloud resources using a supported programming language, organize them into constructs, and synthesize the application into CloudFormation templates.

The CDK can be useful when a team wants reusable abstractions, loops, conditions, and familiar programming-language tools for infrastructure. The generated template remains important: inspect it and understand what resources it will create.

## Core concepts

- **App**: the top-level container for one or more stacks.
- **Stack**: a deployment unit that maps to a CloudFormation stack.
- **Construct**: a reusable building block, from a low-level resource to a higher-level pattern.
- **Synthesis**: generation of CloudFormation templates from the CDK application.
- **Bootstrap**: preparation of an AWS environment for CDK deployment assets when needed.

A construct can hide complexity, but it does not remove the need to review security settings, generated resources, permissions, and cost.

## Example in TypeScript

The following is an illustrative CDK v2 example that creates a private S3 bucket. The actual project needs the AWS CDK libraries and standard application setup.

```typescript
import { Stack, StackProps, RemovalPolicy } from 'aws-cdk-lib';
import { Bucket, BlockPublicAccess } from 'aws-cdk-lib/aws-s3';
import { Construct } from 'constructs';

export class StorageStack extends Stack {
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props);

    new Bucket(this, 'LearningBucket', {
      blockPublicAccess: BlockPublicAccess.BLOCK_ALL,
      versioned: true,
      removalPolicy: RemovalPolicy.RETAIN,
    });
  }
}
```

The bucket blocks public access, enables versioning, and is retained when the stack is removed. Retaining a resource means it can remain and continue to incur charges, so lifecycle and ownership still need attention.

## From code to deployment

A safe workflow generally looks like this:

1. Define the application, stacks, and constructs.
2. Run local tests and style checks.
3. Synthesize the app to produce CloudFormation templates.
4. Review the synthesized template and security policy checks.
5. Compare the proposed changes with the target environment.
6. Deploy first into a non-production environment.
7. Verify the result and promote through an approved release process.

The exact command-line tools depend on your project setup. Always confirm the selected account and Region before deployment. A command can create billable resources or change production.

## Reusable constructs

Suppose several teams need a storage bucket with encryption, public access blocked, logging, and a standard tag set. A shared construct can define that pattern once and accept parameters such as an application name. This reduces repeated configuration and helps teams follow consistent defaults.

Reusable constructs should have clear defaults, documented inputs, tests, and upgrade plans. An abstraction that hides destructive behavior can create risk.

## Exercises

### Exercise 1: identify the generated format

**Question:** What does CDK synthesis produce for CloudFormation-based deployment?

**Answer:** A CloudFormation template describing the resources and changes represented by the CDK application.

### Exercise 2: locate deployment units

**Question:** What CDK concept maps to a CloudFormation deployment unit?

**Answer:** A stack.

### Exercise 3: review removal behavior

**Question:** Why might `RemovalPolicy.RETAIN` be useful for a data bucket, and what should you still manage?

**Answer:** It can prevent stack removal from deleting the data resource. The retained bucket still needs an owner, lifecycle plan, access controls, and cost monitoring.

### Exercise 4: inspect before deploying

**Question:** Is it enough to read the CDK source and deploy without inspecting the synthesized template?

**Answer:** No. Inspect the generated template and proposed changes because constructs can generate resources and permissions that may not be obvious from a quick source review.

## Solved coding challenge: build a reusable bucket policy check

This plain TypeScript helper demonstrates validating desired bucket settings before they are passed to a construct. It is a local code example, not a deployment.

```typescript
type BucketSettings = {
  blockPublicAccess: boolean;
  versioned: boolean;
  owner: string;
};

function validateBucket(settings: BucketSettings): string[] {
  const problems: string[] = [];
  if (!settings.blockPublicAccess) problems.push('public access must be blocked');
  if (!settings.versioned) problems.push('versioning must be enabled');
  if (!settings.owner.trim()) problems.push('owner is required');
  return problems;
}

const result = validateBucket({
  blockPublicAccess: true,
  versioned: false,
  owner: '',
});
console.log(result);
```

**Output:**

```text
[ 'versioning must be enabled', 'owner is required' ]
```

The helper checks multiple required settings and returns every issue. In a real CDK project, tests can verify construct properties and synthesized templates before deployment.

## Key takeaways

- CDK lets you define AWS infrastructure in supported programming languages.
- Apps contain stacks, and stacks contain constructs.
- Synthesis produces CloudFormation templates that should be reviewed.
- Reusable constructs encourage consistent patterns but can hide complexity.
- Confirm account, Region, generated changes, security, and cost before deployment.

## References

- [AWS CDK v2 Developer Guide](https://docs.aws.amazon.com/cdk/v2/guide/home.html)
- [AWS CDK examples](https://docs.aws.amazon.com/cdk/v2/guide/hello_world.html)
