# Chapter 034 - Encrypt S3 Data and Manage Keys

## Why encryption matters

Encryption transforms readable data into ciphertext that requires an authorized key or service operation to recover. It helps protect confidentiality if storage media or traffic is accessed outside the intended path. Encryption does not replace permissions, monitoring, or application security.

For S3, distinguish:

- **Encryption at rest:** protects stored object data.
- **Encryption in transit:** protects data while it travels between clients and the service, typically through TLS.
- **Key management:** controls who can use, administer, rotate, and audit encryption keys.

## Server-side encryption choices

S3 automatically encrypts new objects at rest by default with S3-managed encryption keys (SSE-S3). Other options include server-side encryption with AWS KMS keys (SSE-KMS), dual-layer SSE-KMS, and customer-provided keys for specialized use cases.

SSE-KMS can provide additional control and audit visibility through KMS, but it introduces key permissions, request behavior, quotas, and possible charges. The identity accessing an encrypted object must be permitted by both the storage access controls and the KMS key policy or grants.

## Default encryption is not retroactive

Changing a bucket's default encryption setting affects new uploads. It does not automatically re-encrypt existing objects. To change existing object encryption, use a planned copy or re-encryption process and verify the result.

## Protect keys

A key policy determines who can use or administer a KMS key. Separate key administration from routine data access where practical. Avoid giving broad key-management actions to application roles. Plan what happens if a key is disabled or scheduled for deletion, because data encrypted under that key may become unavailable.

Do not store customer-managed encryption keys beside the data they protect. For services that manage server-side encryption, let the service handle cryptographic operations according to the configured policy.

## Example: enforce TLS for requests

An organization can use policy conditions to deny insecure transport. Such a policy must be reviewed carefully so it does not block legitimate service integrations. The goal is to require encrypted connections, not to expose data in order to test the policy.

## Example: access requires two permissions

A report-reader role requests an object encrypted with a customer-managed KMS key. The request can fail if either:

- The S3 identity or bucket policy does not allow `GetObject`.
- The role is not allowed to use the KMS key for decryption, or the key policy does not permit the role.

Check both layers rather than granting broad storage and key permissions.

## Exercises with answers

### 1. What is the difference between encryption at rest and encryption in transit?

**Answer:** At-rest encryption protects stored data. In-transit encryption protects data while it moves across a network connection.

### 2. Does changing bucket default encryption re-encrypt objects that were already stored?

**Answer:** No. The new default applies to new uploads. Existing objects need a separate planned re-encryption process.

### 3. Why can an identity with S3 read permission still fail to read an SSE-KMS object?

**Answer:** It may not have permission to use the KMS key, or the key policy may not allow the identity.

### 4. Does encryption replace S3 access policies?

**Answer:** No. Encryption and authorization solve different problems. Both must be configured.

## Solved coding challenge: choose an encryption approach

Create a basic helper that maps a requirement to a starting approach.

~~~python
def encryption_choice(requirement):
    options = {
        "basic object encryption": "SSE-S3 default encryption",
        "audited key control": "evaluate SSE-KMS and key permissions",
        "secure network transfer": "require TLS in transit",
    }
    return options.get(requirement, "review the data protection requirement")

print(encryption_choice("audited key control"))
print(encryption_choice("secure network transfer"))
~~~

**Expected output:**

~~~text
evaluate SSE-KMS and key permissions
require TLS in transit
~~~

The helper suggests areas to evaluate, not a final compliance decision. A real design considers data classification, threat model, costs, key ownership, service integration, and recovery requirements.

## Key takeaways

S3 encrypts new objects at rest by default, and you can choose stronger key-control options when needed. Protect transport with TLS, restrict key use, and remember that changing defaults does not re-encrypt existing data.

## References

- [Using server-side encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingEncryption.html)
- [Protecting data in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.html)
