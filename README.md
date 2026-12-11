# Danil Grantsev — SOC Analyst (L1) · Blue Team

Information security specialist: security monitoring and alert triage, incident response, detection rules in a SIEM
(Wazuh) and network IDS (Suricata). Since March 2024 (about 2 years 9 months) working with a production fintech
platform that processes clients' personal and financial data.

📍 Vietnam · Remote · English B2 · Telegram [@rezzodan](https://t.me/rezzodan) · malooyy6@gmail.com

## Resume

| Role | PDF |
|------|-----|
| SOC Analyst (L1) · Blue Team | [Download](resume/Danil-Grantsev-soc-analyst.pdf) |

## Detection practice

| Project | What it shows |
|---------|---------------|
| [SIEM with Wazuh](cybersecurity/SIEM/) | Web-log detection on DVWA; default rules missed boolean SQL injection — wrote and checked a custom rule in `wazuh-logtest` |
| [Network IDS with Suricata](cybersecurity/ids-suricata/) | IDS on LAN and Docker interfaces; alert analysis in Wireshark / tcpdump, tuning decisions |
| [SSH brute-force monitor](cybersecurity/purplebot/) | Detection automation in Python: thresholds, GeoIP, Telegram alerts, tests and CI |
| [Incident response reports](cybersecurity/incident-response/) | Google Cybersecurity course scenarios (SYN flood, DNS failure, brute force, ICMP flood): evidence, likely cause, remediation. The ICMP flood write-up is mapped to NIST CSF |

## Production work

Software Engineer (Security & Infrastructure) in fintech since March 2024:

- **7+ production incidents** investigated and resolved: log analysis, root cause, recovery, runbooks
- **Personal data protection** — passports and credit histories: PII masking in logs, secrets kept out of code
- **Access separation** between 4 user domains across 7 services, perimeter behind Traefik with TLS
- **Safe handling of untrusted files** before they reach the CRM; Linux / Docker hardening; SPF / DKIM

## Repository

| Folder | Contents |
|--------|----------|
| [`cybersecurity/`](cybersecurity/) | Detection practice, incident notes, audit, attack analysis |
| [`certificates/`](certificates/) | Google Cybersecurity Certificate (4 of 8 courses) |
| [`resume/`](resume/) | SOC Analyst (L1) resume |

## Stack

**SOC:** alert triage · log analysis · event correlation · rule tuning · incident reports

**SIEM / IDS / analysis:** Wazuh · Suricata · Wireshark · tcpdump · Nmap · Kali Linux · Metasploitable 2 · DVWA

**Frameworks:** MITRE ATT&CK · NIST CSF · OWASP Top 10

**Networking:** TCP/IP · DNS · HTTP(S) · TLS · SMTP (SPF / DKIM)

**Infrastructure:** Linux · Docker · Traefik · PostgreSQL · GitHub Actions · secrets management · Python · Bash
