# Testing Log

## Environment Setup
- Deployed OWASP Juice Shop using Docker on an isolated network.
- Deployed DVWA using Docker.
- Confirmed both applications were only accessible from localhost / isolated network.

## OWASP Juice Shop Testing

| Date       | Activity                                      | Result          |
|------------|-----------------------------------------------|-----------------|
| Day 1      | Found Score Board                             | Solved          |
| Day 1      | DOM XSS                                       | Solved          |
| Day 1      | Admin Login via SQL Injection                 | Solved          |
| Day 2      | Confidential Document (`/ftp`)                | Solved          |
| Day 2      | Error Handling                                | Solved          |
| Day 2      | Exposed Metrics                               | Solved          |
| Day 2      | Admin Section                                 | Solved          |
| Day 3      | File Upload Extension Bypass                  | Solved          |
| Day 3      | Zero Stars Feedback                           | Solved          |
| Day 3      | Privacy Policy                                | Solved          |

## DVWA Testing

| Security Level | Module                  | Result                          |
|----------------|-------------------------|---------------------------------|
| Low            | Brute Force             | Solved (default password)       |
| Low            | Command Injection       | Solved (`whoami`)               |
| Low            | SQL Injection           | Solved (all users extracted)    |
| Low            | XSS Reflected           | Solved                          |
| Low            | XSS Stored              | Solved                          |
| Low            | File Upload             | Solved (RCE achieved)           |
| Medium         | SQL Injection           | Solved (Numeric Injection)      |
| Medium         | File Upload             | Solved (Content-Type Bypass)    |

## Source Code Review
- Reviewed SQL Injection Medium source code.
- Reviewed File Upload Medium source code.
- Documented vulnerable lines and root causes.
