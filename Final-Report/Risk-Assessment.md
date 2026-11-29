# Risk Assessment

## Overview
This document summarizes the risk level of the main findings discovered during the assessment of OWASP Juice Shop and DVWA.

## Risk Rating Methodology
- **Critical:** Direct Remote Code Execution or full system compromise possible.
- **High:** Authentication bypass, sensitive data exposure, or persistent attacks affecting multiple users.
- **Medium:** Limited impact or requires user interaction.
- **Low:** Informational or low practical impact.

## Findings Risk Summary

| Finding                                      | Application     | Severity  | Likelihood | Impact     | Overall Risk |
|----------------------------------------------|-----------------|-----------|-----------|------------|--------------|
| Unrestricted File Upload → RCE               | DVWA            | Critical  | High      | Critical   | Critical     |
| SQL Injection (Auth Bypass + Data Extraction)| Juice Shop + DVWA | High    | High      | High       | High         |
| Stored XSS                                   | DVWA            | High      | High      | High       | High         |
| Command Injection                            | DVWA            | Critical  | High      | Critical   | Critical     |
| DOM XSS                                      | Juice Shop      | Medium    | Medium    | Medium     | Medium       |
| Sensitive Data Exposure (`/ftp`)             | Juice Shop      | Medium    | High      | Medium     | Medium       |
| Exposed Metrics                              | Juice Shop      | Low       | High      | Low        | Low          |
| Error Handling Information Disclosure        | Juice Shop      | Low       | High      | Low        | Low          |

## Highest Priority Risks
1. **File Upload leading to RCE** – Highest risk due to complete server compromise.
2. **SQL Injection** – Allows authentication bypass and data extraction.
3. **Stored XSS** – Affects all users viewing the vulnerable page.

## Notes
All risks were identified in intentionally vulnerable applications within a controlled lab environment. The same classes of vulnerabilities are commonly found in real-world applications when secure coding practices are not followed.
