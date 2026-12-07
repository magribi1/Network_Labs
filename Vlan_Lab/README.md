
# VLAN Lab

## Overview
This lab demonstrates how to configure and manage VLANs (Virtual Local Area Networks) using Cisco Packet Tracer.

VLANs are used to logically divide a physical network into multiple isolated broadcast domains, improving network organization, security, and performance.

## Lab Objectives
- Understand VLAN concepts.
- Create and configure VLANs on Cisco switches.
- Assign switch ports to specific VLANs.
- Verify VLAN configuration.
- Test connectivity between devices in the same VLAN.

## Lab Files

| File | Description |
|---|---|
| `Vlan.pkt` | Cisco Packet Tracer lab file. |
| `Topology.png` | Network topology diagram. |

## Technologies & Tools
- Cisco Packet Tracer
- VLAN Configuration
- Cisco IOS CLI
- Ethernet Switching

## Verification Commands

```bash
show vlan brief
show interfaces switchport
show running-config
```

## Expected Results
- VLANs are successfully created.
- Switch ports are assigned to the correct VLANs.
- Devices within the same VLAN can communicate.
- Devices in different VLANs cannot communicate without Inter-VLAN Routing.

## Author
Cybersecurity & Networking Labs
