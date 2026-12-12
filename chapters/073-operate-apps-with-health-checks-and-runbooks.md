# Chapter 073 - Operate Apps with Health Checks and Runbooks

## What you will learn

This chapter covers health checks, operational runbooks, and readiness for routine incidents. You will learn the difference between a process that is alive and one that can serve users, how to write useful response steps, and how to rehearse them.

## Health checks

A health check is a signal about whether a component can perform its role. It may be used by a load balancer, an orchestrator, or a monitoring system. A check should be simple, fast, and meaningful.

Common types include:

- **Liveness check**: is the process running and able to continue?
- **Readiness check**: should this instance receive new work right now?
- **Dependency check**: can the service reach a required dependency?

A liveness check should not fail merely because a temporary downstream dependency is unavailable. If every instance restarts whenever one database has a brief problem, the system can become less stable. Readiness checks should reflect whether an instance can safely handle requests.

## Avoid fragile health checks

A health endpoint should not perform expensive work or expose internal details to the public. It should have a clear timeout and predictable response. Decide which dependencies are essential and which can fail without making the whole service unavailable.

For a web API, a basic liveness check might confirm the process is running. A readiness check might confirm that required configuration is loaded and the service can accept requests. A deeper diagnostic endpoint can be restricted to internal operators.

## What is a runbook?

A runbook is a practical set of steps for a repeatable operational task. It helps responders act consistently when they may be under pressure. A good runbook is short enough to use and detailed enough to prevent risky guessing.

Useful sections include:

- Purpose and symptoms that indicate when to use it.
- Owner and escalation contact.
- Dashboards, logs, and metrics to inspect.
- Safe diagnostic steps and expected results.
- Approved mitigation steps and warnings.
- Verification and recovery instructions.
- Rollback steps and links to internal systems, if used by the team.
- Last review date and change history.

For these learning notes, examples avoid external references. In a real team runbook, include the internal systems and contacts operators actually need.

## Sample runbook: elevated API errors

**When to use:** The API error rate is above its service threshold for several periods.

1. Confirm the time range, affected environment, and whether customers are impacted.
2. Check request volume, error rate, and latency on the service dashboard.
3. Inspect recent application logs using a request identifier where available.
4. Review recent deployments and changes to dependencies.
5. If a known bad deployment is implicated, follow the approved rollback process.
6. Confirm that errors return to normal and successful requests recover.
7. Record the incident timeline and create follow-up tasks.

Do not restart every component as a first response. Gather enough evidence to choose an action that addresses the likely cause.

## Operational readiness

Before an application goes live, check that:

- Each service has a named owner.
- Metrics, logs, and alerts are configured and tested.
- Health checks have safe timeouts and appropriate meaning.
- Backups and recovery steps are understood.
- Deployment and rollback procedures have been rehearsed.
- Access is granted only to the people and roles that need it.
- The team knows how to escalate an urgent incident.

## Exercises

### Exercise 1: liveness or readiness

**Question:** A process is running, but it has not loaded required configuration and cannot accept requests. Which check should keep it from receiving traffic?

**Answer:** A readiness check. Liveness should answer whether the process can continue running, while readiness determines whether it should receive work.

### Exercise 2: avoid restart loops

**Question:** Every application instance restarts whenever a database is briefly unavailable. Why might this make the incident worse?

**Answer:** The service may lose healthy processes and create a restart loop even though the database is the actual dependency problem. Health checks should be designed so transient dependency failure does not cause harmful cascading restarts.

### Exercise 3: runbook contents

**Question:** Name three useful items in a runbook for elevated errors.

**Answer:** The relevant dashboard, steps to inspect recent logs or deployments, and an approved mitigation or rollback procedure. An owner and verification steps are also useful.

### Exercise 4: verify a recovery

**Question:** After a rollback, what evidence should the responder check?

**Answer:** Confirm that error rate and latency return to expected levels, successful requests recover, and the affected service is stable for an appropriate observation period.

## Solved coding challenge: evaluate readiness safely

This local Python function models a simple readiness decision. It does not perform real health checks or connect to AWS.

```python
def is_ready(config_loaded, dependency_required, dependency_available):
    if not config_loaded:
        return False
    if dependency_required and not dependency_available:
        return False
    return True

checks = [
    (True, True, True),
    (False, True, True),
    (True, False, False),
]

for config, required, available in checks:
    print(is_ready(config, required, available))
```

**Output:**

```text
True
False
True
```

The third case is ready because the dependency is optional for this service's core operation. Real applications should define required dependencies deliberately, use short timeouts, and avoid returning sensitive diagnostic details to public callers.

## Key takeaways

- Liveness asks whether a process can continue; readiness asks whether it should receive work.
- Health checks should be fast, reliable, and aligned with the service's actual role.
- Runbooks give responders tested steps, owners, and verification criteria.
- Avoid reflexive restarts and untested changes during an incident.
- Rehearse health checks, alerts, rollback, and recovery before launch.

## References

- [AWS Well-Architected Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)
- [AWS Systems Manager Automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html)
