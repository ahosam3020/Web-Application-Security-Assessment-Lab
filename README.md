# Web Application Security Assessment Lab

### A Hands-on Web Application Penetration Testing Project using OWASP Juice Shop & DVWA

**Author:** Hosam Ahmed Abd Elazeem Ibrahim  
**GitHub:** [@ahosam3020](https://github.com/ahosam3020)

---

## Project Status

**Status: Completed**

---

## Project Overview

This project focuses on practical web application security testing using two intentionally vulnerable web applications:

- **OWASP Juice Shop**
- **Damn Vulnerable Web Application (DVWA)**

The purpose of this project is to develop practical penetration testing skills by identifying, analyzing, and documenting common web application vulnerabilities in controlled lab environments.

The project follows a hands-on approach, combining vulnerability discovery, manual testing, exploitation, source code analysis, evidence collection, and remediation recommendations.

---

## What Was Completed

### OWASP Juice Shop
- Found the hidden Score Board
- Successfully completed **10 challenges** (1-2 stars)
- Full write-ups with payloads, technical analysis, impact, and remediation

### DVWA
- Tested all required modules on **Low** security:
  - Brute Force
  - Command Injection
  - SQL Injection
  - XSS (Reflected)
  - XSS (Stored)
  - File Upload (leading to RCE)
- Re-tested **SQL Injection** and **File Upload** on **Medium** security
- Performed source code analysis using the "View Source" feature
- Documented the differences in defenses and how they were bypassed

### Final Deliverables
- Professional Penetration Test Report (Top 3 Findings)
- Lessons Learned & Testing Log
- Screenshots as evidence
- Clean repository structure

---

## Repository Structure

Web-Application-Security-Assessment-Lab/

├── Environment-Setup/

├── OWASP-Juice-Shop/

│   └── Challenges/          # 10 detailed write-ups

├── DVWA/

│   ├── Brute-Force/

│   ├── Command-Injection/

│   ├── SQL-Injection/

│   ├── XSS/

│   └── File-Upload/

├── Screenshots/

├── Final-Report/

│   └── Penetration-Test-Report.md

├── Documentation/

│   ├── Testing-Methodology.md

│   └── Lessons-Learned.md

└── README.mdText
---

## Security Notice

This project is conducted strictly for educational purposes within authorized, intentionally vulnerable lab environments.

All testing activities were restricted to locally hosted applications and controlled lab systems (Docker containers on an isolated network).

No unauthorized systems or production environments were targeted.

---

## Top 3 Findings Summary

| # | Finding                                      | Severity  | Application |
|---|----------------------------------------------|-----------|-------------|
| 1 | Unrestricted File Upload → Remote Code Execution | Critical | DVWA        |
| 2 | SQL Injection (Auth Bypass + Data Extraction) | High      | Juice Shop + DVWA |
| 3 | Stored Cross-Site Scripting (XSS)            | High      | DVWA        |

Full details are available in `Final-Report/Penetration-Test-Report.md`.
