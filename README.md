# Mediroza General Hospital — Black-Box Web Application Penetration Test

![NetworkWalks](https://img.shields.io/badge/NetworkWalks-Internship-blue)
![Cybersecurity Analyst](https://img.shields.io/badge/Role-Cybersecurity_Analyst-blueviolet)
![Batch](https://img.shields.io/badge/Batch-B084_%7C_Week_4-informational)
![Assessment](https://img.shields.io/badge/Type-Black--Box_Web_App_Pentest-orange)
![Critical Findings](https://img.shields.io/badge/Critical-2-red)
![High Findings](https://img.shields.io/badge/High-1-yellow)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?logo=kalilinux&logoColor=white)
![Ethical Hacking](https://img.shields.io/badge/Ethical_Hacking-2EA44F)
![Penetration Testing](https://img.shields.io/badge/Penetration_Testing-B22222)

> **Rules of Engagement & Legal Disclaimer:** This penetration test was conducted strictly for educational purposes under written client authorisation as part of the **NetworkWalks Cybersecurity Internship (Batch B084)**. All testing was restricted to the authorised target domain (`https://medirozahospital.com`). Social engineering, denial-of-service (DoS/DDoS), and out-of-scope infrastructure testing were explicitly excluded.

---

## Table of Contents
1. [Engagement Metadata & Scope](#1-engagement-metadata--scope)
2. [Executive Summary & Attack Chain](#2-executive-summary--attack-chain)
3. [Findings Summary Matrix](#3-findings-summary-matrix)
4. [Methodology & Tooling](#4-methodology--tooling)
5. [Phase 1: Reconnaissance & Enumeration](#5-phase-1-reconnaissance--enumeration)
6. [Phase 2: Technical Findings & Proof of Exploitation](#6-phase-2-technical-findings--proof-of-exploitation)
   - [F1 — Authentication Bypass via SQL Injection (`CRITICAL`)](#f1--authentication-bypass-via-sql-injection-critical)
   - [F2 — Weak / Predictable PDF Encryption Passwords (`HIGH`)](#f2--weak--predictable-pdf-encryption-passwords-high)
   - [F3 — Sensitive Data Exposure via Unindexed Backup File (`CRITICAL`)](#f3--sensitive-data-exposure-via-unindexed-backup-file-critical)
7. [Risk Rating Justification](#7-risk-rating-justification)
8. [Prioritised Remediation & Hardening Roadmap](#8-prioritised-remediation--hardening-roadmap)
9. [Repository Structure](#9-repository-structure)

---

## 1. Engagement Metadata & Scope

| Attribute | Details |
| :--- | :--- |
| **Client Organisation** | Mediroza General Hospital |
| **Target Scope** | `https://medirozahospital.com` (Public-Facing Patient Web Portal) |
| **Assessment Type** | Black-Box Web Application Penetration Test (Zero prior credentials) |
| **Standards Alignment** | OWASP Web Security Testing Guide (WSTG) & OWASP Top 10 (2021) |
| **Testing Window** | 5 Days (Batch B084 — Week 4) |
| **Lead Assessor** | Dibakor Pramanik |
| **Formal Report** | [`Report.pdf`](Report.pdf) |

### Scope Limitations
Testing was conducted within a 5-day window strictly against `medirozahospital.com` from an external, unauthenticated perspective. Source-code review, internal network pivoting, social engineering, and availability/stress testing were outside the rules of engagement.

---

## 2. Executive Summary & Attack Chain

Over a five-day authorised engagement, a black-box assessment of **Mediroza General Hospital's** web infrastructure uncovered **three exploitable vulnerabilities**—two rated **Critical** and one rated **High**. Individually severe, these flaws chain together to allow a complete, unauthenticated compromise of both **patient health records** and **corporate financial data**.

### End-to-End Attack Chain

```text
[1. Reconnaissance]          DNS, Nmap, WhatWeb, wafw00f, robots.txt & sitemap.xml
        │
        ├──► [2. F1: SQL Injection (CRITICAL)]  admin' -- - on /patient/login.php
        │           │                             └─► Bypassed auth → accessed /patient/portal.php
        │           ▼
        │    [3. F2: Weak PDF Passwords (HIGH)]  Offline dictionary attack (rockyou.txt)
        │           │                             └─► Decrypted 3 confidential patient lab reports
        │           ▼
        └──► [4. F3: Exposed DB Backup (CRITICAL)] /old/mediroza_db_backup_2019.sql (autoindex)
                                                  └─► Exposed 30 staff salaries & 10 shareholders
```

### Business & Regulatory Impact
- **Protected Health Information (PHI) Breach:** Unauthenticated retrieval and decryption of named patients' pathology reports, exposing full names, dates of birth, patient IDs, referring physicians, specimen types, and abnormal lab results.
- **Corporate Financial & Ownership Exposure:** Publicly downloadable SQL backup containing exact annual salaries for 30 staff members and complete shareholding/ownership records for 10 stakeholders.
- **Regulatory Exposure:** Constitutes a likely reportable data breach under **POPIA** (South Africa) and comparable international healthcare/privacy regulations (**HIPAA** / **GDPR**).

---

## 3. Findings Summary Matrix

| ID | Vulnerability Title | CWE | OWASP Top 10 (2021) | Likelihood | Impact | Overall Risk | Status |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: |
| **F1** | Authentication Bypass via SQL Injection (Patient Portal) | CWE-89 | A03:2021 – Injection | High | Critical | **CRITICAL** | Exploited |
| **F2** | Weak / Predictable PDF Encryption Passwords on Lab Reports | CWE-521 | A02:2021 – Cryptographic Failures | High | High | **HIGH** | Exploited |
| **F3** | Sensitive Data Exposure via Unindexed Backup File (`/old/`) | CWE-538 | A01:2021 / A05:2021 | High | Critical | **CRITICAL** | Exploited |

---

## 4. Methodology & Tooling

The engagement followed a structured five-stage black-box workflow:
1. **Passive & Active Reconnaissance:** DNS enumeration, port/service discovery, web technology fingerprinting, WAF detection, and `robots.txt` / `sitemap.xml` inspection.
2. **Authentication Testing:** Manual SQL injection probing of the Patient Portal login form (`/patient/login.php`).
3. **Exploitation:** Authentication bypass as `admin` to access restricted patient portal resources.
4. **Offline Cryptographic Attack:** Extraction of `$pdf$` password hashes and dictionary-based cracking against exfiltrated pathology reports.
5. **Post-Exploitation Discovery:** Retrieval and analysis of legacy backup files advertised in `robots.txt`.

### Toolset
- **Network & DNS:** `nslookup`, `dnsrecon`, `nmap`
- **Web Enumeration & Analysis:** `whatweb`, `wafw00f`, `curl`, Browser Developer Tools
- **Password & Hash Cracking:** **NetworkWalks Hash Calculator & Password Cracker**, **John the Ripper (`john`)**, **Johnny (GUI)**, `rockyou.txt`

---

## 5. Phase 1: Reconnaissance & Enumeration

Initial reconnaissance mapped the hospital's DNS records, open network services, web server stack, WAF posture, and publicly exposed paths.

### 5.1 DNS & Network Infrastructure

- **DNS Resolution (`nslookup`):** Confirmed domain-to-IP mapping and authoritative DNS responses for `medirozahospital.com`.
  ![nslookup](Evidence/M1_02_Initial_Access/nslookup.png)

- **DNS Enumeration (`dnsrecon`):** Enumerated DNS record types (`A`, `MX`, `NS`, `TXT`) to map external-facing services.
  ![dnsrecon](Evidence/M1_02_Initial_Access/dnsrecon.png)

- **Network Scanning:** Identified reachable hosts and network entry points within the authorised target scope.
  ![Network Scanning](Evidence/M1_02_Initial_Access/network-scanning.png)

- **Network Topology Mapping:** Visualised the external network path and service exposure of the target web server.
  ![Network Topology](Evidence/M1_02_Initial_Access/network-topology.png)

- **Port & Service Enumeration (`nmap`):** Identified open HTTP/HTTPS services and server banners exposed to the internet.
  ![Nmap Services](Evidence/M1_02_Initial_Access/nmap-services.png)

### 5.2 Web Stack Fingerprinting, WAF & Path Discovery

- **Technology Fingerprinting (`whatweb`):** Identified the underlying web server, PHP/CMS stack, and HTTP technologies powering the portal.
  ![WhatWeb](Evidence/M1_02_Initial_Access/whatweb.png)

- **WAF Detection (`wafw00f`):** Assessed whether a Web Application Firewall was actively filtering malicious payloads in front of the application.
  ![wafw00f](Evidence/M1_02_Initial_Access/wafw00f.png)

- **HTTP Response Probing (`curl`):** Inspected raw HTTP responses from the target web application.
  ![curl](Evidence/M1_02_Initial_Access/curl.png)

- **Security Header Inspection (`curl -I`):** Evaluated server response headers for missing security controls and server version disclosure.
  ![curl Headers](Evidence/M1_02_Initial_Access/curl-headers.png)

- **`robots.txt` Discovery:** Revealed explicitly disallowed directories—`/patient/`, `/staff/`, and `/old/`—alongside a reference to `sitemap.xml`, inadvertently advertising sensitive paths.
  ![robots.txt](Evidence/M1_02_Initial_Access/robots-txt.png)

- **`sitemap.xml` Enumeration:** Mapped publicly indexed application endpoints and portal structure.
  ![sitemap.xml](Evidence/M1_02_Initial_Access/sitemap.png)

---

## 6. Phase 2: Technical Findings & Proof of Exploitation

### F1 — Authentication Bypass via SQL Injection (`CRITICAL`)

| Attribute | Value |
| :--- | :--- |
| **CWE / OWASP** | CWE-89 (SQL Injection) / OWASP A03:2021 – Injection |
| **Location** | `https://medirozahospital.com/patient/login.php` (`Username` field) |
| **Root Cause** | User-supplied input is concatenated directly into a backend SQL query without parameterisation or escaping. |

#### Exploitation Walkthrough
1. Tested classic boolean and comment-based SQL injection payloads in the **Username** field (with an arbitrary password):
   ```sql
   ' OR 1=1#
   ' OR '1'='1' -- -
   ') OR 1=1#
   admin' -- -
   ```
2. Submitting `admin' -- -` terminated the string literal and commented out the password verification clause, causing the backend query to authenticate the session as `admin`.

#### Evidence
- **Payload Submission on `/patient/login.php`:** Submitting `admin' -- -` in the `Username` field bypasses credential validation.
  ![SQLi Login Bypass](Evidence/M1_01_Authentication_Bypass/sqli-login-bypass-admin.png)

- **Authenticated Patient Portal Access (`/patient/portal.php`):** Post-bypass session exposes three confidential, password-protected pathology report PDFs (`S. Dlamini`, `P. Reddy`, `E. Thompson`).
  ![Login Bypass Portal](Evidence/M1_02_Initial_Access/login-bypass.png)

- **HTTP Request/Response Capture (DevTools):** Confirms the `POST` authentication request and redirect into the authenticated portal session.
  ![DevTools Network](Evidence/M1_02_Initial_Access/devtools-network.png)

- **Post-Bypass Target Verification (`whatweb`):** Fingerprinting the authenticated portal endpoint.
  ![WhatWeb Bypass](Evidence/M1_02_Initial_Access/whatweb-bypass.png)

---

### F2 — Weak / Predictable PDF Encryption Passwords (`HIGH`)

| Attribute | Value |
| :--- | :--- |
| **CWE / OWASP** | CWE-521 (Weak Password Requirements) / OWASP A02:2021 – Cryptographic Failures |
| **Location** | Exfiltrated pathology reports (`patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`) |
| **Root Cause** | PDFs protected using standard MD5-RC4 / SHA2-AES encryption with short, common dictionary passwords. |

#### Recovered Credentials Summary

| Report File | Patient Name | Patient ID | Lab Reference | Recovered Password | Cracking Method |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `patient_report_1.pdf` | S. Dlamini | `MG-P-10231` | `LR-2024-1187` | `123456` | NetworkWalks Dictionary Attack |
| `patient_report_2.pdf` | P. Reddy | `MG-P-10244` | `LR-2024-1192` | `password` | NetworkWalks Dictionary Attack |
| `patient_report_3.pdf` | E. Thompson | `MG-P-10258` | `LR-2024-1205` | `!@#$%^&` | John the Ripper (`rockyou.txt`) |

#### Evidence — Report 1 (`patient_report_1.pdf` — S. Dlamini)
1. **Hash Extraction (`$pdf$`):**
   ![PDF 1 Hash](Evidence/M2_Cracking/pdf1-hash.png)
2. **Dictionary Attack Recovery (`123456`):**
   ![PDF 1 Cracked](Evidence/M2_Cracking/pdf1-password-cracked-123456.png)
3. **Decrypted Pathology Report:**
   ![PDF 1 Decrypted](Evidence/M2_Cracking/pdf1-decrypted-content.png)

#### Evidence — Report 2 (`patient_report_2.pdf` — P. Reddy)
1. **Hash Extraction (`$pdf$`):**
   ![PDF 2 Hash](Evidence/M2_Cracking/pdf2-hash.png)
2. **Dictionary Attack Recovery (`password`):**
   ![PDF 2 Cracked](Evidence/M2_Cracking/pdf2-password-cracked-password.png)
3. **Decrypted Pathology Report (Lipid Panel flagged `HIGH`):**
   ![PDF 2 Decrypted](Evidence/M2_Cracking/pdf2-decrypted-content.png)

#### Evidence — Report 3 (`patient_report_3.pdf` — E. Thompson)
1. **Hash Extraction (`$pdf$`):**
   ![PDF 3 Hash](Evidence/M2_Cracking/pdf3-hash.png)
2. **John the Ripper Recovery (`!@#$%^&` via `rockyou.txt`):**
   ![PDF 3 Cracked](Evidence/M2_Cracking/pdf3-password-cracked-symbols.png)
3. **Decrypted Pathology Report:**
   ![PDF 3 Decrypted](Evidence/M2_Cracking/pdf3-decrypted-content.png)

---

### F3 — Sensitive Data Exposure via Unindexed Backup File (`CRITICAL`)

| Attribute | Value |
| :--- | :--- |
| **CWE / OWASP** | CWE-538 (Externally-Accessible File) / OWASP A01:2021 (Broken Access Control) & A05:2021 (Security Misconfiguration) |
| **Location** | `https://medirozahospital.com/old/mediroza_db_backup_2019.sql` (7 KB) |
| **Root Cause** | `robots.txt` advertised `/old/`, directory listing (`autoindex`) was enabled, and a raw SQL backup was left in the public web root without authentication. |

#### Exposed Data Breakdown
- **`employees` table (30 staff members):** Full names and exact annual compensation ranging from `R19,000` (administrative/support staff) to `R160,000` (clinicians).
- **`shareholders` table (10 entries):** Exact shareholding percentages, share counts, and share classes (`Ordinary` / `Preferential`) for individual shareholders, `Reddy Family Trust` (`11.0%`), and `Cedar Health Holdings (Pty) Ltd` (`15.0%`).

#### Evidence
- **Exposed `/old/` Directory Index:** Directory listing enabled, exposing `mediroza_db_backup_2019.sql` for unauthenticated download.
  ![Index of /old/](Evidence/M3_Sensitive_Data_Exposure/M3_old_directory.png)

- **Database Backup Contents (`mediroza_db_backup_2019.sql`):** Raw SQL `INSERT` statements containing internal hospital records.
  ![Backup SQL](Evidence/M3_Sensitive_Data_Exposure/M3_backup_sql.png)

- **Exposed Shareholder Register:** Full ownership breakdown including entity names, share counts, and share classes.
  ![Shareholder Details](Evidence/M3_Sensitive_Data_Exposure/M3_shareholder_details.png)

---

## 7. Risk Rating Justification

Ratings follow a qualitative **Likelihood × Impact** model aligned with the OWASP Risk Rating Methodology:

- **F1 (`CRITICAL`):** Requires zero authentication or special tooling, is exploitable with standard SQLi payloads, and grants full authentication bypass—serving as the entry point for `F2`.
- **F2 (`HIGH`):** Rated High rather than Critical because exploitation required an offline cracking step; however, weak top-100 / `rockyou.txt` passwords were recovered in seconds, resulting in severe PHI disclosure.
- **F3 (`CRITICAL`):** Requires no authentication or exploitation technique—`robots.txt` directly pointed to `/old/`, where directory listing exposed confidential payroll and ownership records to any internet user.

---

## 8. Prioritised Remediation & Hardening Roadmap

### Immediate Actions (P0)
1. **Fix SQL Injection (`F1`):**
   - Replace all dynamic/concatenated SQL queries in `/patient/login.php` with **parameterised queries / prepared statements** (e.g., PHP PDO):
     ```php
     $stmt = $pdo->prepare('SELECT id, password_hash FROM users WHERE username = :username LIMIT 1');
     $stmt->execute(['username' => $username]);
     ```
   - Apply strict server-side input validation, enforce **least privilege** on the application's database user, deploy WAF SQLi rules as defence-in-depth, and audit all other forms/endpoints.
2. **Eliminate Exposed Backup Files (`F3`):**
   - Immediately remove `/old/` and `mediroza_db_backup_2019.sql` from the web root and relocate backups to encrypted, off-root storage.
   - Disable directory listing globally (e.g., `Options -Indexes` in Apache or `autoindex off;` in Nginx).
   - Never rely on `robots.txt` as an access control—enforce authentication or remove sensitive paths entirely, and audit the web root for residual `*.sql`, `*.bak`, `*.old`, or `*.zip` files.
   - Review breach-notification obligations for affected employees and shareholders.

### High-Priority Actions (P1)
3. **Strengthen Document Encryption & Delivery (`F2`):**
   - Discontinue short, dictionary-guessable PDF passwords (`123456`, `password`).
   - Serve lab reports strictly inside an authenticated portal session over HTTPS rather than distributing offline-crackable PDFs, or enforce **AES-256** with randomly generated 12+ character passwords delivered via a secure out-of-band channel.

### Ongoing Security Controls (P2)
4. **SSDLC & Monitoring:** Integrate SAST/DAST and mandatory peer code review prior to deployment, centralise authentication anomaly logging/alerting, formalise data-classification policies, and schedule annual external retesting.

---

## 9. Repository Structure

```text
├── Evidence/
│   ├── M1_01_Authentication_Bypass/   # SQL injection payload & login bypass capture
│   ├── M1_02_Initial_Access/          # Recon, enumeration, headers & post-bypass captures
│   ├── M2_Cracking/                   # Hash extraction, dictionary attacks & decrypted PDFs
│   └── M3_Sensitive_Data_Exposure/    # /old/ directory index, SQL dump & shareholder table
├── README.md                          # Comprehensive penetration test report & evidence
└── Report.pdf                         # Formal 15-page penetration testing report
```

---

## Author

**Dibakor Pramanik**  
NetworkWalks Cybersecurity Analyst — Batch B084
