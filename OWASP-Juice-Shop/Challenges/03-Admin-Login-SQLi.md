# Login as Administrator – SQL Injection

**Difficulty:** ★★  
**Category:** Injection  
**Severity:** High  
**Status:** Solved

## Description
The login functionality is vulnerable to SQL Injection, allowing an attacker to bypass authentication and log in as the administrator.

## Steps to Reproduce

1. Navigate to the login page: `http://172.18.0.2:3000/#/login`
2. In the Email field enter the payload below.
3. Enter any value in the Password field.
4. Click Log in.

## Payload

```sql
' or 1=1--
[200~Technical AnalysisThe application builds the SQL query by concatenating user input directly. The payload closes the string early, forces a true condition, and comments out the password check.Impact
Complete authentication bypass
Full administrator access
Ability to reach the Admin Section
Remediation
Use Parameterized Queries (Prepared Statements)
Never concatenate user input into SQL statements
Apply least privilege on the database account
Evidence
Screenshot: JS-04-Admin-Login-SQLi.png
