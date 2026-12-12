# Chapter 063 - Encrypt Data with AWS Key Management Service

## What KMS manages

AWS Key Management Service (AWS KMS) creates and manages cryptographic keys used by AWS services and applications. A KMS key is a logical resource with a key policy, lifecycle, and audit history. KMS is not a general storage location for passwords or large data files.

A key policy controls which principals may administer the key or use it for cryptographic operations. IAM policies can also grant permissions, but the key policy and other applicable controls must allow the request.

## Envelope encryption

Encrypting a large file directly with a key-management API is not the usual pattern. Envelope encryption uses a data key:

1. KMS generates a data key and returns a plaintext copy plus an encrypted copy.
2. The application uses the plaintext data key to encrypt the data locally.
3. The application discards the plaintext data key from memory when finished.
4. The application stores the encrypted data key next to the ciphertext.
5. To decrypt later, the application asks KMS to decrypt the encrypted data key, then uses the plaintext data key to decrypt the data.

The encrypted data key can be stored with the ciphertext, but the plaintext key must be protected and discarded promptly. Many AWS services handle envelope encryption automatically when configured.

## Key access and lifecycle

- Separate key administrators from application users when practical.
- Grant decrypt or encrypt permissions only to the roles that need them.
- Monitor key usage and changes.
- Understand how key rotation works for the selected key type.
- Plan deletion carefully because disabling or deleting a key can make protected data inaccessible.
- Check Region requirements when an application or service uses the key.

Customer-managed keys can incur charges and request costs. Review the current pricing and usage pattern.

## Example: S3 with a KMS key

An S3 object may use server-side encryption with a KMS key. Reading it requires permission to access the object and permission to use the key for decryption. If either policy layer denies access, the request fails.

## Exercises with answers

### 1. Does KMS store your application files?

**Answer:** No. KMS manages cryptographic keys and operations. Application data is stored in an appropriate storage service.

### 2. What is a data key used for in envelope encryption?

**Answer:** It encrypts the data locally, while KMS protects the data key by returning an encrypted copy.

### 3. What happens if a key is deleted before protected data is re-encrypted or no longer needed?

**Answer:** The ciphertext may become impossible to decrypt, causing permanent data loss.

### 4. Why might an S3 read fail even when the role can read the object?

**Answer:** The role may not have permission to use the KMS key, or the key policy may not allow that role.

## Solved coding challenge: model envelope encryption metadata

Write a helper that packages ciphertext with its encrypted data key. This is only a data-structure example and does not implement cryptography.

~~~python
def encrypted_record(ciphertext, encrypted_data_key, key_id):
    if not ciphertext or not encrypted_data_key or not key_id:
        raise ValueError("All encryption metadata is required")
    return {
        "ciphertext": ciphertext,
        "encrypted_data_key": encrypted_data_key,
        "key_id": key_id,
    }

print(encrypted_record("ciphertext-bytes", "wrapped-key-bytes", "key-example"))
~~~

**Expected output:**

~~~text
{'ciphertext': 'ciphertext-bytes', 'encrypted_data_key': 'wrapped-key-bytes', 'key_id': 'key-example'}
~~~

The example shows which values an application may need to retain. Never write your own cryptographic algorithm for production. Use a reviewed library or service integration and carefully handle plaintext keys in memory.

## Key takeaways

KMS manages keys and key permissions. Envelope encryption uses a data key for bulk data and a KMS-protected copy for later recovery. Protect key policies and plan key lifecycle before encrypting important data.

## References

- [AWS Key Management Service Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [AWS KMS concepts](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html)
