# Botium Toys — Controls and Compliance Checklist

**Auditor:** Michalis Singh  
**Course:** Google Cybersecurity Professional Certificate  
**Audit Type:** Internal Security Audit  
**Scope:** Entire security program — all IT-managed assets, processes, and procedures

---

## Controls Assessment Checklist

*Question: Does Botium Toys currently have this control in place?*

### Administrative / Managerial Controls

| Control | In Place? | Notes |
|---|---|---|
| Least Privilege | ❌ No | All employees have access to internally stored data, including cardholder data and PII/SPII |
| Disaster Recovery Plans | ❌ No | No disaster recovery plans currently exist |
| Password Policies | ✅ Yes | A policy exists, but requirements are weak and not aligned with current complexity standards |
| Separation of Duties | ❌ No | Not implemented; no restriction on which roles can access sensitive data |

### Technical Controls

| Control | In Place? | Notes |
|---|---|---|
| Firewall | ✅ Yes | Firewall is in place with an appropriately defined set of security rules |
| Intrusion Detection System (IDS) | ❌ No | No IDS has been installed |
| Backups | ❌ No | No backups of critical data exist |
| Antivirus Software | ✅ Yes | Installed and monitored regularly by the IT department |
| Manual Monitoring, Maintenance & Intervention (Legacy Systems) | ✅ Yes | Legacy systems are monitored and maintained, though no regular schedule is defined |
| Encryption | ❌ No | Not used for credit card data accepted, processed, transmitted, or stored internally |
| Password Management System | ❌ No | No centralized system; causes productivity issues when employees need password resets |

### Physical / Operational Controls

| Control | In Place? | Notes |
|---|---|---|
| Locks (offices, storefront, warehouse) | ✅ Yes | Sufficient locks are in place at the physical location |
| CCTV Surveillance | ✅ Yes | Up-to-date closed-circuit television surveillance is in operation |
| Fire Detection / Prevention | ✅ Yes | Functioning fire alarm and sprinkler systems are in place |

---

## Compliance Checklist

*Question: Does Botium Toys currently adhere to this compliance best practice?*

### Payment Card Industry Data Security Standard (PCI DSS)

| Best Practice | Compliant? | Notes |
|---|---|---|
| Only authorized users have access to customers' credit card information | ❌ No | All employees can access cardholder data; no least privilege controls exist |
| Credit card data is stored, accepted, processed, and transmitted in a secure environment | ❌ No | No encryption; data is exposed in the internal database |
| Data encryption procedures are implemented for credit card transaction touchpoints | ❌ No | Encryption is explicitly not in use |
| Secure password management policies are adopted | ❌ No | Password policy is nominal; no centralized management system |

### General Data Protection Regulation (GDPR)

| Best Practice | Compliant? | Notes |
|---|---|---|
| E.U. customers' data is kept private and secured | ❌ No | No encryption; all employees can access PII/SPII |
| A plan exists to notify E.U. customers within 72 hours of a breach | ✅ Yes | Plan is established and documented |
| Data is properly classified and inventoried | ❌ No | Inadequate asset management; IT does not know which assets are at risk |
| Privacy policies, procedures, and processes are enforced and documented | ✅ Yes | Privacy policies have been developed and are enforced among IT staff and employees |

### System and Organizations Controls (SOC Type 1 & Type 2)

| Best Practice | Compliant? | Notes |
|---|---|---|
| User access policies are established | ❌ No | No least privilege or separation of duties implemented |
| Sensitive data (PII/SPII) is kept confidential | ❌ No | All employees can access sensitive customer data |
| Data integrity ensures data is consistent, complete, accurate, and validated | ✅ Yes | IT department has integrated controls to ensure data integrity |
| Data is available to individuals authorized to access it | ✅ Yes | Availability has been ensured by the IT department |

---

## Recommendations

Based on this audit, Botium Toys faces significant compliance and security risk. The following actions are recommended in order of urgency:

1. **Implement least privilege and separation of duties** — Immediately restrict access to cardholder data and PII/SPII to only the roles that require it. This single change addresses gaps across PCI DSS, GDPR, and SOC simultaneously.

2. **Enable encryption for credit card data** — All credit card data accepted, processed, transmitted, and stored must be encrypted. This is a foundational PCI DSS requirement and represents the most direct regulatory risk.

3. **Establish a disaster recovery plan and data backups** — The absence of both means a single incident could permanently disrupt business operations. Critical data should be backed up regularly and recovery procedures documented and tested.

4. **Deploy an Intrusion Detection System (IDS)** — The current setup relies on a firewall and antivirus alone. An IDS provides visibility into anomalous traffic and active threats that these tools do not catch.

5. **Strengthen the password policy and implement a centralized password management system** — The existing policy does not meet current complexity standards. A password manager would both enforce policy and reduce IT helpdesk burden.

6. **Formalize a monitoring schedule for legacy systems** — While legacy systems are currently monitored, the lack of a defined schedule and clear intervention procedures creates unpredictable risk exposure.

Addressing items 1 and 2 in the near term would have the most immediate impact on reducing both regulatory fines and data breach risk.