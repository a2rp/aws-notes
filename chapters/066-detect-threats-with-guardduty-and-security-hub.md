# Chapter 066 - Detect Threats with GuardDuty and Security Hub

## What you will learn

In this chapter, you will learn how AWS helps you notice suspicious activity and review security problems across resources. You will see where Amazon GuardDuty and AWS Security Hub CSPM fit, how to read a finding, and how to respond safely.

## Why threat detection matters

A secure configuration lowers risk, but it cannot guarantee that every credential, server, or application will always behave as expected. A key could be exposed, a machine could be compromised, or a resource could be changed by mistake. Threat detection looks for signals that deserve investigation.

Think of a home alarm system. A door sensor does not prove that a burglar is inside. It tells you that an unusual event happened and gives you a reason to check. A security finding works in a similar way: it is evidence to investigate, not a final verdict by itself.

## Amazon GuardDuty

Amazon GuardDuty analyzes supported account activity and data sources to detect behavior that may indicate a threat. Depending on enabled protection plans and supported resources, it can help identify patterns such as unusual API activity, suspicious network connections, or signs of malware.

GuardDuty produces findings. A finding commonly describes:

- The type of activity detected.
- The account and Region where it appeared.
- The resource involved, such as an IAM principal or an instance.
- When it was first and most recently observed.
- A severity and additional context that can guide investigation.

A finding is not the same as proof of compromise. Validate the event with logs, resource ownership, recent changes, and expected workload behavior.

### Example: unusual API activity

Suppose an IAM role normally reads objects from one application bucket. A finding reports an unusual sequence of API calls from that role.

A careful response is to identify the role and its owner, inspect the relevant CloudTrail events, confirm whether a deployment or scheduled task explains the calls, and then contain access if the activity remains suspicious. Avoid deleting resources before preserving evidence.

### Example: unexpected network behavior

Suppose an EC2 instance begins making connections that do not match its normal job. Review the instance owner, recent deployments, process and network evidence available to your team, and the relevant flow or activity logs. If the signal is credible, isolate the instance using an approved response procedure while keeping evidence available for analysis.

## AWS Security Hub CSPM

Security Hub CSPM helps organize security posture information. It can run checks against enabled security standards and controls, show configuration issues, and receive or consolidate findings from supported AWS security services.

For example, one service may report suspicious activity while another reports a storage configuration that is too open. Security Hub CSPM provides a place to review findings and posture information together. It does not replace investigating each finding or fixing the underlying resource.

### GuardDuty and Security Hub CSPM together

- GuardDuty focuses on detecting potential threats from supported activity and data.
- Security Hub CSPM focuses on security posture checks and a consolidated view of supported findings.
- CloudTrail helps answer which API actions occurred and which identity made them.
- CloudWatch and EventBridge can help route alerts into an operational response process.

These services complement one another. None automatically makes every account secure.

## A beginner-friendly finding workflow

1. **Triage**: note the finding type, severity, account, Region, resource, and time.
2. **Confirm ownership**: find the service owner and learn what the resource is expected to do.
3. **Gather evidence**: inspect related CloudTrail events, application logs, network records, and recent changes.
4. **Assess impact**: determine whether access, data, or service availability may be at risk.
5. **Contain carefully**: follow the team's incident procedure. Examples include disabling a compromised access key or restricting a network path.
6. **Recover**: restore a known-good configuration or replace a compromised resource when appropriate.
7. **Document and improve**: record the timeline, decision, evidence, and preventive follow-up.

Do not ignore a finding only because the service is working. Also do not assume every finding is an attack. Use context and evidence.

## Sample finding record

A small team can keep a record like this:

```text
Finding: Unusual object access by an application role
Account and Region: training account, selected Region
Resource: application-read-role
Observed: 14:05 UTC
Expected behavior: read objects from the public-catalog prefix
Evidence checked: API event history and application deployment log
Assessment: access came from a new deployment, but the requested prefix was broader than intended
Action: restrict the role policy and review the deployment change
Follow-up: add a test for allowed object prefixes
```

The times and names above are fictional examples. In real work, preserve the actual evidence and follow the organization's incident process.

## Safe practice ideas

- Use sample findings in a dedicated learning account to practice reading the fields.
- Review the finding description and related resource before making changes.
- Confirm which Regions and accounts are covered by your monitoring setup.
- Decide who receives urgent findings and who is responsible for follow-up.
- Track repeated posture issues so teams can fix their cause, not just close each alert.

Enabling security services and optional protection plans may incur charges. Check your account's pricing and permissions before enabling them. Do not run simulated attacks against systems you do not own or have explicit permission to test.

## Exercise 1: choose the right service

**Question:** A team wants to detect suspicious activity involving its AWS resources. Which service is designed for threat detection?

**Answer:** Amazon GuardDuty. It analyzes supported activity and produces findings about potential threats. A finding still needs investigation.

## Exercise 2: distinguish a finding from a conclusion

**Question:** A high-severity finding appears for a production instance. Can you state immediately that the instance is compromised?

**Answer:** No. Treat the finding as an urgent signal. Check the resource, time, related events, expected workload, and available evidence. Then follow the response plan.

## Exercise 3: posture or threat signal

**Question:** A storage bucket is configured with an overly broad access policy. Is this primarily a posture issue or a threat detection finding?

**Answer:** It is a security posture issue. Security Hub CSPM can report controls related to resource configuration. If suspicious use of the bucket is also detected, GuardDuty or other evidence may provide a separate threat signal.

## Exercise 4: plan your first response

**Question:** A finding names an IAM role and shows unexpected API activity. Name three useful first checks.

**Answer:** Confirm the role owner and expected purpose, inspect relevant CloudTrail events for the exact actions and time, and check recent deployments or scheduled jobs. Then decide whether containment is needed.

## Solved coding challenge: summarize security findings

The following Python function accepts a simplified list of findings and returns the items that need immediate review. It uses a local sample only and does not connect to AWS.

```python
findings = [
    {"id": "F-101", "severity": "LOW", "resource": "dev-bucket"},
    {"id": "F-102", "severity": "HIGH", "resource": "prod-instance"},
    {"id": "F-103", "severity": "MEDIUM", "resource": "test-role"},
]

urgent_levels = {"HIGH", "CRITICAL"}
urgent = []

for finding in findings:
    if finding["severity"] in urgent_levels:
        urgent.append(finding)

for finding in urgent:
    print(f"Review {finding['id']} for {finding['resource']}")
```

**Output:**

```text
Review F-102 for prod-instance
```

The loop examines every record, compares its severity to the urgent set, and keeps only high-priority items. A real response process also considers account, Region, finding type, resource owner, and evidence. Severity alone should not trigger an unreviewed destructive action.

## Key takeaways

- GuardDuty detects potential threats and represents them as findings.
- Security Hub CSPM helps assess security posture and consolidate supported findings.
- A finding is a signal to investigate, not automatic proof of an incident.
- Confirm ownership, gather evidence, contain carefully, and document decisions.
- Monitoring works best when every finding has a clear owner and response path.

## References

- [What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
- [What is AWS Security Hub?](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)
