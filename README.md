# Данил Гранцев — SOC Analyst (L1) · Blue Team

Специалист по информационной безопасности: мониторинг и триаж событий безопасности, реагирование на инциденты,
правила детекта в SIEM (Wazuh) и сетевой IDS (Suricata). С марта 2024 (около 2 лет 9 месяцев) работаю с
продакшен-платформой в финтехе, которая обрабатывает персональные и финансовые данные клиентов.

📍 Вьетнам · удалённо · английский B2 · Telegram [@rezzodan](https://t.me/rezzodan) · malooyy6@gmail.com

🇬🇧 [English version](https://github.com/Rezzodan/Portfolio)

## Резюме

| Роль | На русском | English |
|------|------------|---------|
| SOC Analyst (L1) · Blue Team | [PDF](resume/Danil-Grantsev-soc-analyst-ru.pdf) | [PDF](resume/Danil-Grantsev-soc-analyst.pdf) |

## Практика детекта

| Проект | Что показывает |
|---------|----------------|
| [SIEM на Wazuh](cybersecurity/SIEM/) | Детекция по веб-логам DVWA; стандартные правила пропускали логическую SQL-инъекцию — написал и проверил своё правило в `wazuh-logtest` |
| [Сетевая IDS на Suricata](cybersecurity/ids-suricata/) | IDS на LAN и Docker; разбор алертов в Wireshark / tcpdump, решения по тюнингу |
| [Монитор SSH-брутфорса](cybersecurity/purplebot/) | Автоматизация детекта на Python: пороги, GeoIP, алерты в Telegram, тесты и CI |
| [Отчёты об инцидентах](cybersecurity/incident-response/) | Учебные сценарии Google Cybersecurity (SYN flood, отказ DNS, brute force, ICMP flood): доказательства, вероятная причина, remediation. Разбор ICMP flood сопоставлен с NIST CSF |

## Работа в продакшене

Software Engineer (Security & Infrastructure) в финтехе с марта 2024:

- **7+ продакшен-инцидентов** разобрано и закрыто: анализ логов, первопричина, восстановление, runbooks
- **Защита персональных данных** — паспорта и кредитные истории: маскирование PII в логах, секреты вне кода
- **Разграничение доступа** между 4 контурами пользователей на 7 сервисах, периметр за Traefik с TLS
- **Безопасная обработка недоверенных файлов** до попадания в CRM; hardening Linux / Docker; SPF / DKIM

## Репозиторий

| Папка | Содержимое |
|--------|----------|
| [`cybersecurity/`](cybersecurity/) | Практика детекта, разборы инцидентов, аудит, анализ атак |
| [`certificates/`](certificates/) | Google Cybersecurity Certificate (4 из 8) |
| [`resume/`](resume/) | Резюме SOC Analyst (L1) на русском и английском |

## Стек

**SOC:** триаж алертов · анализ логов · корреляция событий · тюнинг правил · IR-отчёты

**SIEM / IDS / анализ:** Wazuh · Suricata · Wireshark · tcpdump · Nmap · Kali Linux · Metasploitable 2 · DVWA

**Фреймворки:** MITRE ATT&CK · NIST CSF · OWASP Top 10

**Сети:** TCP/IP · DNS · HTTP(S) · TLS · SMTP (SPF / DKIM)

**Инфраструктура:** Linux · Docker · Traefik · PostgreSQL · GitHub Actions · управление секретами · Python · Bash
