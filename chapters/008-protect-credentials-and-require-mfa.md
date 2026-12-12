# Chapter 008 - Protect Credentials and Require MFA

## Credentials are keys to your resources

A credential proves an identity or grants access. Examples include passwords, access keys, session tokens, MFA devices, private SSH keys, and database passwords. If someone obtains a credential, they may be able to act as its owner.

Treat credentials as secrets:

- Never commit them to source control, notes, screenshots, or public issue trackers.
- Do not place access keys directly in application code.
- Do not send passwords or one-time codes through chat.
- Use temporary credentials and roles where supported.
- Rotate or revoke a credential promptly if it may have been exposed.
- Give each person their own sign-in and review access regularly.

## Multi-factor authentication

MFA combines the password with another proof, such as a hardware security key or a time-based code from an authenticator. It reduces the impact of a stolen password, although it does not make phishing or account recovery risks disappear.

Enable MFA for privileged identities, especially the root user and administrators. Keep recovery methods secure and test that authorized administrators know the approved recovery process. Never approve an unexpected sign-in request.

## Temporary and long-lived credentials

A long-lived access key remains useful until it is disabled, deleted, or otherwise invalidated. A temporary session credential expires and is generally a better fit for interactive sessions and workload access.

For applications, use a supported role or identity provider integration. For local development, use an approved named profile or authentication flow. Avoid copying keys into shell commands that might be saved in terminal history.

## Example: safe credential handling

~~~text
Unsafe source file:
AWS_SECRET_ACCESS_KEY = "actual-secret-value"

Safer source file:
# The SDK obtains credentials from the configured identity provider or role.
~~~

The safe example intentionally contains no key. If a key was accidentally committed, deleting the line in a later commit is not enough because the secret remains in repository history. Revoke or rotate the credential, inspect usage, and follow the organization's incident process.

## Example: development versus production access

A developer should use a temporary development role with access only to test resources. A production deployment role should be separate, tightly scoped, and assumed only by the approved deployment process. This reduces the chance that a local experiment can modify production.

## Credential exposure response

If a secret may have leaked:

1. Revoke or rotate it immediately using the approved process.
2. Check recent activity for unexpected use.
3. Identify where the secret was stored or copied.
4. Remove it from active files and systems, then address repository history if applicable.
5. Notify the responsible security or operations contact.
6. Replace the long-lived secret with a safer temporary credential pattern.

Do not wait for proof of misuse before containing an exposed credential.

## Exercises with answers

### 1. Why are temporary credentials usually safer for a workload than a permanent key in code?

**Answer:** They expire and can be supplied by a role or identity provider without embedding a durable secret in the application source.

### 2. Is MFA a replacement for a unique password?

**Answer:** No. MFA adds another factor. Keep the password unique and secure as well.

### 3. You discover a secret in a public code repository. What is the first priority?

**Answer:** Revoke or rotate the credential and investigate its use. Removing the text from the newest file does not invalidate the exposed key or erase prior history.

### 4. Should an unexpected MFA prompt be approved to make it go away?

**Answer:** No. Deny or ignore it and report it through the approved account-security process.

## Solved coding challenge: detect likely secrets before saving

Build a simple demonstration that flags suspicious variable names in a code snippet. This is only a teaching example; it is not a complete secret scanner.

~~~python
source = '''
region = "ap-south-1"
aws_secret_access_key = "example-placeholder"
'''

suspicious_terms = ["secret", "password", "token", "access_key"]
for number, line in enumerate(source.splitlines(), start=1):
    lowered = line.lower()
    if any(term in lowered for term in suspicious_terms):
        print(f"Review line {number}: possible credential material")
~~~

**Expected output:**

~~~text
Review line 3: possible credential material
~~~

The program searches for suspicious words and reports a line for human review. It can produce false positives and miss secrets with unexpected names. Use approved secret scanning and never rely on this toy check alone.

## Key takeaways

Use named access, MFA, least privilege, and temporary credentials. Keep secrets out of source code and shared notes. If a credential is exposed, revoke it quickly and investigate possible use.

## Further reading

- [Official documentation](https://docs.aws.amazon.com/) - consult the primary documentation for this chapter topic and current details.
