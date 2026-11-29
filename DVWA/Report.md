# DVWA Assessment Summary

## Overview
Damn Vulnerable Web Application (DVWA) was tested on both **Low** and **Medium** security levels.

## Modules Tested

### Low Security
- Brute Force
- Command Injection
- SQL Injection
- XSS (Reflected)
- XSS (Stored)
- File Upload

### Medium Security
- SQL Injection (bypassed using numeric injection)
- File Upload (bypassed by spoofing Content-Type)

## Key Observations

**Low Security:**
Almost no input validation or sanitization. Most attacks succeeded with basic payloads.

**Medium Security:**
Basic protections were added (quote escaping, Content-Type checks, dropdown instead of free text). These protections were still insufficient and could be bypassed with slightly more advanced techniques.

## Most Critical Findings
1. File Upload → Remote Code Execution (Critical)
2. Command Injection (Critical)
3. SQL Injection (High)
4. Stored XSS (High)

## Source Code Analysis
Performed on SQL Injection (Medium) and File Upload (Medium) modules using the built-in "View Source" feature. Vulnerable lines and root causes were documented.

Detailed write-ups for each module are available in the corresponding folders.
