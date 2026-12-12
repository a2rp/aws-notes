# Chapter 068 - Plan Secure Architectures and Incident Response

## What you will learn

This chapter combines secure system design with a practical response plan. You will learn how to reduce exposure before an incident, prepare useful evidence and contacts, and respond in a calm, repeatable way when something suspicious happens.

## Security starts with design

Security is easier when it is part of the system from the beginning. A secure design limits who can access each resource, keeps data protected, separates public entry points from private components, and records important activity.

Useful design habits include:

- Give each person and application only the permissions needed for its task.
- Put public-facing components behind controlled entry points.
- Keep databases and internal services private when they do not need public access.
- Encrypt sensitive data in transit and at rest.
- Store credentials in managed secret storage rather than source code.
- Enable logs that help answer who did what and when.
- Back up important information and practice recovery.
- Use multiple accounts or environments to separate production from learning and testing.

Security is a continuing process. Services, threats, teams, and application behavior change over time, so review the design periodically.

## Threat modeling in simple terms

Threat modeling means asking how a system could be misused and deciding which safeguards reduce the risk. Start with a small diagram and answer:

1. What data and services matter most?
2. Where can a user or system enter?
3. Which identities can access each component?
4. What could go wrong if a credential is stolen or a component is exposed?
5. What evidence would help detect and investigate that event?
6. How could the team contain the problem and restore service?

### Example: simple online store

A store has a browser-facing web app, an API, a private database, and object storage for product images.

- The browser can reach the web entry point, but should not connect directly to the database.
- The API uses a workload role with narrowly scoped permissions.
- The database accepts traffic only from the API's security group.
- Images are stored with access limited to the intended delivery path.
- Audit and application logs are retained for investigation.
- Backups are tested in a separate environment.

This design does not eliminate risk. It makes access boundaries clearer and helps limit the impact of a mistake.

## Prepare an incident response plan

An incident response plan describes how people should work when a security event is suspected. Before an incident, define:

- Who is the incident lead and who can make urgent decisions.
- How to contact security, application, infrastructure, legal, and communications teams.
- Which accounts and tools are approved for investigation.
- How to preserve logs and other evidence.
- Which containment actions are approved for common situations.
- How to restore service and verify the environment is safe.
- Where to record a timeline, decisions, and follow-up tasks.

A plan should be easy to find during an emergency. Practice it using a tabletop scenario so each person understands their role.

## A response lifecycle

### 1. Prepare

Enable appropriate logging, assign owners, protect backups, and document contacts and procedures.

### 2. Detect and analyze

Review the alert, identify affected accounts and resources, collect related activity records, and compare the behavior with what is expected. Keep a timestamped record.

### 3. Contain

Reduce ongoing risk while preserving evidence. Possible actions include disabling a suspected access key, limiting a security group rule, or isolating a compute instance. Choose actions according to the incident and approved procedure.

### 4. Eradicate and recover

Remove the cause, rebuild or restore affected components from trusted sources, rotate credentials when needed, and verify that the weakness is fixed.

### 5. Learn

Write down what happened, what worked, what caused delay, and which changes will reduce the chance or impact of recurrence.

Do not delete logs or destroy a resource before considering evidence preservation. For serious events, follow your organization's escalation and legal requirements.

## Example: exposed access key

A developer discovers that an access key may have been committed to a public code repository.

1. Notify the designated incident contact and record when the key was found.
2. Identify the key's owner and permissions without sharing the secret further.
3. Disable or revoke the key promptly using the approved process.
4. Review audit events for use of the key and determine the affected resources.
5. Replace the key with a safer credential method, such as a role or managed identity.
6. Remove the exposed secret from current code and prevent future commits with secret scanning controls.
7. Document the timeline and follow-up improvements.

Removing the key from the latest file alone is not enough. A credential may remain in repository history or have already been copied, so rotation or revocation is important.

## Exercises

### Exercise 1: identify an unsafe connection

**Question:** In the online store example, should the public browser connect directly to the database?

**Answer:** No. The browser should connect to the application entry point. The API should access the private database through a restricted path.

### Exercise 2: choose an early response action

**Question:** A credential is confirmed exposed. What is a sensible first containment step?

**Answer:** Revoke or disable the exposed credential using the approved process, then investigate its usage and replace it with a safer credential method.

### Exercise 3: preserve evidence

**Question:** Why should a team avoid immediately deleting a suspicious instance?

**Answer:** Deletion can remove useful evidence. The team should follow its response procedure, preserve available logs and evidence, and contain the instance in a controlled way when appropriate.

### Exercise 4: practice preparation

**Question:** Name three things to decide before a security incident occurs.

**Answer:** Who leads the incident, how to contact the response team, and which containment actions are approved. Logging and evidence storage should also be planned.

## Solved coding challenge: create an incident timeline

This Python example sorts a small set of event records by time and prints a readable timeline. It uses fictional local data.

```python
events = [
    {"time": "14:12", "event": "Access key disabled"},
    {"time": "14:03", "event": "Unusual API activity detected"},
    {"time": "14:08", "event": "Role owner contacted"},
]

events.sort(key=lambda item: item["time"])

for item in events:
    print(f"{item['time']} - {item['event']}")
```

**Output:**

```text
14:03 - Unusual API activity detected
14:08 - Role owner contacted
14:12 - Access key disabled
```

Sorting events makes the sequence easier to understand. A real incident record should use a consistent timezone, preserve original evidence, identify who performed each action, and avoid changing source logs.

## Key takeaways

- Secure architecture limits unnecessary access and makes boundaries visible.
- Threat modeling helps teams ask what matters, what can fail, and how to respond.
- Prepare owners, contacts, evidence handling, and approved containment actions in advance.
- Investigate with evidence, contain carefully, recover from trusted sources, and document lessons.
- Practice response procedures before an emergency.

## References

- [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
