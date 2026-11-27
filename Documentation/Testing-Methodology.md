# Testing Methodology

The testing approach followed a practical, hands-on methodology focused on understanding how common web vulnerabilities work in real applications.

## Environment
All testing was performed locally using Docker containers on an isolated network. No external systems were targeted.

## Phases Followed

1. **Environment Setup**
   - Deployed OWASP Juice Shop and DVWA using Docker.
   - Verified that both applications were only accessible from the local machine.

2. **Reconnaissance**
   - Manual browsing of the application.
   - Attempted content discovery using `ffuf` with the SecLists wordlist (`common.txt`).
   - Observed that Juice Shop (being a Single Page Application) returns HTTP 200 for most paths, which made automated discovery less effective. Interesting paths such as `/ftp` were then verified manually.

3. **Vulnerability Identification & Exploitation**
   - Focused on low and medium difficulty challenges first.
   - Tested common vulnerability classes: XSS, SQL Injection, Sensitive Data Exposure, and Error Handling.
   - For each finding, the payload used, the reason it worked, and possible remediation were documented.

4. **Documentation**
   - Screenshots were taken as evidence.
   - Each challenge was written up with clear steps so the process can be repeated or reviewed later.
