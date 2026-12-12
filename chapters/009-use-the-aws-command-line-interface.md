# Chapter 009 - Use the AWS Command Line Interface

## What the CLI is

The AWS Command Line Interface (CLI) lets you inspect and manage AWS services from a terminal. It is useful for repeatable tasks, scripts, and quick checks. A command usually names a service, an operation, and options:

~~~text
aws <service> <operation> [options]
~~~

For example, `aws sts get-caller-identity` asks which identity the current credentials represent. A command can change real resources, so understand its effect before running it.

## Install and verify

Install a current supported AWS CLI version using the official installation method for your operating system. Then open a new terminal and check:

~~~text
aws --version
~~~

The command prints the installed CLI version. If the terminal cannot find `aws`, check the installation and PATH settings, then open a new terminal.

## Configure access safely

Prefer a supported single sign-on flow or temporary role credentials. A common profile setup uses:

~~~text
aws configure sso
aws sso login --profile study
~~~

The setup prompts for identity-provider and role details. Use values provided by your organization. Do not invent account identifiers or copy secrets from another person's profile.

After login, confirm the active identity:

~~~text
aws sts get-caller-identity --profile study
~~~

Check the returned account and principal before running commands that modify resources. A profile name is only a local label; it does not itself grant permissions.

## Profiles and Regions

A profile stores local configuration for an access context. You can pass it explicitly:

~~~text
aws s3 ls --profile study --region ap-south-1
~~~

A command can use a profile default Region or a `--region` option. Make the Region explicit when you are unsure. Some operations are global or have different scope, so check the service behavior.

Useful inspection commands include:

~~~text
aws configure list --profile study
aws sts get-caller-identity --profile study
~~~

Do not paste credential output into a public issue or notes file. The CLI may use a credential provider chain that includes environment variables, profiles, roles, or other configured sources. An unexpected environment variable can cause a command to use a different identity than expected.

## Read before changing

For a command you have not used:

1. Read its help output with `aws <service> <operation> help` or the CLI's built-in help option.
2. Identify whether it reads, creates, updates, or deletes resources.
3. Confirm account, Region, profile, and target resource.
4. Estimate cost and data impact.
5. Use a non-production environment for practice.

A list command may be harmless, while a delete or update command can be disruptive. Avoid pasting a multi-line script when you do not understand each line.

## Example: inspect a bucket list

~~~text
aws s3 ls --profile study
~~~

This asks the service for buckets visible to the current identity. It does not list objects within every bucket. If access is denied, check the identity, its permissions, the resource policy, and any organization-level controls rather than switching to administrator credentials immediately.

## Example: save command output

~~~text
aws sts get-caller-identity --profile study --output json
~~~

The `--output json` option requests JSON formatting. CLI output can be redirected to a local file, but inspect the content before sharing it because some commands can return sensitive metadata.

## Exercises with answers

### 1. What does `aws sts get-caller-identity` help you verify?

**Answer:** Which account and principal the current credential context represents.

### 2. Why should a beginner explicitly pass `--profile` while learning?

**Answer:** It makes the intended credential context visible and reduces the chance of acting through an unexpected default profile.

### 3. What should you check before running a command that modifies resources?

**Answer:** Its exact effect, identity, account, Region, target, possible cost, and data impact. Practice in a safe environment first.

### 4. A command reports access denied. Is switching to a broad administrator identity the best first fix?

**Answer:** No. Confirm the intended identity and understand which permission or policy blocks the operation. Add only the specific justified permission through the proper review process.

## Solved coding challenge: build a safe command preview

Create a Python helper that displays a read-only identity check for an explicitly named profile. It prints the command but does not execute it.

~~~python
def identity_check(profile):
    if not profile or " " in profile:
        raise ValueError("Provide one profile name")
    return f"aws sts get-caller-identity --profile {profile}"

print(identity_check("study"))
~~~

**Expected output:**

~~~text
aws sts get-caller-identity --profile study
~~~

The helper validates a simple profile label and returns a command string for inspection. A real command runner should avoid unsafe string concatenation, use a process API with separate arguments, and obtain confirmation before running commands with side effects.

## Key takeaways

The CLI makes AWS operations repeatable, but every command still uses an identity and can affect real resources. Prefer temporary sign-in flows, name the profile and Region, verify the identity, and read the operation help before making changes.

## Further reading

- [Official documentation](https://docs.aws.amazon.com/) - consult the primary documentation for this chapter topic and current details.
