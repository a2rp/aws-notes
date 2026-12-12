# Chapter 077 - Plan CI/CD Releases and Deployment Strategies

## What you will learn

This chapter explains continuous integration and continuous delivery, then compares common deployment strategies. You will learn how to choose a safe release approach, prepare rollback, and verify that a change is healthy after deployment.

## CI and CD in simple terms

**Continuous integration (CI)** means developers frequently combine changes into a shared codebase and automatically build and test them. It helps catch integration problems early.

**Continuous delivery** means tested changes are kept ready for release through an automated process, with a deliberate decision before production when needed. **Continuous deployment** goes further by automatically releasing every change that passes the required checks.

Teams choose the level of automation that fits the risk, customer needs, and review requirements.

## Common deployment strategies

### Rolling deployment

Replace instances gradually. Some capacity runs the old version while other capacity runs the new version. This can reduce disruption, but both versions may operate at the same time, so data and APIs must remain compatible during the transition.

### Blue-green deployment

Keep two environments. One serves users while the other receives and is tested with the new version. Traffic is switched when the new environment is ready. This can make rollback quick, but requires capacity and careful handling of data changes.

### Canary deployment

Send a small portion of traffic to the new version, observe results, then increase traffic if healthy. This can limit impact, but requires reliable metrics and a way to route traffic gradually.

### All-at-once deployment

Replace the running version in one step. This is simple for some environments but can cause downtime or a larger impact if the new version is faulty.

No strategy removes the need for testing, monitoring, and recovery planning.

## Database and API compatibility

Applications and databases often cannot be updated atomically. A safe pattern is to make backward-compatible changes first, deploy code that supports both old and new structures, migrate data, then remove obsolete fields in a later release. This is sometimes described as an expand-and-contract approach.

For example, add a new optional field before requiring it. Deploy code that can read both old and new records. Populate the field gradually, then make it required after all writers and records are updated.

## Plan rollback and verification

Before release, decide:

- What metric or customer signal indicates success or failure?
- How long will the team observe the release?
- Who can stop or reverse the rollout?
- Is the previous artifact available and known to work?
- Are database changes backward compatible?
- Will rollback restore code only, or also data and configuration?

A rollback is not always a simple version switch. A one-way data migration may require a separate recovery plan.

## Example release gate

A service could require all of the following before traffic increases:

- Unit and integration tests pass.
- Security and dependency checks pass.
- The new version starts and passes readiness checks.
- Error rate and latency stay within defined limits during a canary period.
- An owner is available to respond.

The release should stop automatically or manually if these conditions fail, according to the team's design.

## Exercises

### Exercise 1: distinguish delivery and deployment

**Question:** What is the practical difference between continuous delivery and continuous deployment?

**Answer:** Continuous delivery keeps validated changes ready for release, often with a deliberate approval. Continuous deployment automatically releases changes that pass the required checks.

### Exercise 2: pick a low-risk rollout

**Question:** A team wants to limit the number of users exposed to a new version at first. Which strategy fits?

**Answer:** A canary deployment, where a small amount of traffic is sent to the new version and increased after healthy results.

### Exercise 3: find a rollback risk

**Question:** A release removes a database field immediately, while the previous application version still reads it. What risk exists?

**Answer:** Rolling back the application may fail because the old version expects a field that no longer exists. Make schema changes backward compatible and remove old fields in a later step.

### Exercise 4: define success

**Question:** Why should a release plan include error rate and latency checks?

**Answer:** They provide observable signals about whether users are experiencing failures or delays. Passing build tests alone does not prove the deployed system behaves correctly.

## Solved coding challenge: simulate a canary gate

This Python example decides whether a canary should continue based on an error-rate threshold.

```python
observed_error_rates = [0.8, 1.1, 1.4]
maximum_allowed = 2.0

if all(rate <= maximum_allowed for rate in observed_error_rates):
    print("Canary healthy: consider increasing traffic")
else:
    print("Stop rollout and investigate")
```

**Output:**

```text
Canary healthy: consider increasing traffic
```

The sample assumes every rate uses the same unit and observation window. A real rollout should use adequate traffic, compare with a baseline, include latency and availability signals, and define an automatic or human stop condition.

## Key takeaways

- CI tests integrated changes frequently; delivery prepares changes for release; deployment may release automatically.
- Rolling, blue-green, canary, and all-at-once strategies have different tradeoffs.
- Keep application and database changes compatible during transitions.
- Define success signals, observation time, owner, and rollback before release.
- Increase traffic only when evidence shows the new version is healthy.

## References

- [AWS CodeDeploy deployment configurations](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-configurations.html)
- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
