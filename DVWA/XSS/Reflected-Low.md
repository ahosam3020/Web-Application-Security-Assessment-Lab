# XSS (Reflected) – Low Security

**Status:** Solved  
**Severity:** Medium  
**Category:** Cross-Site Scripting

## Description
The application reflects user input from the name parameter directly into the HTML response without any sanitization or encoding.

## Steps to Reproduce

1. Go to XSS (Reflected) page.
2. Enter the following payload in the "What's your name?" field and submit.

## Payload

```html
<script>alert('Hi Classera')</script>
Technical AnalysisUser input is taken from the name parameter and echoed back into the page. Because no output encoding is applied, the browser treats the input as executable JavaScript.Impact
Arbitrary JavaScript execution in the victim’s browser.
Possible session hijacking, keylogging, or phishing attacks.
Remediation
Apply proper output encoding (HTML entity encoding) before reflecting user input.
Use a sanitization library such as DOMPurify.
Implement a strong Content Security Policy (CSP).
Evidence
Screenshot: DVWA-04-XSS-Reflected-Low.png
