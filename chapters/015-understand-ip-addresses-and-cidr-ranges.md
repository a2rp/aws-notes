# Chapter 015 - Understand IP Addresses and CIDR Ranges

## IP addresses identify network endpoints

An IP address identifies a network interface so traffic can be routed to it. IPv4 addresses have four numbers separated by dots, for example `10.20.1.7`. IPv6 addresses use a longer hexadecimal format and provide a much larger address space.

A CIDR range writes an address together with a prefix length, such as `10.20.1.0/24`. The prefix length tells how many leading bits describe the network. For IPv4, a `/24` leaves 8 bits for addresses, so its total range contains 2 to the power of 8, or 256 addresses.

## Calculate an IPv4 range

The total number of addresses in an IPv4 range is:

~~~text
2 ^ (32 - prefix length)
~~~

Examples:

| CIDR | Host bits | Total IPv4 addresses |
| --- | ---: | ---: |
| `10.0.0.0/24` | 8 | 256 |
| `10.0.0.0/26` | 6 | 64 |
| `10.0.0.0/28` | 4 | 16 |

In a typical AWS IPv4 subnet, AWS reserves the first four and last IPv4 address. Therefore a `/24` subnet has 251 assignable addresses for interfaces, not 256. AWS subnet sizing has supported range constraints, so check current service rules before selecting unusual sizes.

## Private IPv4 ranges

Private IPv4 address ranges commonly used inside networks include:

- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

Private addresses are not globally routed across the public internet. They are useful inside VPCs and connected private networks. If two networks use overlapping ranges, connecting them can be difficult or impossible without renumbering or translation.

## Network and host portions

For `10.20.1.0/24`, the first 24 bits identify the network and the final 8 bits vary within that range. Addresses from `10.20.1.0` through `10.20.1.255` are part of this `/24` block. A cloud subnet may reserve some addresses for network functions.

A `/16` is larger than a `/24` because it leaves more bits for host addresses. A smaller prefix number generally means more addresses; a larger prefix number means fewer addresses.

## Example: plan subnets inside a VPC

Suppose the VPC range is `10.30.0.0/16`. Possible subnet blocks include:

~~~text
10.30.1.0/24
10.30.2.0/24
10.30.11.0/24
10.30.12.0/24
~~~

These are distinct and fall within the larger `10.30.0.0/16` range. A real plan should reserve room for later subnets, avoid connected-network overlap, and match expected interface capacity.

## Exercises with answers

### 1. How many total IPv4 addresses are in a `/26` block?

**Answer:** There are 32 - 26 = 6 host bits. `2^6 = 64` total addresses.

### 2. Is `/20` larger or smaller than `/24`?

**Answer:** `/20` contains more addresses because it leaves 12 host bits, while `/24` leaves 8.

### 3. Why avoid overlapping CIDR ranges between connected networks?

**Answer:** Routers may not know which network should receive traffic for an address that exists in both places, breaking or complicating connectivity.

### 4. How many assignable IPv4 addresses does a typical AWS `/24` subnet have after its reserved addresses?

**Answer:** 256 total minus 5 reserved equals 251 assignable addresses.

## Solved coding challenge: calculate CIDR size

Write a Python function that returns the total number of IPv4 addresses for a valid prefix length.

~~~python
def ipv4_total(prefix):
    if not 0 <= prefix <= 32:
        raise ValueError("Prefix must be from 0 through 32")
    return 2 ** (32 - prefix)

print(ipv4_total(24))
print(ipv4_total(26))
~~~

**Expected output:**

~~~text
256
64
~~~

The function subtracts the prefix from the 32-bit IPv4 address width and raises 2 to that power. This counts the entire block. It does not subtract addresses reserved by a specific platform.

## Key takeaways

CIDR notation combines a network address with a prefix length. For IPv4, a smaller prefix means a larger block. Plan address ranges carefully, avoid overlap with connected networks, and account for platform-reserved addresses.

## References

- [IP addressing for VPCs and subnets](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-ip-addressing.html)
- [RFC 1918 private IPv4 address allocation](https://datatracker.ietf.org/doc/html/rfc1918)
