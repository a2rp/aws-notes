# Chapter 039 - Create and Connect to an RDS Database

## What Amazon RDS provides

Amazon Relational Database Service (Amazon RDS) is a managed relational database service. It can provision database infrastructure, manage routine operations, and support engines such as PostgreSQL, MySQL, MariaDB, Oracle, and SQL Server, with availability depending on Region and configuration.

You still design schemas, queries, access, backups, encryption, network placement, and application behavior. Managed does not mean that the database can be ignored.

## Plan the database

Before creating a database, identify:

- Database engine and version compatibility
- Expected storage, compute, and connection count
- VPC and subnet group placement
- Security group source rules
- Administrator credential storage
- Encryption and key requirements
- Backup retention and recovery objectives
- Availability and read-scaling needs
- Expected cost and cleanup behavior

A database is a persistent resource and can incur charges even when the application is idle. Do not create a production-sized database for a short tutorial without a reviewed budget and cleanup plan.

## Keep the database private

Place application databases in private subnets and allow inbound database traffic only from the application security group or other approved source. Do not expose a database port to all public addresses. Use a managed secret store or approved authentication mechanism rather than putting a password in source code.

A database endpoint is a hostname that applications use to connect. The endpoint does not bypass network rules, credentials, or database grants.

## Multi-AZ and read replicas

A Multi-AZ DB instance deployment maintains a standby for availability and failover; that standby is not a read-scaling target. Some Multi-AZ cluster configurations have readable replicas. Read replicas are generally used to scale read traffic and may have replication delay. Choose the deployment type according to whether the need is failover, read capacity, or both.

Confirm engine and Region support, and test how the application reconnects after failover.

## Example: connection settings

Keep configuration separate from application code:

~~~text
DB_HOST=<managed-database-endpoint>
DB_PORT=<engine-port>
DB_NAME=bookclub
DB_USER=<application-user>
DB_PASSWORD=<retrieve-from-secret-store>
~~~

The placeholders above are not valid credentials. A real deployment should retrieve sensitive values securely, validate certificates where configured, and use a database user with only required permissions.

## Exercises with answers

### 1. What does RDS manage, and what remains the application's responsibility?

**Answer:** RDS manages many database infrastructure and operational tasks. The application team still handles schema, query design, credentials, network access, data classification, and recovery requirements.

### 2. Should the database security group allow inbound connections from all public addresses?

**Answer:** No. Allow only the application or approved administration paths.

### 3. Is a Multi-AZ standby for a standard DB instance deployment a read replica for application queries?

**Answer:** No. It supports availability and failover, not read scaling.

### 4. Why store the password outside source code?

**Answer:** Source code may be copied, committed, or exposed. Use a managed secret mechanism and tightly scoped access.

## Solved coding challenge: validate required database configuration

Write a helper that checks a database connection configuration for missing values without printing secrets.

~~~python
config = {
    "host": "db.example.internal",
    "port": 5432,
    "database": "bookclub",
    "username": "app_reader",
    "password": "placeholder",
}

required = ["host", "port", "database", "username", "password"]
missing = [key for key in required if not config.get(key)]
print("ready" if not missing else f"missing: {', '.join(missing)}")
~~~

**Expected output:**

~~~text
ready
~~~

The example verifies that required values exist but does not connect or print the password. Production code should obtain secrets securely, validate types, use TLS as required, and handle connection timeouts and retries safely.

## Key takeaways

RDS reduces database infrastructure work, but the application still needs careful network, identity, schema, encryption, backup, and cost design. Keep databases private, distinguish failover from read scaling, and test recovery and reconnection.

## References

- [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [Connecting to an Amazon RDS DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_CommonTasks.Connect.html)
