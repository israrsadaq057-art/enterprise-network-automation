# Enterprise Network Automation with Ansible

[![Ansible](https://img.shields.io/badge/Ansible-2.9+-red.svg)](https://www.ansible.com/)
[![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-blue.svg)](https://www.cisco.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Project Overview

This project provides complete network automation for a **5-floor enterprise institute** using **Ansible**. It automates the configuration of 23 network devices including core routers, distribution switches, access switches, and management servers.

### Network Infrastructure

| Layer | Device Type | Count | Purpose |
|-------|-------------|-------|---------|
| **Core Layer** | Core Routers | 2 | Internet connectivity, WAN routing |
| **Distribution Layer** | Distribution Switches | 5 | Aggregate traffic per floor |
| **Access Layer** | Access Switches | 15 | Connect end devices (3 per floor) |
| **Management** | Management Server | 1 | Monitoring, logging, SNMP |
| **Total** | | **23** | |

### Floor Distribution

- **Floor 1**: 1 distribution + 3 access switches
- **Floor 2**: 1 distribution + 3 access switches
- **Floor 3**: 1 distribution + 3 access switches
- **Floor 4**: 1 distribution + 3 access switches
- **Floor 5**: 1 distribution + 3 access switches

---

## Features

### Network Configuration
- **VLAN Management** - Create and manage VLANs (Management, Staff, Student, Guest)
- **Interface Configuration** - Access ports, trunk ports, port security
- **OSPF Routing** - Dynamic routing protocol configuration
- **BGP Routing** - Internet connectivity with ISP
- **ACL Security** - Firewall rules for traffic filtering
- **SNMP Monitoring** - Network monitoring configuration
- **Syslog** - Central logging server setup
- **NTP** - Time synchronization

### Automation Features
- **Automated Backups** - Backup all device configurations
- **Health Checks** - Monitor CPU, memory, interface status
- **Rollback Capability** - Undo all changes if needed
- **Reporting System** - Generate configuration reports
- **Test Playbooks** - Simulate configurations without devices
- **Master Deployment** - One-command complete deployment

---
## 📁 Project Structure
```
enterprise-network-automation/
├── inventory/
│ └── hosts.yml # 23 network devices
├── group_vars/
│ ├── all.yml # Global settings (NTP, syslog, DNS)
│ ├── core_routers.yml # Router-specific settings
│ ├── distribution.yml # Distribution switch settings
│ └── access.yml # Access switch settings
├── playbooks/
│ ├── configure_vlans.yml # VLAN configuration
│ ├── configure_interfaces.yml # Interface configuration
│ ├── configure_ospf.yml # OSPF routing
│ ├── configure_bgp.yml # BGP routing
│ ├── configure_acl.yml # ACL security rules
│ ├── configure_monitoring.yml # SNMP, syslog, NTP
│ ├── backup_configs.yml # Configuration backups
│ ├── health_check.yml # Network health monitoring
│ ├── rollback_all.yml # Rollback all changes
│ ├── master_deploy.yml # Complete deployment
│ ├── test_.yml # Test/simulation playbooks
│ └── verify_.yml # Verification playbooks
├── reports/ # Generated configuration reports
├── backups/ # Device configuration backups
└── .gitignore # Git ignore rules
```
---
### Screenshots:

<img width="987" height="600" alt="image" src="https://github.com/user-attachments/assets/b6687724-f81e-4ad7-bacc-8adea603b3f9" />

<img width="960" height="600" alt="image" src="https://github.com/user-attachments/assets/efab7326-93c1-4cd0-8d55-bfe324cefb50" />

<img width="960" height="600" alt="image" src="https://github.com/user-attachments/assets/98e74db3-f9b0-4892-8633-c0b3f08542b4" />

<img width="960" height="600" alt="image" src="https://github.com/user-attachments/assets/1560fb7f-dce6-4c0e-9d2e-a45025eb0469" />


