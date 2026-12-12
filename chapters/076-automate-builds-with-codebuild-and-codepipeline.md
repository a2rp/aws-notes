# Chapter 076 - Automate Builds with CodeBuild and CodePipeline

## What you will learn

This chapter introduces AWS CodeBuild and AWS CodePipeline. You will learn how a build project runs repeatable build instructions, how pipeline stages connect source and delivery steps, and how artifacts move between them.

## Why automate a build?

A manual build depends on a person remembering every command and setting. A build service runs defined steps in a controlled environment, making results easier to repeat and review.

A typical delivery path is:

```text
Source change -> Build and test -> Package artifact -> Review or approval -> Deploy
```

Automation can reduce mistakes, but it can also repeat a mistake quickly. Protect the pipeline with least-privilege roles, code review, tests, approvals for sensitive environments, and clear rollback plans.

## AWS CodeBuild

CodeBuild is a managed build service. A build project defines details such as the source, build environment, service role, environment variables, artifacts, and build instructions. Build instructions can be placed in a `buildspec.yml` file in the source repository.

A simple buildspec example:

```yaml
version: 0.2
phases:
  install:
    commands:
      - echo "Install project dependencies here"
  build:
    commands:
      - echo "Run tests here"
artifacts:
  files:
    - "**/*"
```

This is only a structure example. Replace the echo commands with commands appropriate for the project and limit the files included in the artifact. Do not place passwords or access keys in the buildspec.

## AWS CodePipeline

CodePipeline coordinates stages that move a change through a release process. A pipeline can connect source, build, test, approval, and deployment actions. The exact integrations depend on the selected source and target services.

A stage contains one or more actions. Artifacts produced by one action can be used by later actions. Keep the pipeline definition and permissions understandable so the team can tell which identity performs each action.

## Protect the pipeline

A delivery pipeline has permissions to read code and may deploy to production, so it is a valuable security target.

- Use a dedicated service role with only the permissions the build and deploy steps need.
- Store secrets in managed secret storage and grant access only to the required project.
- Do not print credentials in logs.
- Pin and review build dependencies where practical.
- Require code review and tests before production promotion.
- Use manual approval or change controls for sensitive releases.
- Separate development and production accounts or roles when appropriate.
- Monitor build failures and unexpected deployments.

An untrusted contribution should not automatically receive production credentials. Review the pipeline's trust boundaries, including build triggers and dependency scripts.

## Example flow

A team updates a small API. A source action receives the change. CodeBuild installs pinned dependencies, runs tests, and creates a package. A test environment deploys the package. The team checks the result and approves promotion to production. The pipeline records the actions and artifacts used in the release.

This flow is not universally required. Small projects may use fewer stages, while regulated or high-impact systems may require additional reviews.

## Exercises

### Exercise 1: choose the build service

**Question:** Which service runs configured build and test commands in a managed build environment?

**Answer:** AWS CodeBuild.

### Exercise 2: identify a pipeline role

**Question:** What does CodePipeline coordinate?

**Answer:** It coordinates stages and actions in a delivery workflow, such as source, build, approval, and deployment steps.

### Exercise 3: protect a secret

**Question:** A developer adds a production password directly to `buildspec.yml`. What is wrong and what should be used instead?

**Answer:** The password can be exposed in source history and build logs. Store it in managed secret storage and grant the build role only the access it needs.

### Exercise 4: add a production safeguard

**Question:** What is one way to prevent an unreviewed change from immediately reaching production?

**Answer:** Require code review, a successful test stage, and an approval or controlled promotion step before production deployment.

## Solved coding challenge: validate build stages

This Python example checks that a simple pipeline definition includes build and test steps before deploy.

```python
stages = ["source", "build", "test", "deploy"]

required_before_deploy = ["build", "test"]

deploy_index = stages.index("deploy")
missing = [
    stage for stage in required_before_deploy
    if stage not in stages[:deploy_index]
]

if missing:
    print("Missing before deploy:", ", ".join(missing))
else:
    print("Build and test happen before deploy")
```

**Output:**

```text
Build and test happen before deploy
```

The program verifies ordering for a small list. A production pipeline should also validate identity permissions, artifact integrity, environment separation, approval rules, and rollback behavior.

## Key takeaways

- CodeBuild runs repeatable build and test instructions.
- CodePipeline coordinates actions and artifacts across delivery stages.
- Build instructions and generated artifacts should be reviewed and restricted.
- Use least-privilege roles and managed secret storage.
- Add safeguards before production and verify deployment and rollback paths.

## References

- [AWS CodeBuild User Guide](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html)
- [AWS CodePipeline User Guide](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)
