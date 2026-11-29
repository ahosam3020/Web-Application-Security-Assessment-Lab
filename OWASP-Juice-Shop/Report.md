# OWASP Juice Shop Assessment Summary

## Overview
OWASP Juice Shop was tested as a black-box application. A total of **10 challenges** rated 1–2 stars were successfully completed.

## Challenges Completed

| #  | Challenge                        | Category                  | Difficulty |
|----|----------------------------------|---------------------------|------------|
| 1  | Score Board                      | Miscellaneous             | ★          |
| 2  | DOM XSS                          | XSS                       | ★          |
| 3  | Login as Admin (SQL Injection)   | Injection                 | ★★         |
| 4  | Confidential Document            | Sensitive Data Exposure   | ★          |
| 5  | Error Handling                   | Information Disclosure    | ★          |
| 6  | Exposed Metrics                  | Information Disclosure    | ★          |
| 7  | Admin Section                    | Broken Access Control     | ★★         |
| 8  | File Upload Extension Bypass     | Unrestricted File Upload  | ★★         |
| 9  | Zero Stars                       | Business Logic            | ★          |
| 10 | Privacy Policy                   | Miscellaneous             | ★          |

## Key Findings
- SQL Injection allowed full authentication bypass (Admin access).
- DOM-based XSS was possible through the search functionality.
- Sensitive files were publicly accessible via `/ftp`.
- Administrative section was reachable after gaining Admin privileges.
- Weak file upload validation was present.

## Methodology
- Manual browsing and testing
- Content discovery attempts using `ffuf`
- Browser Developer Tools for request manipulation
- Direct exploitation of identified vulnerabilities

Full detailed write-ups for each challenge (including payloads, analysis, and remediation) are available in the `Challenges/` folder.
