# Chapter 062 - Store Secrets with Secrets Manager and Parameter Store

## What a secret is

A secret is sensitive information such as a database password, API token, or private key. Do not commit secrets to source code, place them in container images, or print them in logs.

AWS Secrets Manager and Systems Manager Parameter Store can store configuration values. Secrets Manager is designed for secret lifecycle features such as rotation integrations. Parameter Store provides hierarchical configuration parameters and supports secure string values protected with encryption. Service capabilities and pricing differ, so choose based on lifecycle and operational needs.

## Store and retrieve safely

A workload should retrieve only the secret it needs, using its role and the service's supported API or SDK integration. Restrict access to a specific secret or parameter path. Enable audit logging and rotate credentials when supported by the application.

Do not grant every application permission to read every secret. Avoid placing the retrieved secret into logs, exception messages, crash reports, or publicly visible environment configuration.

## Example: separate configuration from secrets

~~~text
Non-secret configuration:
  APP_MODE=production
  DB_HOST=database.internal

Sensitive value:
  DB_PASSWORD=<retrieve at runtime from an approved secret store>
~~~

The application should use a narrow role to retrieve the password and should avoid exposing it after retrieval. Some systems cache a secret in memory for efficiency; select a cache duration that balances freshness, performance, and rotation behavior.

## Rotation planning

Automatic rotation is useful only when the database or service accepts the new credential and the application can recover. Test rotation in a non-production environment. If the secret is rotated but the application continues using a cached old value, connections may fail.

## Exercises with answers

### 1. Should a database password be stored in source control?

**Answer:** No. Store it in a managed secret mechanism and grant the application a narrow role to retrieve it.

### 2. What is a key difference between Secrets Manager and Parameter Store?

**Answer:** Secrets Manager focuses on secret lifecycle features such as rotation integrations, while Parameter Store provides hierarchical configuration and secure parameter values. Compare current feature and pricing requirements.

### 3. Why should an application avoid logging a secret after retrieval?

**Answer:** Logs may have broader access and longer retention than the secret store, exposing the credential to unintended readers.

### 4. What should be tested before enabling automatic rotation?

**Answer:** Confirm the dependent service accepts rotated credentials, the application refreshes or reconnects successfully, and rollback or recovery steps are documented.

## Solved coding challenge: separate secret references

Write a validator that rejects a secret embedded in configuration and accepts a secret-store reference.

~~~python
def valid_secret_config(value):
    return value.startswith("secret://")

for value in ["secret://bookclub/database", "plain-password-value"]:
    print(valid_secret_config(value))
~~~

**Expected output:**

~~~text
True
False
~~~

The custom `secret://` prefix is only a learning convention, not an AWS URI format. A real application should use the supported SDK or integration, validate permissions, handle service errors, and never print the secret value.

## Key takeaways

Store credentials in a managed secret mechanism, grant narrow retrieval access, and plan rotation together with application behavior. Configuration values and secret values have different sensitivity and lifecycle needs.

## References

- [AWS Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
