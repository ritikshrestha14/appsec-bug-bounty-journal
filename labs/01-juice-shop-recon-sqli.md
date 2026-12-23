# Lab 01: OWASP Juice Shop — Recon, Error Handling & SQL Injection

- **Date:** 2026-12-23
- **Environment:** Dell Latitude 5300 (Kali Linux), Docker (`bkimminich/juice-shop` on `127.0.0.1:3000`), Burp Suite Community Edition v2026.11.2
- **SY0-701 Alignment:** Domain 2.3 (Vulnerabilities), Domain 2.5 (Mitigations), Domain 4.3 (Vulnerability Management)

## Summary
Tested a local, intentionally vulnerable OWASP Juice Shop instance bound to loopback (`127.0.0.1:3000`). Chained passive proxy reconnaissance into unauthenticated configuration exposure, improper error handling, and a union-based SQL injection vulnerability in `GET /rest/products/search?q=`.

## Finding 1: Unauthenticated Admin Configuration Exposure
- **Endpoint:** `GET /rest/admin/application-configuration`
- **Observation:** Removing `If-None-Match` in Burp Repeater returned `HTTP/1.1 200 OK` with a `36,154`-byte JSON body without requiring authentication. Also noted permissive CORS (`Access-Control-Allow-Origin: *`).
- **Remediation:** Enforce server-side authentication and RBAC on admin/configuration endpoints, and restrict CORS to trusted origins.

![Unauthenticated Admin Configuration Exposure](01-admin-config-exposure.png)

## Finding 2: Improper Error Handling (`SQLITE_ERROR` Leak)
- **Endpoint:** `GET /rest/products/search?q=apple'S`
- **Observation:** Injecting a single quote broke the SQL query and returned `HTTP/1.1 500 Internal Server Error` with a verbose `SQLITE_ERROR` message, solving the Juice Shop **Error Handling** challenge.
- **Remediation:** Log stack traces and SQL errors server-side only; return generic `400`/`500` responses to clients.

![Improper Error Handling in Burp Repeater](01-error-handling-sqli.png)

## Finding 3: Union-Based SQL Injection (10 Columns)
- **Endpoint:** `GET /rest/products/search?q=`
- **Note:** The latest Juice Shop build uses **10 columns** in `Products` (older guides list 9). Confirmed via SQLite column-count mismatch error and updated the payload to:
  `GET /rest/products/search?q=qwert%27))%20UNION%20SELECT%20sql,2,3,4,5,6,7,8,9,10%20FROM%20sqlite_master--`
- **Impact:** Full database schema disclosure (`CREATE TABLE` statements from `sqlite_master`), solving the **Database Schema** challenge.
- **Remediation:** Use parameterized queries (prepared statements), strict input validation, and least-privilege DB accounts.

![Database Schema SQL Injection Solved](01-db-schema-sqli-solved.png)
