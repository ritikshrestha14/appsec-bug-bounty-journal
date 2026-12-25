# Lab 02: OWASP Juice Shop - SQLi Auth Bypass & Basket IDOR

- **Date:** December 25, 2026
- **Environment:** Dell Latitude 5300 (Kali Linux), Docker (`bkimminich/juice-shop` bound strictly to `127.0.0.1:3000`), Burp Suite Community Edition v2026.11.2 + FoxyProxy (`127.0.0.1:8080`)
- **SY0-701 Alignment:** Domain 2 (Vulnerabilities & Mitigations - Injection, Broken Access Control) & Domain 4 (Security Operations / Validation)

## Summary
Progressed from unauthenticated reconnaissance and schema disclosure (Lab 01) to authentication bypass and object-level authorization testing against a local OWASP Juice Shop instance. Confirmed an SQL injection login bypass on `POST /rest/user/login` and an Insecure Direct Object Reference (IDOR / BOLA) flaw on `GET /rest/basket/{id}`.

## Finding 1: Authentication Bypass via SQL Injection (`POST /rest/user/login`)
- **Endpoint:** `POST /rest/user/login`
- **Payload:** `{"email":"admin@juice-sh.op'--","password":"anything"}`
- **Observation:** The backend concatenated the `email` field directly into a SQL query, allowing `--` to comment out the password check. Burp Suite Repeater returned `HTTP/1.1 200 OK` (`Content-Length: 784`) containing a valid admin JWT (`authentication.token`).
- **Impact:** Complete account takeover of privileged accounts without knowing the password.
- **Remediation:** Replace raw SQL string concatenation with parameterized queries (prepared statements) or safe ORM methods, and enforce proper password verification server-side.

![SQLi Admin Login Bypass in Burp Repeater](02-sqli-admin-login-bypass.png)

## Finding 2: Broken Access Control / IDOR (`GET /rest/basket/{id}`)
- **Endpoint:** `GET /rest/basket/{id}`
- **Observation:** While authenticated with a standard throwaway user account (`Authorization: Bearer <user1_token>`), modifying the basket ID in the URL path to another user's ID (e.g., `/rest/basket/1`) returned `HTTP/1.1 200 OK` with that other basket's JSON data.
- **Impact:** Unauthorized horizontal access to other users' shopping basket data due to missing server-side ownership validation.
- **Remediation:** Enforce server-side authorization (object-level ownership checks) on every request—verify that the requested basket ID belongs to the authenticated user's session/JWT subject rather than trusting client-supplied IDs alone.

![Basket IDOR in Burp Repeater](02-idor-basket-access.png)
