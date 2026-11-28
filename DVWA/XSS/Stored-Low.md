# XSS (Stored) – Low Security

**Status:** Solved  
**Severity:** High  
**Category:** Cross-Site Scripting

## Description
The guestbook feature stores user input in the database and displays it to all visitors without sanitization, leading to Stored XSS.

## Steps to Reproduce

1. Go to XSS (Stored) page.
2. Enter any name.
3. In the Message field enter the payload below and click "Sign Guestbook".

## Payload

```html
<script>alert('Hi my name Hosam ,stored')</script>
Technical AnalysisUser input is saved directly into the database and later rendered on the page without any output encoding or sanitization. As a result, the malicious script executes for every user who views the guestbook.Impact
Persistent JavaScript execution affecting all visitors.
High potential for mass session hijacking, defacement, or malware distribution.
Remediation
Sanitize input before storing it in the database.
Apply output encoding when displaying user-generated content.
Use a library like DOMPurify.
Implement a strong Content Security Policy.
Evidence
Screenshot: DVWA-05-XSS-Stored-Low.png
