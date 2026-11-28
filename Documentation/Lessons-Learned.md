# Lessons Learned & Testing Log

## What Went Well

- Successfully completed 10 Juice Shop challenges (1-2 stars).
- Fully tested all required DVWA modules on Low security.
- Successfully bypassed protections on Medium security for both SQL Injection and File Upload.
- Performed source code analysis using the "View Source" feature in DVWA.
- Documented every finding with payloads, impact, and remediation.
- Maintained a clean and professional repository structure.

## What Was Difficult / Failed Attempts

- Content discovery with ffuf on Juice Shop returned a lot of noise because it is a Single Page Application (almost every path returns HTTP 200).
- On DVWA Medium (SQL Injection), the input field changed to a dropdown and quotes were escaped. Classic string-based payloads failed. Had to switch to numeric injection (`1 OR 1=1`).
- On DVWA Medium (File Upload), simple extension change (`.php.jpg`) uploaded the file but did not execute it. Had to intercept the request and change the Content-Type header to `image/jpeg` to achieve RCE.
- Network connectivity issues appeared when trying to push to GitHub (DNS resolution failure). Resolved by fixing DNS settings.

## Key Technical Lessons

1. Never trust client-side restrictions (UI, Content-Type, file extension). Always validate on the server.
2. `mysqli_real_escape_string` alone is not enough if the variable is inserted into the query without quotes.
3. Numeric SQL Injection is still very effective when the application expects a number.
4. File upload vulnerabilities are among the most dangerous because they can lead directly to Remote Code Execution.
5. Stored XSS is more dangerous than Reflected XSS because it affects every visitor.
6. Proper documentation (steps + payload + why it worked + remediation) is as important as finding the vulnerability itself.

## Improvements for Future Assessments

- Use Burp Suite more systematically for request interception and modification.
- Prepare wordlists in advance for content discovery.
- Always check both Low and Medium/High security levels when available.
- Include more detailed HTTP request/response evidence in write-ups.
- Practice writing the final report while testing instead of leaving it to the end.

## Overall Reflection

This lab was very valuable. It moved me from just knowing the names of vulnerabilities to actually exploiting them, understanding why they work, analyzing the source code, and documenting everything professionally. The difference between Low and Medium in DVWA clearly showed how weak protections can still be bypassed with the right approach.
