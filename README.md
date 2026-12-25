# AppSec & Bug Bounty Journal

Hands-on web application security notes, lab write-ups, and testing methodology built on a dedicated **Kali Linux** workstation (**Dell Latitude 5300**) alongside my **CompTIA Security+ (SY0-701)** and **MRes ICT** studies.

> **Disclaimer:** All testing documented in this repository is performed strictly against local, intentionally vulnerable lab environments (e.g., OWASP Juice Shop bound to `127.0.0.1:3000`). No personal session cookies, tokens, or live third-party target data are stored here.

## Lab Setup
- **Testing Machine:** Dell Latitude 5300 (16 GB RAM, bare-metal Kali Linux)
- **Firewall:** `ufw` enabled (inbound denied, outbound allowed)
- **Proxy:** Burp Suite Community Edition v2026.11.2 + Firefox (FoxyProxy on `127.0.0.1:8080`)
- **Targets:** Docker (`bkimminich/juice-shop` on `127.0.0.1:3000`)
- **CLI Recon & Fuzzing:** `ffuf`, `seclists`, `subfinder`, `httpx`, `nuclei`, `katana`

## Labs Index
| Lab | Target | Focus Areas | SY0-701 Alignment | Write-up |
| :--- | :--- | :--- | :--- | :--- |
| 01 | OWASP Juice Shop | Passive Recon, Error Handling (`SQLITE_ERROR`), 10-Column UNION SQLi | Domain 2.3, 2.5, 4.3 | [View Lab 01](labs/lab-01/01-juice-shop-recon-sqli.md) |
| 02 | OWASP Juice Shop | SQLi Login Bypass (`POST /rest/user/login`), Basket IDOR (`GET /rest/basket/{id}`) | Domain 2 & Domain 4 | [View Lab 02](labs/lab-02/README.md) |
