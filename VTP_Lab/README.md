# VTP Lab (VLAN Trunking Protocol)

##  Overview
This lab demonstrates the configuration and operation of **VLAN Trunking Protocol (VTP)** in Cisco switches using Cisco Packet Tracer.

VTP is a Cisco proprietary protocol used to manage and synchronize VLAN information across multiple switches within the same VTP domain.

##  Objectives
- Understand how VTP works.
- Configure VTP Server, Client, and Transparent modes.
- Configure a VTP domain and password.
- Synchronize VLAN information between switches.
- Verify VLAN propagation across the network.

##  Lab Environment
- **Tool:** Cisco Packet Tracer
- **Protocol:** VTP
- **Devices:** Cisco Switches

##  Files
| File | Description |
|---|---|
| `VTP.pkt` | Cisco Packet Tracer lab file |
| `Topology.png` | Network topology diagram |

##  VTP Modes
- **Server:** Can create, modify, and delete VLANs and advertise VLAN information.
- **Client:** Receives and synchronizes VLAN information from VTP servers.
- **Transparent:** Does not synchronize its VLAN database with the VTP domain. It maintains its own local VLAN configuration and forwards VTP advertisements.

##  Verification Commands

```bash
show vtp status
show vlan brief
show interfaces trunk
show running-config
```

##  Network Topology

![VTP Lab Topology](Topology.png)

##  Learning Outcome
Understanding how VTP simplifies VLAN management and synchronization across multiple Cisco switches in a network.
