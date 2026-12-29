# Danil Grantsev — SOC Analyst · Blue Team

Information security specialist: security monitoring and alert triage, incident response, detection rules in a SIEM
(Wazuh) and network IDS (Suricata). Since March 2024 working on a fintech platform (10,000+ clients, 1,500+ partners)
that processes personal data and credit histories.

📍 Vietnam · Remote · English B2 · Telegram [@rezzodan](https://t.me/rezzodan) · malooyy6@gmail.com

## Resume

| Role | PDF |
|------|-----|
| SOC Analyst · Blue Team | [Download](resume/Danil-Grantsev-soc-analyst.pdf) |

## Detection practice

| Project | What it shows |
|---------|---------------|
| [SIEM with Wazuh](cybersecurity/SIEM/) | Web-log detection on DVWA; default rules missed boolean SQL injection — wrote and checked a custom rule in `wazuh-logtest` |
| [Network IDS with Suricata](cybersecurity/ids-suricata/) | IDS on LAN and Docker interfaces; alert analysis in Wireshark / tcpdump, tuning decisions |
| [SSH brute-force monitor](cybersecurity/purplebot/) | Detection automation in Python: thresholds, GeoIP, Telegram alerts, tests and CI |
| [Incident response reports](cybersecurity/incident-response/) | Google Cybersecurity course scenarios (SYN flood, DNS failure, brute force, ICMP flood): evidence, likely cause, remediation. The ICMP flood write-up is mapped to NIST CSF |

## Production work

Information Security Specialist (SOC, Blue Team, Security & Infrastructure) in fintech since March 2024:

- **Incident triage and investigation** across Linux, Docker, Traefik and database logs: from alert verification to root cause and recovery
- **Wazuh SIEM tuning** guided by MITRE ATT&CK: custom decoders and correlation rules for web attacks
- **Network traffic analysis:** verifying Suricata alerts in Wireshark and tcpdump
- **Automation and response:** Python SSH brute-force monitoring, a knowledge base and playbooks for common incidents
- **Access segmentation** for 4 role-based domains across 7 services, single Traefik gateway with TLS 1.2/1.3
- **Data protection:** masking of sensitive data, secrets stored in environment variables
- **Web and API security:** validation of incoming files before CRM upload, verification of webhooks and sessions
- **Infrastructure:** Linux hardening, Docker isolation, PostgreSQL backups, SPF / DKIM / DMARC
- **Third-party risk reduction:** migrated the partner domain from two SaaS solutions to internal services

## Repository

| Folder | Contents |
|--------|----------|
| [`cybersecurity/`](cybersecurity/) | Detection practice, incident notes, audit, attack analysis |
| [`certificates/`](certificates/) | Google Cybersecurity Certificate (6 of 9 courses) |
| [`resume/`](resume/) | SOC Analyst resume |

## Stack

**SOC:** alert triage · log analysis · incident investigation · rule tuning · playbooks

**SIEM / IDS / analysis:** Wazuh · Suricata · Wireshark · tcpdump · Nmap · Kali Linux · Metasploitable 2 · DVWA

**Frameworks:** MITRE ATT&CK · NIST CSF · OWASP Top 10

**Networking:** TCP/IP · DNS · HTTP(S) · TLS · SMTP (SPF / DKIM / DMARC)

**Infrastructure:** Linux · Debian · Docker · Traefik · PostgreSQL · CI/CD · GitHub Actions · secrets management · Python · Bash · SQL
