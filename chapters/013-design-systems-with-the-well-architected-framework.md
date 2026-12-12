# Chapter 013 - Design Systems with the Well-Architected Framework

## Why use a framework

A cloud architecture has trade-offs. A design can be inexpensive but hard to recover, or highly resilient but too costly for a small experiment. The AWS Well-Architected Framework gives teams a consistent way to review workloads, find risks, and plan improvements. It is a review aid, not an automatic guarantee of security or quality.

The framework is organized around six pillars:

1. **Operational excellence:** operate, observe, and improve the workload.
2. **Security:** protect identities, systems, data, and assets.
3. **Reliability:** recover from failures and meet expected behavior.
4. **Performance efficiency:** use resources effectively as demand and technology change.
5. **Cost optimization:** deliver value while managing spending.
6. **Sustainability:** reduce unnecessary resource use and environmental impact.

Do not optimize one pillar in isolation. A design decision may affect several pillars at once.

## Review a workload, not just a diagram

Before reviewing, define what the system is for:

- Who are its users?
- What must it do?
- What is the impact if it is unavailable?
- What data does it handle?
- What are its response-time and recovery goals?
- What is the budget and expected traffic?

Then assess each pillar with questions. For example, security questions include how identities are controlled and how data is protected. Reliability questions include how a component failure is detected and recovered. Cost questions include whether resources are sized for actual demand.

## Example: book club site review

The site has a public catalog and private member reviews.

- **Operational excellence:** Are deployments repeatable? Are logs and alerts reviewed?
- **Security:** Can members read only their own private information? Are privileged actions protected?
- **Reliability:** What happens if an application instance or AZ fails?
- **Performance efficiency:** Are images delivered efficiently? Is the database sized appropriately?
- **Cost optimization:** Are test resources removed? Are storage and logs retained only as needed?
- **Sustainability:** Are idle resources shut down and capacity matched to demand?

The review should produce actions with owners and deadlines, not just scores.

## Example: prioritize improvements

Suppose a training application is used by five people, stores no sensitive data, and can be unavailable overnight. The team may accept a simple single-Region design for a practice environment, while still enforcing identity security and backups for important work. A payment service with strict uptime needs would have different priorities and recovery goals.

This is a trade-off based on business impact, not a universal template. Security and operational discipline remain important even when other goals are relaxed.

## A lightweight review worksheet

| Pillar | Question | Evidence | Next action |
| --- | --- | --- | --- |
| Operations | Can the team detect failed requests? | Alarm and runbook | Test alert path |
| Security | Who can change production? | Role and access review | Remove unused access |
| Reliability | What happens after an AZ issue? | Recovery design | Run a failure exercise |
| Performance | Does capacity match usage? | Metrics over time | Right-size after observing |
| Cost | Which resources are idle? | Cost report and inventory | Remove unused test resources |
| Sustainability | Is provisioned capacity needed? | Usage and schedule | Automate shutdown where safe |

## Exercises with answers

### 1. Name all six pillars.

**Answer:** Operational excellence, security, reliability, performance efficiency, cost optimization, and sustainability.

### 2. Why should a review start with workload requirements?

**Answer:** Requirements such as users, data sensitivity, availability, recovery, latency, and budget determine which trade-offs are acceptable.

### 3. Is a framework review a guarantee that an architecture has no risks?

**Answer:** No. It helps identify and prioritize questions and improvements. Teams must validate the design, test it, and revisit it as the workload changes.

### 4. A system has no alert when requests fail. Which pillar is directly implicated?

**Answer:** Operational excellence, because the team needs operational visibility. Reliability is also affected because failures may go undetected.

## Solved coding challenge: track review actions

Write a small Python program that prints review actions that are not yet complete.

~~~python
actions = [
    {"pillar": "Security", "task": "review production roles", "done": False},
    {"pillar": "Cost", "task": "remove unused test disk", "done": True},
    {"pillar": "Reliability", "task": "test recovery procedure", "done": False},
]

for action in actions:
    if not action["done"]:
        print(f"{action['pillar']}: {action['task']}")
~~~

**Expected output:**

~~~text
Security: review production roles
Reliability: test recovery procedure
~~~

The program selects incomplete actions and prints their pillar and task. A real review record should also contain an owner, due date, evidence, and status history.

## Key takeaways

Use the six pillars to ask consistent questions about a workload. Start with goals and constraints, gather evidence, prioritize risks, assign actions, and repeat the review as the system evolves.

## References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [AWS Well-Architected Tool](https://docs.aws.amazon.com/wellarchitected/latest/userguide/intro.html)
