# Данил Гранцев — SOC Analyst · Blue Team

Специалист по информационной безопасности: мониторинг и триаж событий безопасности, реагирование на инциденты,
правила детекта в SIEM (Wazuh) и сетевой IDS (Suricata). С марта 2024 работаю с финтех-платформой
(10 000+ клиентов, 1 500+ партнёров), которая обрабатывает персональные данные и кредитные истории.

📍 Вьетнам · удалённо · английский B2 · Telegram [@rezzodan](https://t.me/rezzodan) · malooyy6@gmail.com

🇬🇧 [English version](https://github.com/Rezzodan/Portfolio)

## Резюме

| Роль | Резюме |
|------|--------|
| SOC Analyst · Blue Team | [PDF](resume/Danil-Grantsev-soc-analyst-ru.pdf) |

## Практика детекта

| Проект | Что показывает |
|---------|----------------|
| [SIEM на Wazuh](cybersecurity/SIEM/) | Детекция по веб-логам DVWA; стандартные правила пропускали логическую SQL-инъекцию — написал и проверил своё правило в `wazuh-logtest` |
| [Сетевая IDS на Suricata](cybersecurity/ids-suricata/) | IDS на LAN и Docker; разбор алертов в Wireshark / tcpdump, решения по тюнингу |
| [Монитор SSH-брутфорса](cybersecurity/purplebot/) | Автоматизация детекта на Python: пороги, GeoIP, алерты в Telegram, тесты и CI |
| [Отчёты об инцидентах](cybersecurity/incident-response/) | Учебные сценарии Google Cybersecurity (SYN flood, отказ DNS, brute force, ICMP flood): доказательства, вероятная причина, remediation. Разбор ICMP flood сопоставлен с NIST CSF |

## Работа в продакшене

Специалист по информационной безопасности (SOC, Blue Team, Security & Infrastructure) в финтехе с марта 2024:

- **Триаж и расследование инцидентов** по логам Linux, Docker, Traefik и БД: от проверки алерта до поиска первопричины и восстановления
- **Тюнинг SIEM Wazuh** с опорой на MITRE ATT&CK: собственные декодеры и правила корреляции для веб-атак
- **Анализ сетевого трафика:** проверка алертов Suricata в Wireshark и tcpdump
- **Автоматизация и реагирование:** мониторинг SSH-брутфорса на Python, база знаний и плейбуки для типовых инцидентов
- **Сегментация доступа** для 4 ролевых контуров на 7 сервисах, единый шлюз Traefik с TLS 1.2/1.3
- **Защита данных:** маскирование чувствительных данных, секреты в переменных окружения
- **Безопасность веб-приложений и API:** проверка входящих файлов до загрузки в CRM, верификация вебхуков и сессий
- **Инфраструктура:** харденинг Linux, изоляция Docker, резервные копии PostgreSQL, SPF / DKIM / DMARC
- **Снижение рисков третьих сторон:** перевод партнёрского контура с двух SaaS-решений на внутренние сервисы

## Репозиторий

| Папка | Содержимое |
|--------|----------|
| [`cybersecurity/`](cybersecurity/) | Практика детекта, разборы инцидентов, аудит, анализ атак |
| [`certificates/`](certificates/) | Google Cybersecurity Certificate (6 из 9) |
| [`resume/`](resume/) | Резюме SOC Analyst |

## Стек

**SOC:** триаж алертов · анализ логов · расследование инцидентов · тюнинг правил · плейбуки

**SIEM / IDS / анализ:** Wazuh · Suricata · Wireshark · tcpdump · Nmap · Kali Linux · Metasploitable 2 · DVWA

**Фреймворки:** MITRE ATT&CK · NIST CSF · OWASP Top 10

**Сети:** TCP/IP · DNS · HTTP(S) · TLS · SMTP (SPF / DKIM / DMARC)

**Инфраструктура:** Linux · Debian · Docker · Traefik · PostgreSQL · CI/CD · GitHub Actions · управление секретами · Python · Bash · SQL
