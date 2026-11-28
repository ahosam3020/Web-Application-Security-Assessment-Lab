# Command Injection – Low Security

**Status:** Solved  
**Severity:** Critical

## Description
The "Ping a device" feature is vulnerable to OS Command Injection when security is set to Low.

## Steps to Reproduce

1. Go to Command Injection page.
2. Enter the following payload in the IP address field:
3. Click Submit.

## Payload

```bash
127.0.0.1; whoami
Technical AnalysisThe application takes the user input and directly concatenates it into a system command (most likely ping) without any sanitization or escaping.

Using ; allows us to chain an additional command (whoami).Impact
Full command execution on the server as the web server user (www-data).
Can lead to complete server compromise (reading files, reverse shell, etc.).
Remediation
Avoid calling OS commands with user input whenever possible.
If necessary, use a strict allow-list of characters (only numbers and dots for IP).
Use functions that do not invoke a shell (e.g. proper libraries instead of exec/system).
Run the web application with the least privileges possible.
Evidence
Screenshot: DVWA-02-Command-Injection-Low.png
