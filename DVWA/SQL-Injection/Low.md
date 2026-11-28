# SQL Injection – Low Security

**Status:** Solved  
**Severity:** High  
**Category:** Injection

## Description
The User ID input field is vulnerable to classic SQL Injection when security level is set to Low.

## Steps to Reproduce

1. Go to SQL Injection page.
2. Enter the following payload in the User ID field and submit.

## Payload

```sql
1' OR '1'='1
Technical AnalysisThe application concatenates user input directly into the SQL query without any sanitization or prepared statements. The payload closes the existing quote and adds a condition that is always true, causing the query to return all rows from the users table.Impact
Extraction of all user records from the database.
Possible further exploitation (UNION-based attacks, data extraction, authentication bypass in other contexts).
Remediation
Use Prepared Statements / Parameterized Queries.
Never concatenate user input into SQL queries.
Apply proper input validation and least privilege on the database account.
Evidence
Screenshot: DVWA-03-SQL-Injection-Low.png
