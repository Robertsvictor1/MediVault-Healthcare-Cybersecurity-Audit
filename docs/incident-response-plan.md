# Incident Response Plan — MediVault Health Systems
*Aligned with NIST SP 800-61*

## 1. Preparation
- Deploy Suricata IDS and configure custom rules
- Harden firewall (UFW/pfSense)
- Implement MFA for all admin accounts
- Maintain asset inventory
- Train staff on phishing and social engineering
- Establish secure logging (Wazuh/Splunk)

## 2. Identification
### Detection Sources
- Suricata alerts (e.g., SQLi detection)
- Firewall logs
- Web server logs
- SIEM correlation alerts
- User reports

### Identification Criteria
- Unauthorized access attempts
- SQL injection attempts
- Suspicious login patterns
- Unusual outbound traffic
- Failed authentication spikes

## 3. Containment
### Short-Term
- Block malicious IPs
- Disable compromised accounts
- Isolate affected systems
- Capture volatile memory if needed

### Long-Term
- Patch vulnerabilities
- Reset credentials
- Rebuild compromised systems
- Strengthen firewall and IDS rules

## 4. Eradication
- Remove malware or malicious scripts
- Patch vulnerable services
- Disable unused services
- Validate system integrity
- Review logs for persistence mechanisms

## 5. Recovery
- Restore systems from clean backups
- Re-enable services gradually
- Monitor logs for anomalies
- Conduct post-incident scanning
- Validate system performance

## 6. Lessons Learned
- Conduct post-incident review within 72 hours
- Update the IR plan based on findings
- Improve detection rules (Suricata)
- Update firewall policies
- Provide additional staff training
