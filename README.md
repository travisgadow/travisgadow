# Travis Gadow

IT & technical support · Linux home lab · Workflow automation (n8n) · Moving to Berlin, December 2026

travisgadow@protonmail.com · [LinkedIn](https://www.linkedin.com/in/travisgadow)

Ab Ende Dezember 2026 in Berlin. Ich suche eine Ausbildung als Fachinformatiker für Systemintegration oder IT-System-Elektroniker (Beginn 2027) oder eine Einstiegsstelle im IT-Support. Deutsch: A2, Ziel B1.

**How I work:** I'm not a programmer. My work is workflow automation and operations: AI coding assistants write any code, and I deploy, test and debug it myself on Linux servers.

### DialHaven: Automation & Operations Specialist (since January 2026)
DialHaven is a small company in the San Francisco Bay Area that provides AI phone receptionists for small businesses. I work on the call pipeline: Twilio → voice bridge behind nginx on an Ubuntu VPS (systemd, TLS, SSH keys) → n8n post-call workflows (summary, lead log, e-mail and alerts).
- Traced a fault where every call was processed twice (two webhooks fired). The fix checks the call ID before writing anything.
- Reviewed the pipeline in September 2026 and traced faults in the logs, including a lead-logging step that failed silently.
- Daily off-server backups with integrity checks; health checks with alerts.
- Write-up: [DialHaven case study](DialHaven-case-study.md)

### Home lab
Ubuntu server with Docker, Tailscale, Pi-hole and local AI models. Favourite fix: a service silently fell back from GPU to CPU (about 10× slower) because it lacked device permissions. Fixed with a system-wide systemd unit.

### Before IT
Three years as a service technician at a GM dealership (2022–2025): electrical, sensor and CAN-bus diagnostics with diagnostic software, wiring diagrams and a multimeter.

### Skills
Troubleshooting · Linux (Ubuntu, Fedora) · systemd · Docker · nginx · SSH · Backups and restore · Networking basics (TCP/IP, DNS, DHCP) · Windows 10/11 · n8n · Webhooks/REST · Twilio

### Education and certificates
- Las Positas College: cybersecurity certificate coursework, 25 of 37 units (GPA 3.47): networking, Windows Server, Red Hat Linux, network security, Cisco CCNA 1
- Google IT Support Professional Certificate ([Credly](https://www.credly.com/go/INgqkve6))
- Google Cybersecurity, Data Analytics, AI and Project Management Professional Certificates (2026)
- German A2, studying toward B1
