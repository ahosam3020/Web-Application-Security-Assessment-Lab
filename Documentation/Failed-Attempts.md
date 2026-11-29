# Failed Attempts & Challenges Faced

This document records the main difficulties and failed attempts encountered during the assessment.

## 1. Content Discovery on Juice Shop

**Attempt:** Used `ffuf` with SecLists wordlist to discover hidden directories and files.

**Result:** High noise. Most paths returned HTTP 200 with the same response size because Juice Shop is a Single Page Application (SPA). Automated discovery was not very effective.

**Lesson:** Manual verification of interesting paths (such as `/ftp`) was necessary after automated scanning.

## 2. SQL Injection on DVWA Medium

**Attempt:** Used classic string-based payloads such as:
- `1' OR '1'='1`
- `1' OR 1=1--`

**Result:** Failed. The application escaped single quotes and changed the input field to a dropdown list.

**Successful approach:** Switched to numeric injection (`1 OR 1=1`) by modifying the dropdown options via browser console.

## 3. File Upload on DVWA Medium

**Attempt 1:** Renamed the PHP shell to `shell.php.jpg` and uploaded it.
- Result: File was uploaded successfully but was not executed by the server (treated as an image).

**Attempt 2:** Intercepted the upload request and changed the `Content-Type` header to `image/jpeg`.
- Result: Successful. The PHP shell was uploaded and executed, achieving Remote Code Execution.

## 4. Network Issues During Git Push

**Problem:** Temporary DNS resolution failure when trying to push to GitHub (`Could not resolve host: github.com`).

**Solution:** Fixed DNS settings and retried the push successfully.

## Summary

Most failures were related to weak or incomplete understanding of how the application filters input. Once the filtering mechanism was understood (quote escaping, Content-Type checks, SPA behavior), the correct bypass was identified.
