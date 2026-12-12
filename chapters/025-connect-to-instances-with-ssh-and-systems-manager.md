# Chapter 025 - Connect to Instances with SSH and Systems Manager

## Choose a controlled access method

Administrators need a way to manage an instance. Two common methods are Secure Shell (SSH) for Linux and AWS Systems Manager Session Manager for supported managed instances.

SSH creates an encrypted remote terminal connection. The instance must be reachable, the SSH service must run, a valid user and key must be used, and network controls must permit the connection. Exposing SSH broadly to the internet increases risk.

Session Manager can provide interactive access through the management service without opening an inbound SSH port. The instance needs a supported agent, an appropriate instance role, and network connectivity to the Systems Manager endpoints. Configure access permissions for the human starting the session and logging for the session where required.

## Safer SSH practices

- Restrict inbound port 22 to a trusted source or approved network.
- Use a unique private key and protect its file permissions.
- Never share private keys or store them in a public repository.
- Use named accounts and remove access when no longer needed.
- Prefer managed access where it fits the organization's controls.
- Log and review administrative sessions.

A security group rule alone does not prove SSH will work. Check the route, public or private reachability, host firewall, SSH daemon, username, key, and instance health.

## Example: start a managed session

A command can start a Session Manager session for a target instance:

~~~text
aws ssm start-session --target i-example1234567890 --profile study --region ap-south-1
~~~

The target identifier is a placeholder. The identity must be allowed to start a session, and the instance must be configured as a managed node with required connectivity. Do not paste session transcripts containing sensitive information into public notes.

## Troubleshooting checklist

If access fails, check in order:

1. Is the instance running and healthy?
2. Is the target ID correct in the selected account and Region?
3. Is the expected access method installed and enabled?
4. Does the instance have the needed role and permissions?
5. Can it reach the required management endpoint?
6. Does the human identity have permission to start the session?
7. Are network and host firewall rules consistent with the method?

Avoid opening every inbound port as a troubleshooting shortcut.

## Exercises with answers

### 1. What is one advantage of Session Manager over public SSH access?

**Answer:** It can provide managed interactive access without opening an inbound SSH port, when the instance and identity are configured correctly.

### 2. Name three requirements for SSH to work.

**Answer:** A reachable instance, a running SSH service, and valid user/key authentication. Network rules must also allow the connection.

### 3. Does Session Manager work without an instance role or network path to its service endpoints?

**Answer:** No. The managed instance needs the required permissions and connectivity, as well as the supported agent.

### 4. Why is “open port 22 to everyone” a poor troubleshooting step?

**Answer:** It exposes a management service to the entire internet and creates unnecessary attack surface.

## Solved coding challenge: choose a remote access path

Use a basic decision function that prefers managed access when it is configured.

~~~python
def access_method(managed_agent, role_ready, private_only):
    if managed_agent and role_ready:
        return "use managed session access"
    if private_only:
        return "connect through an approved private network path"
    return "review restricted SSH access requirements"

print(access_method(True, True, True))
print(access_method(False, False, True))
~~~

**Expected output:**

~~~text
use managed session access
connect through an approved private network path
~~~

The function chooses a starting path based on a few conditions. It does not verify actual permissions, agent health, routes, or endpoint connectivity.

## Key takeaways

Use controlled access and prefer managed sessions when they satisfy the operating requirements. If SSH is needed, restrict its source and protect keys. Troubleshoot identity, instance configuration, network reachability, and logs without broadening access unnecessarily.

## References

- [Connect to Linux instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
