# Mini SOC Implementation with Wazuh SIEM and Suricata IDS

![Linux](https://img.shields.io/badge/Linux-Ubuntu-orange?logo=ubuntu)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Suricata](https://img.shields.io/badge/IDS-Suricata-red)
![Kali Linux](https://img.shields.io/badge/Security-Kali_Linux-blue?logo=kalilinux)
![Status](https://img.shields.io/badge/Project-In_Progress-yellow)

## 1. Project Overview

This project consists of building a virtual Security Operations Center (SOC) laboratory using Wazuh SIEM and Suricata IDS.

The objective is to centralize security monitoring, detect suspicious network activity, monitor endpoint events, and investigate security alerts through a centralized dashboard.

The laboratory uses three virtual machines running on VMware Workstation.

## 2. Objectives

- Deploy a centralized Wazuh SIEM environment.
- Install and configure Suricata IDS.
- Integrate Suricata security events into Wazuh.
- Monitor Linux endpoint activity using Wazuh Agent.
- Create custom Suricata detection rules.
- Simulate suspicious activity using Kali Linux.
- Investigate and analyze security events.
- Implement File Integrity Monitoring (FIM).

## 3. Lab Architecture

| Virtual Machine | Operating System | Role | IP Address |
|---|---|---|---|
| SOC Server | Ubuntu Server | Wazuh Manager, Indexer, Dashboard | 192.168.159.10 |
| Endpoint | Ubuntu Desktop | Wazuh Agent, Suricata IDS | 192.168.159.147 |
| Attacker | Kali Linux | Security testing and attack simulation | 192.168.159.149 |

**Virtualization:** VMware Workstation  
**Network:** 192.168.159.0/24

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Wazuh | Security Information and Event Management (SIEM) |
| Suricata | Intrusion Detection System (IDS) |
| Ubuntu Server | Central monitoring server |
| Ubuntu Desktop | Monitored endpoint |
| Kali Linux | Security testing platform |
| VMware Workstation | Virtualization |
| Nmap | Network reconnaissance |
| Linux | Operating systems |

## 5. Project Implementation

### Phase 1 — Wazuh SIEM Deployment

- Installed Wazuh Manager.
- Installed Wazuh Indexer.
- Deployed Wazuh Dashboard.
- Configured the monitoring environment.
- Connected the Ubuntu Desktop Wazuh Agent.

### Phase 2 — Suricata IDS Deployment

- Installed Suricata on Ubuntu Desktop.
- Configured the network interface (`ens33`).
- Configured the monitored network (`192.168.159.0/24`).
- Enabled EVE JSON logging.
- Downloaded Emerging Threats detection rules.
- Created custom detection rules.

### Phase 3 — Wazuh and Suricata Integration

Configured the Wazuh Agent to collect Suricata JSON events from:

`/var/log/suricata/eve.json`

Enabled Suricata event integration in the Wazuh Dashboard.

### Phase 4 — Security Detection Tests

Performed controlled security tests using Kali Linux:

- ICMP traffic detection.
- SSH connection attempts.
- Failed SSH authentication attempts.
- Network reconnaissance testing.

### Phase 5 — File Integrity Monitoring

Configured Wazuh FIM to monitor:

`/opt/soc-test`

The monitoring configuration includes real-time file monitoring and periodic integrity scans.

Planned validation:
- File creation.
- File modification.
- File deletion.

## 6. Custom Suricata Rules

The project includes custom rules to detect ICMP traffic and incoming SSH connection attempts.

Example:

```suricata
alert icmp any any -> $HOME_NET any (msg:"LAB ICMP Ping Detected"; itype:8; sid:1000001; rev:1;)

alert tcp any any -> $HOME_NET 22 (msg:"LAB SSH Connection Attempt"; flags:S; sid:1000002; rev:1;)
```

These rules are intended for controlled laboratory testing.

## 7. Detection Results

| Test | Detection Component | Status |
|---|---|---|
| ICMP ping detection | Suricata + Wazuh | Confirmed |
| SSH connection attempt | Suricata | Pending verification |
| Failed SSH authentication | Ubuntu authentication logs | Confirmed locally |
| Failed SSH event in Wazuh | Wazuh SIEM | Pending verification |
| Nmap reconnaissance | Suricata + Wazuh | Pending verification |
| FIM process and real-time monitoring | Wazuh Agent | Confirmed |
| FIM alerts in Dashboard | Wazuh SIEM | Pending verification |

## 8. Screenshots

Screenshots documenting the installation, configuration, and detection tests are available in the `screenshots/` directory.

Recommended evidence:
- Wazuh Dashboard overview.
- Connected Wazuh Agent.
- Suricata configuration.
- Custom detection rules.
- ICMP detection in Suricata.
- ICMP alert in Wazuh.
- SSH authentication logs.
- FIM configuration and monitoring status.
- FIM creation, modification, and deletion alerts once verified.

## 9. Security Considerations

- All tests are performed in an isolated virtual laboratory.
- No external systems are targeted.
- Custom IDS rules are designed for educational testing.
- Passwords, private keys, certificates, and enrollment tokens are excluded from the repository.
- Configuration examples must be reviewed before deployment.

## 10. Future Improvements

- Complete end-to-end FIM alert validation.
- Complete SSH authentication detection in Wazuh.
- Improve network reconnaissance detection.
- Develop custom Wazuh detection rules.
- Create security dashboards and visualizations.
- Perform incident correlation and investigation.
- Document additional security scenarios.

## 11. Author

**Networks & Systems Engineering Student**

GitHub: [saifeddinenaili](https://github.com/saifeddinenaili)

LinkedIn: [Seifeddine Naili](https://www.linkedin.com/in/seifeddine-naili-67758a38b/)

---

**Project:** Mini SOC with Wazuh and Suricata  
**Environment:** VMware Workstation  
**Focus:** SIEM, IDS, Endpoint Monitoring and Security Event Analysis
