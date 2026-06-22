# Security Audit — Botium Toys

**Course:** Google Cybersecurity Professional Certificate  
**Framework:** NIST Cybersecurity Framework (NIST CSF)  
**Frameworks Evaluated:** PCI DSS · GDPR · SOC Type 1 & 2

---

## Overview

This project involved conducting an internal security audit for Botium Toys, a fictional small U.S. business with a growing online presence. The audit was scoped to the company's entire security program, covering all IT-managed assets, internal processes, and compliance obligations — including U.S. payment regulations and E.U. data protection law.

The audit followed the **Identify** function of the NIST CSF: assess existing assets, evaluate controls, and determine compliance gaps so the organization can prioritize risk mitigation.

---

## What I Did

1. Reviewed the IT manager's scope, goals, and risk assessment report
2. Mapped the company's current state against the Control Categories document (administrative, technical, and physical controls)
3. Completed a controls and compliance checklist, assessing 14 controls and 12 compliance best practices across 3 regulatory frameworks
4. Produced a written recommendation for the IT manager summarizing the highest-priority gaps

---

## Key Findings

| Category | In Place | Missing |
|---|---|---|
| Controls (14 total) | 6 | 8 |
| PCI DSS (4 practices) | 0 | 4 |
| GDPR (4 practices) | 2 | 2 |
| SOC 1 & 2 (4 practices) | 2 | 2 |

**Most critical gaps identified:**
- No least privilege or separation of duties — all employees could access cardholder data and customer PII/SPII
- No encryption on credit card data (violates PCI DSS)
- No disaster recovery plan or data backups
- No intrusion detection system (IDS)
- Weak password policy with no centralized management system

---

## Files

| File | Description |
|---|---|
| [`botium-toys-security-audit.md`](./botium-toys-security-audit.md) | Completed controls and compliance checklist with findings and recommendations |

---

## Skills Demonstrated

- Internal security auditing
- Risk assessment interpretation
- Controls evaluation (administrative, technical, physical)
- Compliance gap analysis (PCI DSS, GDPR, SOC)
- NIST CSF application
- Written security recommendations
