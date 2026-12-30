# CR-001 — Guest Network Segmentation

**Project:** Arc Health Services Enterprise Network Infrastructure Upgrade  
**Environment:** Cisco Packet Tracer (Simulated)  
**Change Type:** Network Security / Infrastructure  
**Technical Status:** Implemented and Tested  
**Formal Approval:** Not applicable — simulated lab  

---

## 1. Business Justification

Arc Health Services requires network segmentation to reduce the risk of unauthorized access to internal company resources.

Guest and employee devices previously operated without the intended network isolation controls. This configuration could expose internal systems to unnecessary network access from guest devices.

The change introduces separate employee and guest VLANs and an access control list (ACL) to restrict communication from guest devices to the employee network.

## 2. Scope of Change

The change was implemented on the following simulated network devices:

| Device | Role |
|---|---|
| ARC-R1 | Cisco 2911 router |
| ARC-SW1 | Cisco 2960 switch |
| Employee PC | VLAN 10 test workstation |
| Guest PC | VLAN 20 test workstation |

**Network configuration:**

| Network | VLAN | Subnet | Gateway |
|---|---|---|---|
| Employees | 10 | 192.0.2.0/24 | 192.0.2.1 |
| Guests | 20 | 198.51.100.0/24 | 198.51.100.1 |

## 3. Implementation Summary

1. Created VLAN 10 (EMPLOYEES) and VLAN 20 (GUESTS).
2. Assigned switch access ports Fa0/1 and Fa0/2 to their respective VLANs.
3. Configured switch port Gi0/1 as an 802.1Q trunk.
4. Configured router subinterfaces Gi0/0.10 and Gi0/0.20 for inter-VLAN routing.
5. Created an extended ACL named `GUEST_ISOLATION`.
6. Applied the ACL inbound on router subinterface Gi0/0.20.

**ACL configuration:**

```cisco
ip access-list extended GUEST_ISOLATION
 deny ip 198.51.100.0 0.0.0.255 192.0.2.0 0.0.0.255
 permit ip any any
```

## 4. Risk Assessment

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Incorrect ACL rules | Unauthorized guest access to employee subnet | Verify ACL rules and test blocked traffic |
| Incorrect VLAN assignments | Loss of network connectivity | Verify switch ports and VLAN membership |
| Incorrect gateway configuration | Devices cannot reach other networks | Verify IP settings and test gateway connectivity |
| Unexpected service disruption | Employee applications may become unavailable | Investigate affected services and use the rollback procedure if necessary |

## 5. Rollback Procedure

If the change causes unacceptable connectivity problems:

1. Investigate the issue and determine whether it is related to the network change.
2. If rollback is required, remove the guest isolation ACL from the affected router subinterface:

```cisco
configure terminal
interface GigabitEthernet0/0.20
 no ip access-group GUEST_ISOLATION in
end
```

3. Verify restored connectivity and investigate the security implications of temporarily removing guest isolation.
4. If necessary, restore a verified previous configuration backup.

**Note:** The saved router and switch configuration backups were captured after implementation. They preserve the working lab configuration but are not pre-change recovery snapshots.

## 6. Post-Implementation Validation

Results were recorded in Part 1 using the original lab addresses. The VLAN screenshot was reviewed during repository preparation. Ping results and ACL counters await reproduction from the saved lab.

| Test | Observed Result | Status |
|---|---|---|
| Employee PC to employee gateway | Ping successful | PASS |
| Guest PC to guest gateway | Ping successful | PASS |
| Guest PC to employee PC | Traffic blocked | PASS |
| Employee PC to guest PC after ACL | Ping failed due to blocked return traffic | Expected |
| ACL verification | Deny rule recorded 8 matches; permit rule recorded 4 matches | PASS |
| VLAN membership | VLAN 10 on Fa0/1; VLAN 20 on Fa0/2 | PASS |

Testing confirmed the intended guest-to-employee subnet restriction while preserving connectivity to the tested default gateways.

The lab does not include an external Internet connection or production applications, so Internet availability and application performance were not validated.

## 7. Outcome

CR-001 successfully implemented guest network segmentation in the simulated Arc Health Services environment.

The change demonstrated VLAN configuration, inter-VLAN routing, ACL implementation, network troubleshooting, configuration backup, and post-change validation.

**Technical Result:** Successful  
**Documentation Status:** Draft for portfolio review  
**Production Deployment:** Not performed  
**Formal Change Closure:** Not performed — simulated environment

## 8. Supporting Evidence

- [VLAN membership screenshot](../screenshots/vlan-verification.png) (cropped)
- [Artifact and test status](PROJECT-STATUS.md)

The addressing in this record uses documentation ranges. See [network design](NETWORK-DESIGN.md) for the addressing plan and topology.
