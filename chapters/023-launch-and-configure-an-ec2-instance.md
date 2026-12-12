# Chapter 023 - Launch and Configure an EC2 Instance

## Plan the instance before launch

An EC2 launch creates a virtual machine in a chosen Region and network. Before launching, decide:

- **Machine image:** the operating-system and software starting point
- **Instance type:** compute and memory capacity
- **VPC and subnet:** network placement
- **Security group:** allowed network traffic
- **Key pair or session access:** how an administrator connects
- **IAM role:** what the instance itself may access
- **Storage:** boot disk size, type, encryption, and deletion behavior
- **Tags:** project, owner, environment, and cleanup date

Choose a current supported image and instance type for the Region. Availability and pricing differ. Verify estimated cost and cleanup behavior before creating anything. Launching an instance may incur charges.

## Keep the network exposure small

For a public website, it is often safer to expose a load balancer and keep application instances private. If you deliberately launch a public practice instance, allow only the required port and source range. Avoid opening remote administration ports to every internet address.

A security group is not the only control: subnet routes, addresses, network ACLs, host firewalls, and application listeners also affect connectivity.

## Example: describe existing instances

This read-only CLI command lists instance identifiers and states in the selected profile and Region:

~~~text
aws ec2 describe-instances --profile study --region ap-south-1 --query "Reservations[].Instances[].[InstanceId,State.Name]" --output table
~~~

Confirm the profile and Region before using the output. Read-only inventory commands can still reveal account metadata, so treat their output appropriately.

## Example: launch checklist

Before clicking a launch action or running a provisioning command, confirm:

~~~text
[ ] Correct account and Region
[ ] Approved machine image and instance type
[ ] Intended subnet and public-address setting
[ ] Narrow security group rules
[ ] Workload role has only needed permissions
[ ] Storage encryption and retention behavior reviewed
[ ] Budget and shutdown plan recorded
~~~

For practice, consider a guided sandbox or an infrastructure template with an explicit cleanup plan. Do not paste a launch command from an unknown source into a production terminal.

## Instance access choices

A key pair can support SSH access to Linux instances, while Systems Manager can provide managed access when the instance and role are correctly configured. Prefer the organization's approved access method. Protect private keys, use named identities, and record administrative actions.

If SSH is required, restrict inbound access to a trusted network source and use a unique key. Never share private keys in a repository or note file.

## Exercises with answers

### 1. What does a machine image provide?

**Answer:** A starting operating-system and software configuration for the instance.

### 2. Why assign an IAM role to an instance?

**Answer:** To let applications on the instance obtain temporary credentials for specific AWS actions without storing long-lived access keys in code.

### 3. Why should a test instance not allow remote administration from every address?

**Answer:** It exposes a management service to the entire internet, increasing the chance of unauthorized access attempts. Restrict access or use an approved managed access method.

### 4. What should you check before terminating an instance?

**Answer:** Whether important data is stored on attached volumes, whether a volume will be retained or deleted, and whether snapshots or backups are needed.

## Solved coding challenge: build an instance launch review

Write a small Python checklist that blocks a launch recommendation when the source range is open to everyone or no cleanup owner is provided.

~~~python
def review_launch(source_range, cleanup_owner):
    problems = []
    if source_range == "0.0.0.0/0":
        problems.append("review broad inbound access")
    if not cleanup_owner:
        problems.append("assign a cleanup owner")
    return problems

print(review_launch("203.0.113.8/32", "team-a"))
print(review_launch("0.0.0.0/0", ""))
~~~

**Expected output:**

~~~text
[]
['review broad inbound access', 'assign a cleanup owner']
~~~

The function checks two common planning risks. It is not a complete security review and does not create an instance. A real launch also requires image, size, subnet, identity, storage, billing, and operational validation.

## Key takeaways

An EC2 launch is a set of connected choices about image, capacity, networking, identity, storage, and cost. Confirm each choice before creating the resource, restrict access, and retain a cleanup plan.

## References

- [Launch an Amazon EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/LaunchingAndUsingInstances.html)
- [Connect to your Linux instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html)
