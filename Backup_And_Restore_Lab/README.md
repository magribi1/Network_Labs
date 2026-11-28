
# Backup and Restore Lab

##  Overview
This lab demonstrates how to configure and perform router backup and restore operations using Cisco IOS commands in Cisco Packet Tracer.

##  Objectives
- Understand router configuration backup.
- Save the running configuration.
- Backup router configuration to a TFTP server.
- Restore router configuration when needed.
- Verify the restored configuration.

##  Tools Used
- Cisco Packet Tracer
- Cisco Router
- TFTP Server

##  Lab Files
- `Backup_&_Restore.pkt` – Packet Tracer lab file.
- `Topology.png` – Network topology diagram.

##  Main Commands

### Save Configuration
```bash
copy running-config startup-config
```

### Backup Configuration to TFTP
```bash
copy running-config tftp:
```

### Restore Configuration from TFTP
```bash
copy tftp: running-config
```

### View Current Configuration
```bash
show running-config
```

### View Saved Configuration
```bash
show startup-config
```

##  Network Topology
![Topology](Topology.png)

##  Expected Results
- Successfully save router configurations.
- Create a backup of the router configuration.
- Restore configurations from a backup.
- Verify that the router configuration is working correctly.

---
**Author:** Magribi  
**Category:** CCNA – Network Administration
