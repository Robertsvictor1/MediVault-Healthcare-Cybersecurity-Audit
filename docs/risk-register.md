# Risk Register & Mitigation Strategy — MediVault Health Systems

| Risk ID | Risk Description | Risk Level | Evidence | Detailed Mitigation Strategy |
| :--- | :--- | :--- | :--- | :--- |
| **R-01** | Unencrypted HTTP traffic exposing credentials and PHI | Critical | Wireshark POST capture showing plaintext credentials | Deploy HTTPS/TLS 1.2+; Enforce HSTS; Redirect all HTTP to HTTPS; Validate certificate using SSL Labs. |
| **R-02** | Lack of network segmentation between EMR, HR, and public web services | High | Architecture review | Implement VLANs: Admin, Clinical, Guest, Server; Apply ACLs to restrict lateral movement; Place the EMR database in an isolated Server VLAN. |
| **R-03** | Exposed Apache `/server-status` endpoint | Medium | Nmap vuln script detection | Disable `mod_status`; Restrict access to localhost only. |
| **R-04** | SSH port exposed to the public network | High | Nmap scan showing port 22 open | Restrict SSH to Admin VLAN; Disable password authentication; Enforce SSH key-based login; Enable MFA for privileged accounts. |
| **R-05** | No formal Incident Response Plan | High | Governance review | Implement NIST SP 800-61 IR lifecycle; Train staff on IR procedures; Conduct quarterly tabletop exercises. |
| **R-06** | Weak database access controls | Medium | MariaDB privilege review | Enforce least privilege; Rotate credentials; Enable MariaDB audit logging. |
| **R-07** | No SIEM or centralized logging | Medium | Logging review | Deploy Wazuh or Splunk Free; Forward Suricata, Apache, and system logs; Configure alerting for high-severity events. |
| **R-08** | Lack of MFA for admin accounts | High | Access control review | Enforce MFA for all admin accounts; Integrate with Azure AD / Microsoft Entra ID or equivalent IAM. |
| **R-09** | Inconsistent cloud configuration for the patient portal | High | Cloud config review | Harden cloud storage; enforce IAM policies. |
| **R-10** | No automated backup validation | Low | Backup review | Automate backup integrity checks; Perform monthly restore tests. |
