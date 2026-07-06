# IR-001 — Network Reconnaissance

## Summary
Attacker performed network reconnaissance against Windows Server 2022 using Nmap from 192.168.56.102. Audit policy changes made during lab configuration were detected by Wazuh (Rule 60112).

## Timeline
| Time | Event |
|---|---|
| 05:35 | Basic Nmap scan launched from Kali |
| 05:37 | Service version scan (-sV -Pn) launched |
| 05:42 | Aggressive scan (-A) launched |
| 05:53 | Wazuh alert fired — Rule 60112 |

## Findings From Nmap
- Open ports: 135, 139, 445, 3389, 5985
- OS identified: Windows Server 2022 (96% confidence)
- Hostname exposed: WIN-[redacted]
- SMB signing not required — relay attack possible
- RDP open — brute force target identified

## Wazuh Detection
- Rule ID: 60112
- Rule Level: 8 (Medium)
- Event ID: 4719
- Description: Windows Audit Policy changed
- Actor: Administrator (SID -500)
- Fired: 4 times

## Indicators of Compromise
- Source IP: 192.168.56.102 (Kali)
- Target IP: 192.168.56.104 (Windows Server)
- Tool used: Nmap 7.99

## Compliance Impact
| Framework | Control Triggered |
|---|---|
| PCI DSS | 10.6.1 |
| HIPAA | 164.312.b |
| NIST 800-53 | AU.6 |

## Remediation Recommendations
1. Implement network-based IDS to detect port scanning
2. Restrict which hosts can initiate connections to sensitive ports
3. Enable SMB signing to prevent relay attacks
4. Monitor for audit policy changes outside change management windows