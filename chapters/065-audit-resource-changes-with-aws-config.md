# Chapter 065 - Audit Resource Changes with AWS Config

## What AWS Config does

AWS Config records configuration details for supported AWS resources and tracks changes over time. It can help answer questions such as what a resource looked like before a change, which related resource changed, and whether current configuration matches a defined rule.

AWS Config is different from CloudTrail. CloudTrail records activity such as API calls. AWS Config records resource configuration state and evaluates that state against rules. Using both can connect an action with the resulting configuration change.

## Configuration rules

A Config rule checks whether resources meet a condition. For example, a rule might flag storage that does not meet an encryption requirement or a security group with an overly broad inbound rule. Rules can be managed or custom, and evaluation timing depends on the rule type and configuration.

A noncompliant result is a signal to investigate. Confirm that the rule matches the actual policy and that exceptions are documented. Automated remediation can be useful but should be tested because it may change or disrupt resources.

## Aggregation and cost

An aggregator can combine configuration data from multiple accounts and Regions for centralized review. Configuration recording and rule evaluations can incur charges. Select the resource types and rules that support the organization's goals, and monitor usage.

## Example review flow

1. A rule reports that a resource is noncompliant.
2. The owner checks the current resource and the policy requirement.
3. CloudTrail helps identify the API activity that caused a change.
4. The owner remediates or documents an approved exception.
5. The rule reevaluates the resource and records the new status.

## Exercises with answers

### 1. What is the difference between CloudTrail and AWS Config?

**Answer:** CloudTrail records account activity and API events. AWS Config records resource configuration state and evaluates it against rules.

### 2. Does a noncompliant status automatically prove a security incident?

**Answer:** No. It means a resource did not satisfy a configured rule. Investigate the condition, policy, change history, and potential impact.

### 3. Why test automatic remediation before applying it broadly?

**Answer:** It can modify or disrupt resources. Test behavior, scope, and rollback in a controlled environment.

### 4. What does an aggregator help with?

**Answer:** It centralizes configuration data from multiple accounts and Regions for review.

## Solved coding challenge: summarize compliance results

Write a Python function that counts compliant and noncompliant resources.

~~~python
resources = [
    {"id": "bucket-a", "compliant": True},
    {"id": "group-b", "compliant": False},
    {"id": "role-c", "compliant": True},
]

compliant = sum(1 for resource in resources if resource["compliant"])
noncompliant = len(resources) - compliant
print(f"compliant={compliant}, noncompliant={noncompliant}")
~~~

**Expected output:**

~~~text
compliant=2, noncompliant=1
~~~

This summary counts a provided list. A real compliance report should retain rule identifiers, evaluation time, resource type, evidence, exceptions, and remediation status.

## Key takeaways

AWS Config tracks resource configuration and evaluates it against rules. Pair it with activity logs for context, review exceptions, test remediation, and monitor recording and evaluation costs.

## References

- [What is AWS Config?](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)
- [AWS Config rules](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config.html)
