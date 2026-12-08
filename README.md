# Данил Гранцев — аналитик по безопасности · Blue Team / Application Security

Инженер по инфраструктуре с фокусом на безопасность. **Почти 3 года** end-to-end сопровождения финтех-платформы в продакшене.
Перехожу в **SOC L1 / Blue Team** (и Application Security): Linux, Docker, реагирование на инциденты, защита PII —
плюс домашняя лаборатория для threat detection (Wazuh SIEM, Suricata IDS, IR-отчёты).

📍 Вьетнам (UTC+7) · готов к удалённой работе · английский B1 · [Telegram](https://t.me/rezzodan) · malooyy6@gmail.com

🇬🇧 [English version](https://github.com/Rezzodan/Portfolio)

Кейсы Full-Stack (отдельный трек): [fullstack-portfolio](https://github.com/Rezzodan/fullstack-portfolio)

## Резюме

| Роль | На русском | English |
|------|------------|---------|
| Аналитик по безопасности (SOC L1) · Blue Team | [PDF](resume/Danil-Grantsev-soc-analyst-ru.pdf) | [PDF](resume/Danil-Grantsev-soc-analyst.pdf) |
| Специалист по Application Security | [PDF](resume/Danil-Grantsev-appsec-ru.pdf) | [PDF](resume/Danil-Grantsev-appsec.pdf) |

## Домашняя лаборатория и threat detection

| Проект | Почему это важно |
|---------|----------------|
| [SIEM на Wazuh](cybersecurity/SIEM/) | Детекция по логам DVWA; стандартные правила пропускали логическую SQL-инъекцию — написал и проверил своё правило в `wazuh-logtest` |
| [Сетевая IDS на Suricata](cybersecurity/ids-suricata/) | IDS на LAN и Docker; разбор алертов в Wireshark / tcpdump |
| [Монитор SSH-брутфорса](cybersecurity/purplebot/) | Детекция на Python с GeoIP, Telegram, тестами и CI |
| [Отчёты об инцидентах](cybersecurity/incident-response/) | 5+ расследований (DoS, brute force, DNS): доказательства, первопричина, remediation · NIST CSF |

## Прод-бэкграунд по безопасности

Из роли на финтех-платформе (см. резюме): эксплуатация **7 сервисов** на self-hosted Linux, **7+ инцидентов** в продакшене, защита PII (маскирование логов, HMAC-вебхуки, JWT API), снижение business-logic рисков в CRM-автоматизации.

## Репозиторий

| Папка | Содержимое |
|--------|----------|
| [`cybersecurity/`](cybersecurity/) | Домашняя лаборатория: detection, IR, аудит, анализ атак |
| [`certificates/`](certificates/) | Google Cybersecurity Certificate (4 из 8), Stepik C |
| [`resume/`](resume/) | Резюме Security Analyst и Application Security |
| [`development/`](development/) | Перенесено → [fullstack-portfolio](https://github.com/Rezzodan/fullstack-portfolio) |

## Стек

**Security & Blue Team:** Wazuh SIEM · Suricata IDS · Wireshark · tcpdump · Nmap · IR · NIST CSF · OWASP Top 10

**Infrastructure & Ops:** Linux · Docker · Traefik · TLS · DNS · Postfix / SPF / DKIM · Bash · GitHub Actions

**Development background:** Python · C# / ASP.NET Core · TypeScript / React · PostgreSQL
