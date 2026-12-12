
# Inter-VLAN Routing Lab

##  Overview
This lab demonstrates Inter-VLAN Routing using Cisco Packet Tracer.

Inter-VLAN Routing allows devices in different VLANs to communicate with each other through a Layer 3 device.

##  Objectives
- Understand Inter-VLAN Routing.
- Configure VLANs on a Cisco switch.
- Configure Trunk ports.
- Configure Router-on-a-Stick.
- Assign IP addresses to router subinterfaces.
- Verify communication between different VLANs.

##  Tools
- Cisco Packet Tracer

##  Files
- `Inter_VLAN_Routing.pkt` - Packet Tracer lab file.
- `Topology.png` - Network topology diagram.

##  Lab Tasks
1. Create VLANs.
2. Assign switch ports to the appropriate VLANs.
3. Configure the trunk link between the switch and router.
4. Create router subinterfaces.
5. Configure 802.1Q encapsulation.
6. Assign gateway IP addresses to subinterfaces.
7. Test connectivity between devices in different VLANs.

##  Verification
- Check VLAN configuration using `show vlan brief`.
- Check trunk ports using `show interfaces trunk`.
- Check router subinterfaces using `show ip interface brief`.
- Test connectivity using `ping`.

##  Learning Outcome
Understanding how different VLANs communicate through a router using Router-on-a-Stick.
