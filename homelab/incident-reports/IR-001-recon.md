# IR-001 — Network Reconnaissance

## Summary
An attacker host (Kali, 192.168.56.102) ran three Nmap scans against the Windows Server 2019 target (192.168.56.104). **Wazuh's default ruleset did not detect the scans.** The only Wazuh alert in the window (Rule 60112, audit policy changed) was caused by my own audit-policy configuration during lab setup, not by the scan. This is recorded as a detection gap, to be closed with a custom rule.

## Timeline
| Time | Event |
|---|---|
| 05:35 | Basic Nmap scan launched from Kali |
| 05:37 | Service version scan (`-sV -Pn`) launched |
| 05:42 | Aggressive scan (`-A`) launched |
| 05:53 | Wazuh Rule 60112 fired (audit policy change from lab configuration, unrelated to the scan) |

## Findings From Nmap
- Open ports: 135 (RPC), 139 / 445 (SMB), 3389 (RDP), 5985 (WinRM)
- OS guess: Windows Server 2022 (96% confidence). The target is actually Server 2019, so the fingerprint was wrong.
- Hostname exposed via SMB/RDP: `WIN-[redacted]`
- SMB signing not required, so SMB relay attacks are possible
- RDP exposed, so it is a candidate for brute-force attempts

## Wazuh Detection
| | |
|---|---|
| Scan detected? | **No.** No alert was generated for any of the three scans |
| Alert observed | Rule 60112, level 8, Windows Event ID 4719 (audit policy changed), fired 4 times |
| Cause of alert | Administrator (SID -500) changing audit policy during lab setup, not attacker activity |

### Why the scan was missed
Default Wazuh Windows rules alert on logon, account and policy events, not on inbound connection attempts. Detecting a port scan needs either Windows Filtering Platform connection logging (Event IDs 5156 / 5157) forwarded to Wazuh with a frequency-based rule, or a network IDS.

## Indicators of Compromise
- Source IP: 192.168.56.102 (Kali)
- Target IP: 192.168.56.104 (Windows Server 2019)
- Tool: Nmap 7.99

## Remediation Recommendations
1. Enable Windows Filtering Platform connection auditing and write a custom Wazuh rule that alerts when one source connects to many ports in a short window
2. Add a network-based IDS (e.g. Suricata) feeding into Wazuh
3. Restrict which hosts can reach SMB, RDP and WinRM
4. Require SMB signing to prevent relay attacks
5. Alert on audit policy changes made outside an approved change window
