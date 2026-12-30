# Project Status and Part 2 Handoff

## Part 1 baseline

- Part 1 records VLAN 10 and 20 configuration, an 802.1Q trunk, router-on-a-stick, and inbound guest filtering.
- The [VLAN screenshot](../screenshots/vlan-verification.png) (cropped) confirms VLAN 10 on Fa0/1 and VLAN 20 on Fa0/2.
- Part 1 reports successful pings to both gateways, blocked guest-to-employee traffic, and ACL counters. See [CR-001](CR-001-Guest-Network-Segmentation.md) for the reported results.
- The original Packet Tracer project was located in the local Packet Tracer saves folder and is pending content review. The device backups, topology screenshot, and ACL screenshot are pending intake. The Cisco examples here were reconstructed from the documented design.

## Resume in Part 2

1. Open the existing Packet Tracer file and save a separate review copy. Check the file and backups for credentials, identifiers, and addressing before adding them to GitHub.
2. Compare the running configuration with the design. Run `show vlan brief` and `show interfaces trunk` on ARC-SW1. Test both gateways and guest-to-employee traffic, then capture `show ip access-lists` on ARC-R1.
3. Update CR-001 with captured results and link the reviewed evidence. Plan the next department VLAN before expanding to the branch, DHCP/DNS, and reliability testing.

Start Part 2 with this file and the saved lab. Work in one or two steps at a time, connecting each configuration decision to its purpose and validation.
