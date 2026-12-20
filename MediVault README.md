# MediVault Health Systems

### Cybersecurity Audit & Security Modernization | Final Capstone Project

**Victor N. Roberts**  
**Coding Temple Cybersecurity Program**

> **Project at a glance:** A healthcare-focused cybersecurity assessment and modernization case study combining hands-on security testing, intrusion detection, firewall validation, network architecture design, risk management, and incident response planning.

**Environment:** Authorized, simulated lab using DVWA and test data. No real patient records or production healthcare systems were tested.

---

## Executive Summary

MediVault Health Systems represents a mid-sized healthcare provider facing security risks as its infrastructure expands. This capstone examined a simulated environment for weaknesses that could threaten sensitive health information, availability, and operational resilience.

The work combined **practical validation** using Nmap, Wireshark, UFW, DVWA, and Suricata with **proposed modernization controls** covering network segmentation, encryption, identity security, centralized monitoring, and incident response. The goal was to connect observable technical findings to clear, risk-based recommendations for a healthcare setting.

### Highlights

- **Network reconnaissance:** Identified exposed SSH (22/tcp) and HTTP (80/tcp) services on the lab target using Nmap.
- **Traffic analysis:** Demonstrated that credentials submitted over HTTP could be read in a Wireshark capture.
- **Firewall testing:** Applied UFW rules to restrict SSH access and documented the need to validate exposure with follow-up scans.
- **Detection engineering:** Created a Suricata rule matching traffic to DVWA's SQL-injection module and confirmed an alert in `fast.log`.
- **Security planning:** Designed a segmented target architecture, documented ten risks, and prepared an incident response plan informed by NIST SP 800-61.

> **Evidence boundary:** The documented lab validates the activities above. HTTPS enforcement, VLAN deployment, centralized SIEM, MFA, and cloud hardening are **design recommendations or proposed controls**, unless additional implementation evidence is provided. A Suricata alert on the DVWA SQLi URL demonstrates detection of matching test traffic, not proof of identifying every SQL injection payload.

## Project Objectives

1. Assess exposed network services and web application security risks.
2. Evaluate data-in-transit protections through packet analysis.
3. Test host firewall restrictions and intrusion detection capabilities.
4. Design a defense-in-depth architecture for sensitive healthcare systems.
5. Prioritize remediation through a documented risk register.
6. Develop an actionable incident response framework.

## Tools & Technologies

| Area | Tools / technologies | Use in project |
| --- | --- | --- |
| Testing environment | Kali Linux, DVWA, Apache, MariaDB | Controlled vulnerable application and supporting services |
| Reconnaissance | Nmap | Port discovery, service identification, security assessment |
| Traffic analysis | Wireshark, tcpdump, curl | Inspect HTTP communications and generate test requests |
| Firewall | UFW | Apply and evaluate host-level access restrictions |
| Detection | Suricata | Load custom rule and review generated alerts |
| Web / TLS assessment | OWASP ZAP, SSL Labs | Identified in the assessment scope; results should be linked when available |
| Target architecture | pfSense, VLANs | Proposed perimeter protection and network segmentation |
| Monitoring / identity | Wazuh or Splunk, MFA, RBAC | Recommended future controls |
| Documentation | draw.io, reports and screenshots | Design, findings, and audit evidence |

## Approach

**1. Discover:** Inventory reachable services and document the baseline attack surface.  
**2. Assess:** Review HTTP traffic, application exposure, and access controls.  
**3. Design and remediate:** Apply selected lab controls and specify broader architectural improvements.  
**4. Validate:** Repeat targeted tests, inspect logs, and record observed results.  
**5. Report:** Translate findings into a prioritized risk register and improvement roadmap.

## Technical Walkthrough

### 1. DVWA lab and database setup

Configured Apache and MariaDB to host DVWA in the test environment. Database initialization and application access were checked before assessment. DVWA was deliberately used as an **insecure training target**, not a production-ready application.

### 2. Nmap reconnaissance

A SYN/service/OS scan identified SSH and HTTP exposure on the test machine. Additional script-based checks indicated an accessible Apache `/server-status/` endpoint, which can disclose operational details if not appropriately restricted.

**Security relevance:** Reduce unnecessary service exposure, limit administrative ports to trusted networks, and constrain diagnostic endpoints.

### 3. Wireshark: plaintext HTTP credentials

Captured HTTP POST traffic to demonstrate how credentials can appear in packet payloads when transport encryption is absent. This observation supports the recommendation to use HTTPS with validated TLS settings and avoid transmitting sensitive information in plaintext.

**Security relevance:** Protect data in transit and test real applications for HTTPS enforcement.

### 4. Firewall hardening

