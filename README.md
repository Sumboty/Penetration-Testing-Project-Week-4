# Mediroza General Hospital — Web Application Penetration Testing
### Week 4 Project (M1-M4) | B084 | Educational Lab Project

> **Target:** Mediroza General Hospital Web Application
> **Scope:** Authorized educational lab only. No real patient data was harmed.
> **Tools:** Burp Suite, OWASP ZAP, PDF Metadata Tools, Browser DevTools, Terminal

---

## 1. Executive Summary

During Week 4 testing of the Mediroza General Hospital web application, **4 critical findings** were confirmed across Modules M1-M4:

1. **M1 - PDF Metadata Leak:** Patient reports exposed sensitive metadata (Author, Creator, Creation Date)
2. **M2 - Directory Browsing / Insecure Direct Object Reference:** Patient reports accessible via predictable URLs
3. **M3 - Weak Password Policy:** Staff passwords cracked as `123456` and `password`
4. **M4 - Data Exposure:** Full patient PII exposed in downloadable PDF reports (Name, ID, Diagnosis, Contact)

Overall Risk: **CRITICAL** — An unauthenticated attacker could enumerate and download patient medical records.

---

## 2. Methodology

1.  **Reconnaissance:** Mapped homepage, Staff Login, Patient Portal, Downloads page
2.  **Manual Testing:** Burp Suite for SQL Injection test on Staff Login
3.  **Automated Scanning:** OWASP ZAP Automated Scan
4.  **PDF Analysis:** Downloaded 3 patient reports, analyzed metadata and content
5.  **Password Cracking:** Tested password strength of protected PDFs
6.  **Terminal Verification:** Verified exposed IP `47.10` and file access

---

## 3. Evidence

### 01 - Homepage
![Homepage](evidence/01-homepage.png)

### 02 - Staff Login Page
![Staff Login](evidence/02-staff-login.png)

### 03 - Burp Suite SQLi Test
![Burp SQLi](evidence/03-burp-sqli-test.png)
**Test:** `' OR '1'='1` on Staff Login — login bypass attempt documented.

### 04 - OWASP ZAP Automated Scan
![ZAP Scan](evidence/04-zap-automated-scan.png)

### 05 - Patient Portal
![Patient Portal](evidence/05-patient-portal.png)

### 06 - Downloads Page
![Downloads](evidence/06-downloads.png)

### 07 - Cracker: Password `123456`
![Cracker 123456](evidence/07-cracker-123456.png)

### 08 - Report 1 - Dlamini (Metadata Leak)
![Report 1](evidence/08-report1-dlamini.png)

### 09 - Cracker: Password `password`
![Cracker password](evidence/09-cracker-password.png)

### 10 - Report 2 - Reddy
![Report 2](evidence/10-report2-reddy.png)

### 11 - Report 3 - Thompson
![Report 3](evidence/11-report3-thompson.png)

### 12 - Terminal Verification `47.10`
![Terminal](evidence/12-terminal-47-10.png)

---

## 4. Detailed Findings

### M1 - PDF Metadata Leak [HIGH]
**Evidence:** `08-report1-dlamini.png`, `10-report2-reddy.png`, `11-report3-thompson.png`
**Finding:** PDFs contain embedded metadata revealing authoring software, creation dates, and internal paths.
**Impact:** Information disclosure aids targeted attacks.
**Remediation:** Strip all metadata before publishing PDFs. Use `exiftool -all= *.pdf`.

### M2 - Directory Browsing / Predictable URLs [CRITICAL]
**Evidence:** `06-downloads.png`, `05-patient-portal.png`
**Finding:** Reports accessible via predictable `/downloads/report1.pdf`, `report2.pdf`, `report3.pdf` pattern. No authentication check on direct URL.
**Impact:** Anyone can enumerate and download all patient reports.
**Remediation:** Require authenticated session for every download. Use random UUID filenames, disable directory listing.

### M3 - Weak Passwords [CRITICAL]
**Evidence:** `07-cracker-123456.png`, `09-cracker-password.png`
**Finding:** Protected PDFs cracked in seconds — passwords were `123456` and `password`.
**Impact:** Encryption is useless with weak passwords.
**Remediation:** Enforce min 12 chars, complexity, MFA, block common passwords list.

### M4 - Sensitive Data Exposure (PII/PHI) [CRITICAL]
**Evidence:** `08-report1-dlamini.png`, `10-report2-reddy.png`, `11-report3-thompson.png`
**Finding:** Reports expose Full Name, Patient ID, Diagnosis, Date of Birth, Contact details in plain text.
**Impact:** Violates patient privacy, GDPR / POPIA / HIPAA style regulations. Identity theft + medical fraud risk.
**Remediation:** Mask PII, encrypt at rest, audit logging, least-privilege access.

---

## 5. Risk Summary

| Finding | Severity | Status |
| --- | --- | --- |
| PDF Metadata Leak | High | Confirmed |
| Predictable URLs / Directory Browsing | Critical | Confirmed |
| Weak Passwords `123456` / `password` | Critical | Confirmed |
| Patient PII Exposure in PDFs | Critical | Confirmed |

---

## 6. Recommendations (Priority Order)

1.  Fix authentication on `/downloads/*` immediately
2.  Rename files to random UUIDs, disable directory listing
3.  Strip PDF metadata automatically on upload
4.  Enforce strong password policy + MFA for staff
5.  Encrypt PDFs with strong unique passwords, not shared weak passwords
6.  Add audit logs for every report download
7.  Run ZAP scan in CI/CD before every deployment

---

## 7. Tools Used

- Burp Suite Community
- OWASP ZAP
- PDF Cracker / Metadata Viewer
- Browser DevTools
- Terminal

## 8. Disclaimer

This project was performed in an authorized educational lab environment for learning purposes. All data shown is lab / dummy data from the Mediroza training application.

**Student ID:** B084
**Week:** 4 (M1-M4)
