# Arc Health Services Network Upgrade

A Cisco Packet Tracer portfolio project for a fictional healthcare organization. The first milestone separates employee and guest traffic using VLANs, an 802.1Q trunk, and a router ACL. All implementation and testing took place in simulation.

- [Project status and Part 2 handoff](docs/PROJECT-STATUS.md)
- [Network design](docs/NETWORK-DESIGN.md)
- [CR-001 guest network segmentation](docs/CR-001-Guest-Network-Segmentation.md)
- [Sanitized Cisco IOS examples](configs/README.md)
- [VLAN verification screenshot](screenshots/vlan-verification.png) (cropped)
- [Packet Tracer file status](packet-tracer/README.md)

## VLAN verification

VLAN 10 (EMPLOYEES) is assigned to Fa0/1 and VLAN 20 (GUESTS) to Fa0/2 on ARC-SW1.

![show vlan brief output on ARC-SW1](screenshots/vlan-verification.png)