Enabled UFW and configured a rule denying inbound TCP/22. The project used Nmap to assess exposed ports; confirmation that a port became *filtered* should be tied to a preserved post-change scan before being stated as a measured outcome.

### 5. Suricata detection validation

Built and loaded a custom signature for requests containing the DVWA SQL-injection module path. Used `curl` and `tcpdump` during structured lab testing, confirmed Suricata initialization, and reviewed `fast.log` for an alert.

**Important distinction:** The signature matched a URL pattern associated with a SQLi test page. It was not a comprehensive SQL-injection detection rule or a demonstration of blocking attacks.

## Findings & Risk Priorities

| ID | Finding / gap | Priority | Recommended response |
| --- | --- | --- | --- |
| R-01 | Plaintext HTTP credentials | Critical | Enforce HTTPS/TLS, redirects, and HSTS where appropriate |
| R-02 | Weak separation of sensitive systems | High | Segment Admin, Clinical, Guest, and Server networks with restrictive ACLs |
| R-03 | Apache `/server-status/` exposed | Medium | Disable or tightly restrict endpoint access |
| R-04 | SSH reachable on assessed host | High | Restrict administration paths; use keys and stronger privileged access controls |
| R-05 | Missing formal incident response process | High | Establish playbooks, ownership, communications, and exercises |
| R-06 | Database access control concerns | Medium | Apply least privilege, rotate credentials, and audit access |
| R-07 | No centralized monitoring | Medium | Forward relevant logs to a SIEM and configure alerting |
| R-08 | Administrative MFA gap | High | Require MFA for privileged accounts |
| R-09 | Inconsistent cloud security baseline | High | Standardize IAM, storage, and configuration reviews |
| R-10 | Unvalidated backup restoration | Low | Schedule restore tests and integrity checks |

**Note:** This register combines observed lab findings with architecture/governance gaps identified in the capstone scenario. It is not a production-environment audit or a verified HIPAA compliance determination.

## Proposed Modernization Architecture

The target design places a firewall and IDS/IPS layer at the perimeter, public web/API services in a DMZ, sensitive database and HR systems in restricted internal segments, and administrative tools in a separately controlled management network.

Recommended controls include:

- **Segmentation:** Admin, Clinical, Guest, and Server VLANs with explicit allow rules.
- **Identity:** MFA, role-based access control, and least-privilege administration.
- **Encryption:** TLS for data in transit and appropriate encryption for stored sensitive data.
- **Observability:** Centralized collection of network, system, web, and IDS events.
- **Resilience:** Encrypted backups and tested recovery procedures.

These are **proposed design elements**, not all validated deployments within the lab.

## Incident Response Plan

The capstone includes an incident response lifecycle informed by **NIST SP 800-61**:

1. **Preparation:** Define roles, inventory assets, enable security logging, and train personnel.
2. **Identification:** Triage Suricata, firewall, web, and user-reported events.
3. **Containment:** Isolate affected hosts, limit malicious access, and preserve evidence.
4. **Eradication:** Remove malicious artifacts, remediate root causes, and verify integrity.
5. **Recovery:** Restore trusted services and monitor for recurrence.
6. **Lessons learned:** Review response effectiveness and update controls and playbooks.

## Evidence & Documentation

The capstone describes **13 lab evidence items** across these categories:

- DVWA, Apache, and MariaDB initialization
- Nmap reconnaissance and service exposure
- Wireshark HTTP credential capture
- UFW firewall configuration
- Suricata rule setup, engine/runtime status, and `fast.log` alert
- `tcpdump` and `curl` traffic testing

When publishing supporting material, organize it into `docs/`, `architecture/`, `assessments/`, `detection/`, `incident-response/`, `risk-management/`, `evidence/`, and `reports/`. Add working links to screenshots, diagrams, and the full report once the files are uploaded.

## Limitations & Next Steps

- Preserve **before-and-after scan evidence** for claims of reduced attack surface or vulnerability counts.
- Implement and retest **HTTPS/TLS** before describing encryption as enforced.
- Build and document **VLAN/ACL, MFA, and SIEM** proof of implementation if extending the lab.
- Enhance Suricata signatures with more precise request/payload logic and test both false positives and false negatives.
- Conduct structured remediation verification and repeated testing.
- Treat HIPAA alignment as a **security design objective**, not a certification or legal compliance conclusion.

## Ethical & Security Notice

All testing described here belongs to a controlled educational lab. Do not reproduce scans or attack simulations against systems you do not own or have explicit authorization to assess. Public evidence should be sanitized to remove credentials, tokens, personal information, and sensitive infrastructure details.

## Author

**Victor N. Roberts**  
Cybersecurity Capstone | Coding Temple Cybersecurity Program

---

*This repository presents a practical educational case study in security assessment, detection validation, risk analysis, and healthcare-focused security architecture.*
