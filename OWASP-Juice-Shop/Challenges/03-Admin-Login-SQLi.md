# Login as Administrator – SQL Injection

**Difficulty:** ★★  
**Category:** Injection  
**Severity:** High  
**Status:** Solved

## Description
The login functionality is vulnerable to SQL Injection, allowing an attacker to bypass authentication and log in as the administrator.

## Steps to Reproduce

1. Navigate to the login page: `http://172.18.0.2:3000/#/login`
2. In the **Email** field, enter the following payload:
3. Enter any value in the Password field.
4. Click **Log in**.

## Payload

```sql
' or 1=1--
SELECT * FROM Users WHERE email = '' or 1=1--' AND password = '...'

---

### 2. DOM XSS

```bash
cat > OWASP-Juice-Shop/Challenges/02-DOM-XSS.md << 'EOF'
# DOM-based Cross-Site Scripting (DOM XSS)

**Difficulty:** ★  
**Category:** Cross-Site Scripting (XSS)  
**Severity:** Medium  
**Status:** Solved

## Description
The search functionality is vulnerable to DOM-based XSS. User input is reflected into the page without proper sanitization, allowing arbitrary JavaScript execution.

## Steps to Reproduce

1. Go to the main page of Juice Shop.
2. Locate the search bar at the top.
3. Enter the following payload and press Enter.

## Payload

```html
<iframe src="javascript:alert(`xss`)">

---

### 4. File Upload Extension Bypass

```bash
cat > OWASP-Juice-Shop/Challenges/08-File-Upload-Extension-Bypass.md << 'EOF'
# File Upload – Extension Bypass

**Difficulty:** ★★  
**Category:** Unrestricted File Upload  
**Severity:** Medium-High  
**Status:** Solved

## Description
The complaint form restricts uploaded files to PDF and ZIP only. This restriction can be bypassed by simply changing the file extension.

## Steps to Reproduce

1. Go to the Complaint page: `http://172.18.0.2:3000/#/complain`
2. Try uploading a `.txt` file → rejected with message “Only PDF, ZIP allowed”.
3. Rename the same file to `.pdf` and upload it again.
4. The application accepts the file.

## Payload / Technique
- Original file: `test-invoice.txt`
- Renamed to: `test-invoice.pdf`

## Technical Analysis
The application only checks the file extension (client-side and/or weak server-side check). It does not verify the actual file content (magic bytes) or the Content-Type properly.

## Impact
- An attacker can upload arbitrary files by renaming them.
- If the uploaded files are stored in a web-accessible directory, this can lead to Remote Code Execution (in more severe misconfigurations).

## Remediation
- Validate file content using magic bytes, not only the extension.
- Check and enforce the Content-Type on the server.
- Store uploaded files outside the web root with random names.
- Use an allow-list of permitted file types and scan the content.

## Evidence
- Screenshot: `JS-09-File-Upload-Bypass.png`
