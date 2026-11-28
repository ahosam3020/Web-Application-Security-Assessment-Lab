# File Upload – Medium Security (RCE Bypass)

**Status:** Solved  
**Severity:** Critical  
**Category:** Unrestricted File Upload

## Description
On Medium security level, the application only accepts JPEG and PNG images. This restriction can be bypassed by changing the Content-Type header of the upload request.

## Steps to Reproduce

1. Set DVWA security to Medium.
2. Go to the File Upload page.
3. Select a PHP web shell (shell.php).
4. Intercept the upload request using Browser Developer Tools (Network tab).
5. Change the Content-Type header from the original value to:
   Content-Type: image/jpeg
6. Resend the request.
7. Access the uploaded file:
   http://localhost:8080/hackable/uploads/shell.php?cmd=whoami

## Technical Analysis
The Medium level performs a weak check based mainly on the Content-Type header. It does not properly validate the actual file content (magic bytes) nor does it prevent PHP execution in the upload directory. Changing the Content-Type to image/jpeg is enough to bypass the restriction.

## What Changed from Low
- Low: Almost no validation → direct PHP upload works.
- Medium: Checks Content-Type / allowed image types → requires header manipulation to bypass.

## Impact
- Remote Code Execution as www-data.
- Full server compromise is possible.

## Remediation
- Validate file content using magic bytes, not only Content-Type or extension.
- Store uploaded files outside the web root.
- Disable script execution in the upload directory.
- Use random file names and an allow-list of permitted types.

## Evidence
- Screenshot: DVWA-08-File-Upload-Medium-RCE.png
