# Network Design

Employee PC → ARC-SW1 Fa0/1 (VLAN 10)  
Guest PC → ARC-SW1 Fa0/2 (VLAN 20)  
ARC-SW1 Gi0/1 ↔ ARC-R1 Gi0/0 (802.1Q trunk)

ARC-SW1 is a Cisco 2960. ARC-R1 is a Cisco 2911 and supplies both default gateways through router-on-a-stick subinterfaces.

| Segment | VLAN | Documentation subnet | Gateway | Router interface |
| --- | --- | --- | --- | --- |
| Employees | 10 | 192.0.2.0/24 | 192.0.2.1 | Gi0/0.10 |
| Guests | 20 | 198.51.100.0/24 | 198.51.100.1 | Gi0/0.20 |

These example addresses replace the original lab addresses consistently across the documentation and configuration examples.

The inbound extended ACL on Gi0/0.20 denies IPv4 traffic sourced from the guest subnet and destined for the employee subnet, then permits remaining IPv4 traffic. Employee-initiated pings to guests can also fail because guest replies traverse that ACL. Revisit the permit rule when adding new internal segments.
