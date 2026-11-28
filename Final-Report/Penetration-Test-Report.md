# Penetration Test Report
## Web Application Security Assessment Lab
### OWASP Juice Shop & DVWA

**Author:** Hosam Ahmed Abd Elazeem Ibrahim  
**Date:** November 2026  
**Classification:** Educational / Lab Environment  
**Scope:** Localhost only (Isolated Docker containers)

---

## 1. Executive Summary

This report presents the findings of a hands-on web application security assessment performed on two intentionally vulnerable applications:

- **OWASP Juice Shop**
- **Damn Vulnerable Web Application (DVWA)**

The assessment was conducted strictly in a controlled local environment using Docker containers. No production systems or external networks were targeted.

A total of **10 challenges** were successfully completed on Juice Shop, and all required modules on DVWA were tested at both **Low** and **Medium** security levels.

The most critical issues identified allow Remote Code Execution, authentication bypass, and persistent cross-site scripting.

---

## 2. Scope

| Application       | Version / Source                  | Target                  | Notes                     |
|-------------------|-----------------------------------|-------------------------|---------------------------|
| OWASP Juice Shop  | bkimminich/juice-shop (Docker)    | http://172.18.0.2:3000  | Isolated Docker network   |
| DVWA              | vulnerables/web-dvwa (Docker)     | http://localhost:8080   | Security levels: Low & Medium |

**Out of Scope:** Any system outside the local Docker containers.

---

## 3. Methodology

1. Environment setup using Docker (isolated network)
2. Manual reconnaissance and content discovery (ffuf + manual browsing)
3. Vulnerability identification and exploitation
4. Source code analysis (DVWA View Source)
5. Evidence collection (screenshots + payloads)
6. Documentation of findings with remediation advice

Tools used:
- Docker
- Browser Developer Tools
- ffuf
- Manual testing techniques

---

## 4. Top 3 Findings

### Finding 1: Unrestricted File Upload leading to Remote Code Execution

- **Application:** DVWA
- **Severity:** Critical
- **Affected Levels:** Low and Medium

**Description:**  
The file upload functionality allows an attacker to upload a PHP web shell. On Low security the upload succeeds with almost no validation. On Medium security the restriction (only JPEG/PNG) can be bypassed by changing the Content-Type header to image/jpeg.

**Impact:**  
Full Remote Code Execution as the web server user (www-data). An attacker can execute arbitrary system commands, read sensitive files, or gain a reverse shell.

**Remediation:**
- Validate file content using magic bytes (not only extension or Content-Type)
- Store uploaded files outside the web root
- Disable script execution in the upload directory
- Use random file names and a strict allow-list of permitted file types

**Evidence:**  
Screenshots/DVWA/DVWA-06-File-Upload-Low-RCE.png  
Screenshots/DVWA/DVWA-08-File-Upload-Medium-RCE.png

---

### Finding 2: SQL Injection (Authentication Bypass + Data Extraction)

- **Application:** OWASP Juice Shop + DVWA
- **Severity:** High
- **Affected Levels:** Low (both apps) and Medium (DVWA)

**Description:**  
- In Juice Shop, a classic SQL Injection payload (' or 1=1--) allowed login as the administrator.
- In DVWA (Low), 1' OR '1'='1 returned all users.
- In DVWA (Medium), quote escaping was applied, but numeric injection (1 OR 1=1) still succeeded.

**Impact:**  
- Complete authentication bypass (Juice Shop Admin account)
- Extraction of all user records from the database
- Potential for further data extraction or privilege escalation

**Remediation:**
- Use Prepared Statements / Parameterized Queries
- Never concatenate user input into SQL statements
- Apply proper input validation and least privilege on the database account

**Evidence:**  
Screenshots/Juice-Shop/JS-04-Admin-Login-SQLi.png  
Screenshots/DVWA/DVWA-03-SQL-Injection-Low.png  
Screenshots/DVWA/DVWA-07-SQL-Injection-Medium.png

---

### Finding 3: Stored Cross-Site Scripting (XSS)

- **Application:** DVWA
- **Severity:** High
- **Affected Level:** Low

**Description:**  
User input in the guestbook (Message field) is stored in the database and rendered to all visitors without sanitization or output encoding.

**Impact:**  
Persistent JavaScript execution affecting every user who views the page. This can lead to session hijacking, credential theft, or malware distribution on a large scale.

**Remediation:**
- Sanitize input before storing it
- Apply output encoding when displaying user-generated content
- Use a library such as DOMPurify
- Implement a strong Content Security Policy (CSP)

**Evidence:**  
Screenshots/DVWA/DVWA-05-XSS-Stored-Low.png

---

## 5. Summary of All Findings

### OWASP Juice Shop (10 Challenges Completed)

| #  | Challenge                     | Severity   | Status  |
|----|-------------------------------|------------|---------|
| 1  | Score Board                   | Low        | Solved  |
| 2  | DOM XSS                       | Medium     | Solved  |
| 3  | Admin Login (SQL Injection)   | High       | Solved  |
| 4  | Confidential Document         | Medium     | Solved  |
| 5  | Error Handling                | Low        | Solved  |
| 6  | Exposed Metrics               | Medium     | Solved  |
| 7  | Admin Section                 | Medium     | Solved  |
| 8  | File Upload Extension Bypass  | Medium     | Solved  |
| 9  | Zero Stars                    | Low        | Solved  |
| 10 | Privacy Policy                | Low        | Solved  |

### DVWA

| Module                  | Low      | Medium          | Notes                          |
|-------------------------|----------|-----------------|--------------------------------|
| Brute Force             | Solved   | -               | No rate limiting               |
| Command Injection       | Solved   | -               | Critical – OS command execution|
| SQL Injection           | Solved   | Solved          | Numeric injection still works  |
| XSS (Reflected)         | Solved   | -               |                                |
| XSS (Stored)            | Solved   | -               | High impact                    |
| File Upload             | Solved   | Solved (Bypass) | Critical – RCE achieved        |

---

## 6. Source Code Analysis Highlights (DVWA)

**SQL Injection (Medium):**
$id = mysqli_real_escape_string(...);
$query = "SELECT ... WHERE user_id = $id;";

Escaping is applied, but the variable is used without quotes → Numeric injection remains possible.

**File Upload (Medium):**
if( ($uploaded_type == "image/jpeg" || $uploaded_type == "image/png") && ... )

Relies only on client-controlled Content-Type. Easily bypassed.

---

## 7. Recommendations (Prioritized)

1. Immediate: Fix unrestricted file upload (Critical) – implement proper content validation and store files outside the web root.
2. High Priority: Replace all dynamic SQL queries with Prepared Statements.
3. High Priority: Sanitize and encode all user-controlled output to prevent XSS.
4. Implement rate limiting and account lockout on authentication forms.
5. Disable detailed error messages and directory listing in production.
6. Apply the principle of least privilege everywhere.

---

## 8. Conclusion

Both applications contain multiple high and critical severity vulnerabilities that are realistic and commonly found in real-world applications. The assessment successfully demonstrated practical exploitation techniques, source code analysis, and the differences between security levels in DVWA.

All testing was performed ethically in an isolated local environment for educational purposes.

---

**End of Report**
