# Danil Grantsev — SOC Analyst · Blue Team

Information security specialist: security monitoring and incident response, rule tuning in a SIEM
(Wazuh) and alert verification for a network IDS (Suricata). Since March 2024 working on a fintech platform (10,000+ clients, 1,500+ partners)
that processes personal data and credit histories.

📍 Vietnam · Remote · English B2 · Telegram [@rezzodan](https://t.me/rezzodan) · malooyy6@gmail.com

## Resume

| Role | PDF |
|------|-----|
| SOC Analyst · Blue Team | [Download](resume/Danil-Grantsev-soc-analyst.pdf) |

## Detection practice

| Project | What it shows |
|---------|---------------|
| [SIEM with Wazuh](cybersecurity/SIEM/) | Web-attack detection from logs; review of default-rule gaps and custom rules checked in `wazuh-logtest` |
| [Network IDS with Suricata](cybersecurity/ids-suricata/) | IDS on LAN and Docker interfaces; alert analysis in Wireshark / tcpdump, tuning decisions |
| [SSH brute-force monitor](cybersecurity/purplebot/) | Detection automation in Python: threshold of 5 failed attempts, GeoIP, Telegram alerts, 12 tests and CI |
| [Incident response reports](cybersecurity/incident-response/) | Google Cybersecurity course scenarios (SYN flood, DNS failure, brute force, ICMP flood): evidence, likely cause, remediation. The ICMP flood write-up is mapped to NIST CSF |

## Production work

Information Security Specialist (SOC, Blue Team, Security & Infrastructure) in fintech since March 2024:

- **Incident triage and investigation** across Linux, Docker, Traefik and database logs: from alert verification to root cause and recovery
- **Wazuh SIEM tuning** guided by MITRE ATT&CK: custom decoders and correlation rules for web attacks
- **Network traffic analysis:** verifying Suricata alerts in Wireshark and tcpdump
- **Automation and response:** Python SSH brute-force monitoring, a knowledge base and playbooks for common incidents
- **Access segmentation** for 4 isolated role-based domains across 7 services; all external traffic goes through a single Traefik gateway (TLS 1.2/1.3, security headers), direct access to services and databases is closed
- **Data protection:** masking of sensitive data, secrets stored in environment variables
- **Web and API security:** multi-layer validation of incoming files (magic bytes, MIME types, signatures, document categories) before CRM upload, cryptographic verification of webhooks and sessions
- **Infrastructure and mail:** Linux hardening, Docker isolation, PostgreSQL backup checks, SPF / DKIM / DMARC and IP reputation monitoring
- **Third-party risk reduction:** led the security side of moving the partner domain from two SaaS solutions to internal services, keeping transaction and personal data processing within a controlled perimeter

## Repository

| Folder | Contents |
|--------|----------|
| [`cybersecurity/`](cybersecurity/) | Detection practice, incident notes, audit, attack analysis |
| [`certificates/`](certificates/) | Google Cybersecurity Certificate (6 of 9 courses) |
| [`resume/`](resume/) | SOC Analyst resume |

## Stack

**SOC:** information security · incident response · incident investigation · log analysis · server monitoring

**SIEM / IDS / analysis:** Wazuh · Suricata · network monitoring · traffic analysis · Wireshark · tcpdump · Nmap

**Frameworks:** MITRE ATT&CK · NIST CSF · OWASP Top 10

**Networking:** TCP/IP · DNS · HTTPS · SSL/TLS · SMTP (SPF / DKIM / DMARC)

**Infrastructure:** Linux · Debian · Docker · Traefik · PostgreSQL · CI/CD · GitHub Actions · secrets management · Python · Bash · SQL
