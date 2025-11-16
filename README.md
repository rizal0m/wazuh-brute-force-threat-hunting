# 🛡 Wazuh Brute-Force Threat Hunting Project

## 📌 Project Summary
This project demonstrates how a SOC analyst detects and investigates a *Brute Force SSH attack* using *Wazuh SIEM/XDR*.  
The simulated adversary performed multiple invalid SSH login attempts, which triggered Wazuh security rules and generated alerts for security monitoring and incident investigation.

---

## 🧰 Tools Used
| Component | Purpose |
|----------|---------|
| *Wazuh Manager* | SIEM & log analysis engine |
| *Wazuh Dashboard* | Alert visualization, threat hunting |
| *Wazuh Indexer (OpenSearch)* | Storage & search engine for logs |
| *VirusTotal API* | Threat intelligence IP reputation lookup |
| *MITRE ATT&CK* | Attack classification & mapping |

---

## 🚨 Attack Scenario
A simulated attacker repeatedly attempted SSH access on the Wazuh server using *invalid credentials*.

| Detail | Value |
|--------|--------|
| *Attacker Source IP* | 192.168.1.250 |
| *Target System* | Wazuh Server |
| *Service* | SSH (Port 22) |
| *Technique* | Brute Force Login Attempts |

### 📝 Example Log Injected
Failed password for invalid user root from 192.168.1.250 port 5584 ssh2
---

## 🔍 Detection Details (Wazuh Alerts)
| Field | Value |
|-------|-------|
| *Rule ID* | 5716 |
| *Rule Name* | Authentication Failure |
| *MITRE Technique* | T1110 – Brute Force |
| *Tactic* | Credential Access |
| *Alert Level* | 10 (High) |

---

## 🧠 Threat Intelligence (VirusTotal Enrichment)
Source IP reputation lookup results:

| Result | Count |
|--------|-------|
| *Malicious* | 5 vendors |
| *Suspicious* | 1 vendor |
| *Harmless* | 10 vendors |

---

## 🧩 MITRE ATT&CK Mapping
| Category | Technique |
|---------|-----------|
| *Credential Access* | 🔐 *T1110 – Brute Force* |

---

## 🛡 Incident Response Recommendations
✔ Block malicious IP at firewall/WAF  
✔ Enable *Fail2Ban* or rate limiting on SSH  
✔ Enforce key-based SSH + MFA  
✔ Monitor for lateral movement  
✔ Review authentication policy and harden endpoints  

---

## 📁 Project Files Included
| File | Description |
|------|-------------|
| bruteforce_logs.json | Sample injected SSH brute force log events |
| ioc_list.txt | Indicators of compromise used in investigation |
| analysis_report.pdf | Full investigation & threat hunting report |
| README.md | Project documentation (this file) |

---

## 🏁 Conclusion
This project successfully demonstrates how Wazuh can detect and analyze brute-force attempts, enrich alerts using threat intelligence, and map findings to *MITRE ATT&CK* for structured incident response.

---

## 👤 Author
*Risal K (SOC Analyst Trainee)*  
📌 Cybersecurity | SOC Analyst | Threat Hunter
Linkedin:https://www.linkedin.com/in/muhammed-risal-456a1733b/

---

## ⭐ Support
If you like this project, consider giving the repository a *star* ⭐ on GitHub!


