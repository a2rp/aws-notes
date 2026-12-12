# Chapter 005 - Create and Secure an AWS Account

## Start with a protected account

An AWS account is a boundary for resources, identity, billing, and many security settings. Treat access to it like access to a production control room. A mistake can expose data, disrupt applications, or create charges.

During sign-up, provide accurate account and contact details, select the appropriate account type, and review the current billing and service terms. The signup flow and available account plans can change, so read the options shown in your own account rather than relying on old screenshots.

## Protect the root user

The root user is the original identity for an account and has broad authority. It is not an everyday administrator identity.

A safe baseline:

1. Use a long, unique password stored in a trusted password manager.
2. Enable multi-factor authentication (MFA) for the root user.
3. Do not create root access keys for routine automation.
4. Keep recovery and contact information current.
5. Use a separate administrative identity for normal account work.
6. Review account security settings regularly.

MFA asks for an additional proof, often a time-based code or security key, in addition to the password. Protect the second factor and recovery process. Do not share one-time codes with anyone.

## Create a working administrator carefully

Use the identity service to create a named administrator identity or, preferably where available, use a centrally managed identity and temporary role sessions. Avoid sharing one login among a team. Named access improves accountability because actions can be tied to an identity.

An administrator can change important settings. Use administrative access only when needed. For routine application work, use a narrower role that grants only the required actions.

## Set up billing visibility early

Before launching resources:

- Review the billing dashboard and available usage details.
- Set a budget alert at a level appropriate for your practice.
- Add a billing contact that someone checks.
- Understand which resources may continue to incur charges while idle.
- Know how to locate and delete resources you create.

Budget alerts notify you; they do not always stop spending. Check current prices and account-specific offers before use. Avoid relying on a free allowance as the only cost protection.

## Example: safe learning account plan

For a practice account, write down:

~~~text
Account owner: named account contact
Root MFA: enabled
Routine access: individual identity or role session
Budget alert: configured and monitored
Credentials: never stored in notes or source code
Temporary resources: tagged and removed after practice
~~~

This checklist is a plan, not a substitute for configuring and verifying each setting in the account.

## Example: split daily and emergency access

A developer uses a limited role to read logs and deploy to a test environment. A separate administrator identity can manage account-level settings, but is used only for those tasks. If a deployment task does not need permission to delete the billing configuration, the deployment identity should not receive that permission.

## Exercises with answers

### 1. Why should the root user not be used for everyday work?

**Answer:** It has broad authority, so routine mistakes or compromised credentials can have a larger impact. Separate named identities and limited roles reduce exposure and improve accountability.

### 2. Does an MFA code replace a strong password?

**Answer:** No. MFA adds another factor. Continue to use a unique, strong password and protect both factors.

### 3. Will a budget alert automatically stop all resources when spending reaches its threshold?

**Answer:** Usually it is an alerting mechanism, not an automatic spending cap. Monitor alerts and use separate controls to limit or shut down resources when appropriate.

### 4. Name two details to verify before creating a practice resource.

**Answer:** Its expected charges and how to remove it. Also confirm the account, Region, permissions, and whether it stores data you need to retain.

## Solved coding challenge: review an account checklist

Write a program that reports missing baseline controls from a dictionary.

~~~python
account = {
    "root_mfa": True,
    "budget_alert": False,
    "shared_login": False,
    "cleanup_plan": True,
}

checks = {
    "root_mfa": "Enable MFA for the root user",
    "budget_alert": "Configure and monitor a budget alert",
    "shared_login": "Replace shared logins with named access",
    "cleanup_plan": "Document how to remove practice resources",
}

for key, recommendation in checks.items():
    if not account[key]:
        print(f"Review: {recommendation}")
~~~

**Expected output:**

~~~text
Review: Configure and monitor a budget alert
~~~

The program loops through the recommendations and prints the ones whose values are false. In a production checklist, represent status explicitly and validate that every expected key exists before running the review.

## Key takeaways

Secure the root identity with a unique password and MFA, avoid routine root use, use named and limited access, and establish billing visibility before creating resources. An alert is useful, but active monitoring and cleanup are still required.

## Further reading

- [Official documentation](https://docs.aws.amazon.com/) - consult the primary documentation for this chapter topic and current details.
