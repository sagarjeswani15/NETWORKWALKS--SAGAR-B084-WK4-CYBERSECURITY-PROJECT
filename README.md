# NETWORKWALKS--SAGAR-B084-WK4-CYBERSECURITY-PROJECT
CYBER SECURITY FINAL PROJECT FOR NETWORKWALKS
# Black-Box Web Application Penetration Test — Mediroza General Hospital

**Author:** Sagar Jeswani  
**Batch:** B084  
**Programme:** NetworkWalks — Cybersecurity & Ethical Hacking Internship  
**Target:** `https://medirozahospital.com`  
**Assessment Type:** Authorised Black-Box Penetration Test (5 Days / Week 4)  
**Overall Risk Rating:** **Critical**

---

## Executive Summary

A five-day black-box web application penetration test was conducted against `https://medirozahospital.com` under written authorisation through NetworkWalks. The assessment evaluated the security posture of the public-facing web infrastructure and patient portal.

Six findings were identified—including **three Critical** and **two High** severity issues—demonstrating how exposed backup files, authentication injection flaws, missing access controls, and weak file encryption could lead to unauthorised access to confidential patient pathology reports, staff PII/payroll records, and shareholder cap table data.

---

## Summary of Findings

| # | Finding | Risk Rating |
| :--- | :--- | :--- |
| 1 | Exposed legacy backup directory (`/old/`) with directory listing enabled | **Critical** |
| 2 | SQL Injection in patient portal login | **Critical** |
| 3 | Confidential patient PDF reports retrievable without proper access control | **High** |
| 4 | Weak PDF encryption with guessable passwords | **High** |
| 5 | Internal staff and shareholder data exposed via backup file | **Critical** |
| 6 | `robots.txt` disclosure aiding reconnaissance | **Low** |

---

## Methodology & Tools Used

The engagement followed a five-phase black-box testing workflow:

1. **Reconnaissance:** Passive domain and DNS intelligence (`whois`, `nslookup`, `dnsrecon`).
2. **Fingerprinting:** Web server and WAF identification (`curl`, `wafw00f` — identifying LiteSpeed Web Server and LiteSpeed WAF).
3. **Enumeration:** Hidden directory and file discovery (`dirsearch`).
4. **Exploitation:** Manual input-handling testing on the patient portal login form and assessment of report retrieval controls.
5. **Post-Exploitation Analysis:** Offline hash extraction and password recovery on encrypted PDFs (`NetworkWalks PDF Hash Calculator`, `NetworkWalks Hash Cracking Tool`), plus analysis of exposed backup data.

---

## Key Highlights & Impact

- **Exposed Backup & Sensitive Data (`Finding 1` & `Finding 5`):** Directory listing on `/old/` exposed `mediroza_db_backup_2019.sql`, containing ~30 staff records (including contact details, national IDs, and monthly salaries) and shareholder equity/ownership details.
- **Authentication SQLi & Broken Access Control (`Finding 2` & `Finding 3`):** Testing the patient portal login with an authentication-bypass payload (`admin'--`) and inspecting report access allowed retrieval of encrypted pathology reports (`patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`).
- **Weak Encryption & Passwords (`Finding 4`):** PDFs used Standard Security Handler Revision 3 (128-bit RC4 / V2) with weak/dictionary passwords (`123456`, `password`, and `!@#$%^&`), allowing offline recovery of all three report passwords.
- **Reconnaissance Exposure (`Finding 6`):** Publicly accessible `robots.txt` provided additional path context during discovery.

---

## Key Remediation Recommendations

- **Immediate:**
  - Remove backup and legacy files from web-accessible directories, store backups off-server/outside the web root, and disable directory listing (`Options -Indexes` or equivalent).
  - Replace dynamic SQL queries with parameterised queries / prepared statements, enforce server-side validation, and tune WAF rules.
  - Treat exposed backup data as compromised (rotate credentials, notify affected parties per applicable data protection requirements).
  - Enforce session-based server-side authorisation checks before serving patient documents.
- **Short-Term & Ongoing:**
  - Generate strong, random server-side passwords (12+ characters) and upgrade PDF encryption to AES-256 (Revision 6) where supported.
  - Minimise `robots.txt` disclosures and avoid relying on security through obscurity.
  - Run scheduled vulnerability scans, audit backup lifecycles, and provide ongoing secure coding training.

---

## Scope & Ethical Disclaimer

This assessment was performed in a controlled training environment against a designated target (`medirozahospital.com`) with explicit written authorisation from NetworkWalks for educational purposes only. Sensitive personal, medical, and financial details in the report are handled strictly within the scope of the authorised engagement. Do not test or target any system without explicit written permission from its owner.
