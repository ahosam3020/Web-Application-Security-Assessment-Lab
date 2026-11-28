# SQL Injection – Medium Security

**Status:** Solved  
**Severity:** High  
**Category:** Injection

## Description
On Medium security level, the application changes the input type to a dropdown and applies escaping on single quotes. Classic string-based SQL Injection is blocked, but numeric injection still works.

## Steps to Reproduce

1. Set DVWA security to Medium.
2. Go to SQL Injection page (the User ID field becomes a dropdown).
3. Using browser console, replace the dropdown options with a numeric payload:
   document.getElementsByTagName("select")[0].innerHTML = '<option value="1 OR 1=1">1 OR 1=1</option>';
4. Select the new value and submit.

## Payload

```sql
1 OR 1=1
What Changed from Low
Input changed from free text to dropdown (harder to inject directly).
Single quotes are escaped (' becomes '), so string-based payloads fail.
Numeric injection without quotes still succeeds because the query treats the input as a number.
ImpactStill possible to extract all user records from the database.Remediation
Use Prepared Statements / Parameterized Queries (this completely prevents the issue).
Do not rely on input type or simple escaping.
Evidence
Screenshot: DVWA-07-SQL-Injection-Medium.png
