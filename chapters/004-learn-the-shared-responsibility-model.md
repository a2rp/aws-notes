# Chapter 004 - Learn the Shared Responsibility Model

## Why responsibility is shared

Cloud security is a partnership. AWS protects the cloud infrastructure that it operates, while customers protect their data, identities, configurations, and workloads according to the services they use. The exact boundary changes with the service. A virtual machine leaves more operating-system work for you than a fully managed application service.

A useful starting phrase is:

- **Security of the cloud:** the provider protects the facilities, physical hardware, core networking, and virtualization layers it operates.
- **Security in the cloud:** the customer configures identities, data access, workloads, network rules, and other settings that remain their responsibility.

These phrases are a guide, not a substitute for checking the responsibility details of a specific service.

## Responsibility changes by service

### Example A: virtual machine

The provider maintains the physical server and underlying data center. The customer typically chooses a machine image, configures operating-system users, applies patches, installs software, sets inbound traffic rules, manages application secrets, and protects data.

### Example B: managed database

The provider manages more of the database platform, such as physical infrastructure and many routine maintenance tasks. The customer still chooses who can connect, protects credentials, configures network access, classifies data, and plans backup and retention needs.

### Example C: object storage

The provider operates the storage service. The customer decides which identities can read or write objects, whether public access is appropriate, what data is stored, how it is encrypted, and what retention rules apply.

Managed does not mean responsibility-free. It means the provider operates more layers while the customer remains accountable for correct use and configuration.

## A practical responsibility checklist

For each workload, identify an owner for:

- Account and identity security
- Permissions and authentication
- Network reachability
- Operating-system and application patching
- Data classification and encryption choices
- Backups and recovery tests
- Logging, alerts, and incident response
- Cost controls and resource cleanup
- Compliance evidence and access review

Write these down before launch. An unassigned task is likely to be missed.

## Example: review a photo-sharing application

Suppose users upload profile photos and private messages.

- The provider protects physical data center access and the managed service infrastructure.
- The application team protects login flows, authorization checks, and the code that decides which user can see each message.
- The cloud administrator configures storage permissions, network boundaries, encryption settings, and service roles.
- The organization decides retention rules and who may respond to a data exposure incident.

If a private bucket is accidentally made public, the physical security of the cloud did not prevent the configuration mistake. The customer-controlled setting must be reviewed and monitored.

## Example: responsibility matrix

| Task | VM-based application | Managed application service |
| --- | --- | --- |
| Physical data center security | Provider | Provider |
| Guest operating system patches | Usually customer | Often provider, depending on service |
| Application code security | Customer | Customer |
| Identity and data access configuration | Customer | Customer |
| Physical disks and network hardware | Provider | Provider |

The matrix is intentionally general. Confirm the exact boundary for the selected service and configuration.

## Exercises with answers

### 1. Who is responsible for deciding which users can read a private object?

**Answer:** The customer configures and reviews the identities and permissions that control access. The provider operates the storage infrastructure.

### 2. Does choosing a managed database remove the need to protect credentials?

**Answer:** No. Credentials and connection permissions remain sensitive customer responsibilities.

### 3. A team runs a VM but never installs security updates in its operating system. Which responsibility was missed?

**Answer:** The customer failed to maintain the guest operating system. The provider's physical infrastructure protection does not patch the customer's operating system.

### 4. Give two questions to ask when adopting a managed service.

**Answer:** Which layers does the provider operate? Which settings and data protections must the customer still configure? Other useful questions cover backups, logging, access, and incident duties.

## Solved coding challenge: assign owners to controls

Create a small checklist program that keeps a control, its responsible party, and whether it is complete.

~~~python
controls = [
    {"task": "protect physical facilities", "owner": "provider", "complete": True},
    {"task": "review application permissions", "owner": "customer", "complete": False},
    {"task": "test data recovery", "owner": "customer", "complete": False},
]

for control in controls:
    mark = "[x]" if control["complete"] else "[ ]"
    print(f"{mark} {control['task']} - {control['owner']}")
~~~

**Expected output:**

~~~text
[x] protect physical facilities - provider
[ ] review application permissions - customer
[ ] test data recovery - customer
~~~

Each list item is a dictionary describing one control. The loop chooses a checked or unchecked mark, then prints the task and owner. A real audit would also store evidence, dates, and the person who verified the control.

## Key takeaways

The provider protects the infrastructure it operates. Customers protect their identities, configurations, code, data, and workload choices. Responsibilities shift with the service, so document the boundary and assign an owner to every important control.

## Further reading

- [Official documentation](https://docs.aws.amazon.com/) - consult the primary documentation for this chapter topic and current details.
