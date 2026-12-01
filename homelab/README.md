# Home SOC Lab

A home Security Operations Centre lab on a segmented virtual network: Wazuh SIEM monitoring a Windows Server 2019 target, with Kali Linux as the attacker. Each attack is run, checked against Wazuh and written up as an incident report.

## Incident reports

| Report | What it covers |
|---|---|
| [IR-001 — Network Reconnaissance](./incident-reports/IR-001-recon.md) | Nmap scans against Windows Server 2019. Default Wazuh rules missed the scan, so the report documents the detection gap and how to close it |

## Lab architecture

| VM | OS | IP | Role |
|---|---|---|---|
| Kali Linux | Kali Linux 2026 | 192.168.56.102 | Attacker |
| Ubuntu Server | Ubuntu Server 26.04 LTS | 192.168.56.103 | Wazuh SIEM manager |
| Windows Server 2019 | Windows Server 2019 | 192.168.56.104 | Target, with Wazuh agent |

- All VMs share an isolated VirtualBox **host-only network** (`192.168.56.0/24`)
- Kali and Ubuntu have a second **NAT adapter** for updates only
- Windows Server is **host-only**, with no external network access, so attack traffic never leaves the lab

## Tools

VirtualBox · Wazuh · Kali Linux · Nmap · Windows Server 2019 · Ubuntu Server

## Status

- Lab build (VMs, networking, Wazuh manager): complete
- Windows Server 2019 with Wazuh agent: complete
- First attack simulation and incident report (IR-001): complete

**Currently building:** a custom Wazuh rule for port-scan detection, then a brute-force simulation with Hydra and incident report IR-002.

---

*Built for education only. All attacks run in an isolated virtual network against machines I own.*
