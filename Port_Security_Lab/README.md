
# Port Security Lab

##  Overview
This lab demonstrates how to configure and implement **Port Security** on Cisco switches using Cisco Packet Tracer.

Port Security is a Layer 2 security feature that helps protect a switch from unauthorized devices by controlling which MAC addresses are allowed to access a switch port.

##  Objectives
- Understand the concept of Port Security.
- Enable Port Security on switch interfaces.
- Configure Static and Dynamic MAC Address Learning.
- Configure Sticky MAC Address Learning.
- Set the maximum number of allowed MAC addresses.
- Understand Port Security Violation Modes.

##  Lab Environment
- **Simulator:** Cisco Packet Tracer
- **Device:** Cisco Switch
- **Technology:** Port Security

##  Lab Files
| File | Description |
|---|---|
| `Port_Security.pkt` | Cisco Packet Tracer lab file |
| `Topology.png` | Network topology diagram |

##  Key Concepts

### 1. Port Security
A security feature that restricts the MAC addresses allowed to access a switch port.

### 2. Maximum MAC Addresses
Defines the maximum number of MAC addresses allowed on a switch port.

### 3. MAC Address Learning
- **Static:** Manually configure allowed MAC addresses.
- **Dynamic:** Automatically learn MAC addresses.
- **Sticky:** Dynamically learn MAC addresses and add them to the running configuration.

### 4. Violation Modes
- **Protect:** Drops unauthorized traffic without notification.
- **Restrict:** Drops unauthorized traffic and increments the violation counter.
- **Shutdown:** Places the port into the error-disabled state.

##  Important Commands

```bash
interface fastEthernet 0/1
switchport mode access
switchport port-security
switchport port-security maximum 2
switchport port-security mac-address sticky
switchport port-security violation shutdown
```

### Verification Commands

```bash
show port-security
show port-security interface fastEthernet 0/1
show port-security address
show running-config
```

##  Network Topology

![Port Security Topology](Topology.png)

##  Learning Outcome
This lab provides practical experience in securing Cisco switch access ports and preventing unauthorized devices from connecting to the network.
