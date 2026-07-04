# 🛡️ Home SOC Lab

> A self-built Security Operations Center (SOC) lab simulating real-world cyberattacks against a Windows Server environment, with detection, alerting, and incident response powered by Wazuh SIEM.

---

## Objective

Build a realistic home SOC environment to develop hands-on skills in:
- **Threat detection** using a production-grade SIEM (Wazuh)
- **Attack simulation** against a Windows Server Active Directory environment
- **Incident response** documentation following real SOC analyst workflows
- **Custom detection rule writing** tailored to Windows-specific attack techniques

This project bridges the gap between certification theory and practical SOC skills — every attack simulated here mirrors techniques used by real threat actors in enterprise environments.

---

## Lab Architecture

![Network Topology](./setup/network-topology.png)

| VM | OS | IP | Role |
|---|---|---|---|
| Kali Linux | Kali Linux 2026 | 192.168.56.102 | Attacker |
| Ubuntu Server | Ubuntu Server 26.04 LTS | 192.168.56.103 | Wazuh SIEM Manager |
| Windows Server 2019 | Windows Server 2019 | 192.168.56.104 | Victim — Active Directory target |

### Network Design
- All VMs communicate via an isolated **Host-Only network** (`192.168.56.0/24`)
- Kali and Ubuntu have a secondary **NAT adapter** for internet access (updates/downloads only)
- Windows Server is **Host-Only only** — fully isolated, no external network access
- Attack traffic never touches the real network — fully contained and ethical

---

## Tools Used

| Tool | Purpose |
|---|---|
| **VirtualBox** | Hypervisor that runs all virtual machines on a single laptop |
| **Wazuh** | Open-source SIEM, EDR, and log management platform — detects and alerts on threats |
| **Kali Linux** | Penetration testing OS — used to simulate all attacks |
| **Nmap** | Network scanner — maps open ports and running services on target systems |
| **Hydra** | Brute force tool — automates rapid password guessing attacks |
| **Metasploit** | Exploitation framework — delivers payloads and establishes remote access |
| **Wireshark** | Packet analyser — captures and inspects raw network traffic during attacks |

---

## Attack Simulations

Each simulation follows a structured format: **attack execution → Wazuh detection → incident response report.**

| # | Attack | Technique | Windows Event ID Triggered | Status |
|---|---|---|---|---|
| 1 | [Network Reconnaissance](./attack-simulations/01-nmap-recon/) | Nmap port scan | 5156, 5157 | 🔲 Planned |
| 2 | [SMB Brute Force](./attack-simulations/02-smb-bruteforce/) | Hydra password spray | 4625 — Failed logon | 🔲 Planned |
| 3 | [RDP Brute Force](./attack-simulations/03-rdp-bruteforce/) | Hydra RDP attack | 4625 — Failed logon | 🔲 Planned |
| 4 | [Registry Persistence](./attack-simulations/04-registry-persistence/) | Malicious run key added | 4657 — Registry value modified | 🔲 Planned |
| 5 | [Unauthorised Admin Account](./attack-simulations/05-admin-account/) | net user /add command | 4720, 4732 — Account created | 🔲 Planned |
| 6 | [Reverse Shell](./attack-simulations/06-reverse-shell/) | Metasploit meterpreter | 4688 — Suspicious process | 🔲 Planned |

---

## Incident Response Reports

Each IR report documents the attack as a SOC analyst would — including timeline, indicators of compromise (IOCs), affected systems, and recommended remediation.

| Report | Attack Covered | Status |
|---|---|---|
| [IR-001 — Reconnaissance](./incident-reports/IR-001-recon.md) | Nmap port scan detection and analysis | 🔲 Planned |
| [IR-002 — SMB Brute Force](./incident-reports/IR-002-smb-bruteforce.md) | Failed logon spike investigation | 🔲 Planned |
| [IR-003 — RDP Brute Force](./incident-reports/IR-003-rdp-bruteforce.md) | RDP attack detection and lockout analysis | 🔲 Planned |
| [IR-004 — Registry Persistence](./incident-reports/IR-004-persistence.md) | Persistence mechanism identification | 🔲 Planned |
| [IR-005 — Admin Account Creation](./incident-reports/IR-005-admin-account.md) | Privilege escalation via rogue account | 🔲 Planned |
| [IR-006 — Reverse Shell](./incident-reports/IR-006-reverse-shell.md) | Command and control session investigation | 🔲 Planned |

---

## Custom Detection Rules

Custom Wazuh rules written to detect Windows attack patterns beyond the default ruleset — tuned specifically for this lab environment.

| Rule File | Detects |  Status |
|---|---|---|
| [windows-bruteforce.xml](./detection-rules/windows-bruteforce.xml) | Repeated Event ID 4625 — brute force threshold alert | 🔲 Planned |
| [registry-persistence.xml](./detection-rules/registry-persistence.xml) | Suspicious registry run key modifications | 🔲 Planned |
| [new-admin-account.xml](./detection-rules/new-admin-account.xml) | Unauthorised privileged account creation | 🔲 Planned |
| [suspicious-process.xml](./detection-rules/suspicious-process.xml) | Abnormal process spawned from unexpected parent | 🔲 Planned |

---

## Scripts

Python scripts built to automate common SOC analyst tasks.

| Script | Purpose | Status |
|---|---|---|
| [log-parser.py](./scripts/log-parser.py) | Parses Wazuh alert logs and generates a clean summary report | 🔲 Planned |
| [ioc-extractor.py](./scripts/ioc-extractor.py) | Extracts indicators of compromise (IPs, usernames, hashes) from logs | 🔲 Planned |

---

## Setup Documentation

| Guide | Description |
|---|---|
| [VM Configuration](./setup/vm-configurations.md) | VirtualBox setup, VM specs, and network adapter configuration |
| [Wazuh Installation](./setup/wazuh-install.md) | Step-by-step Wazuh manager installation on Ubuntu Server 26.04 |
| [Windows Server Setup](./setup/windows-server-setup.md) | Windows Server 2019 installation and Wazuh agent deployment |
| [Network Topology](./setup/network-topology.png) | Visual diagram of the full lab network |

---

## Key Skills Demonstrated

- ✅ SIEM deployment and configuration (Wazuh)
- ✅ Virtual network design and segmentation
- ✅ Windows Active Directory attack simulation
- ✅ Threat detection using Windows Event IDs
- ✅ Custom Wazuh detection rule writing
- ✅ Incident response documentation
- ✅ Python scripting for SOC task automation

---

## Project Status

| Phase | Description | Status |
|---|---|---|
| Phase 1 | Lab build — VMs, networking, Wazuh SIEM | ✅ Complete |
| Phase 2 | Windows Server 2019 setup + Wazuh agent | 🔄 In progress |
| Phase 3 | Attack simulations | 🔲 Planned |
| Phase 4 | Custom Wazuh detection rules | 🔲 Planned |
| Phase 5 | Incident response reports | 🔲 Planned |
| Phase 6 | Python automation scripts | 🔲 Planned |

---

*This lab is built and maintained for educational purposes only. All attacks are performed in an isolated virtual environment against machines I own and control.*