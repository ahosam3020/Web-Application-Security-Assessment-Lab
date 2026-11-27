# Login as Administrator (SQL Injection)

**Difficulty:** 2 stars  
**Status:** Solved

### Steps
1. Opened the login page.
2. In the email field I used:

\`\`\`sql
' or 1=1--
\`\`\`

3. Entered any password and clicked login.
4. Successfully logged in as the administrator.

### Why it worked
The login query is built by concatenating user input directly into the SQL statement. The payload turns the query into a condition that is always true and comments out the rest of the query.

### How to fix
- Use parameterized queries (prepared statements).
- Never concatenate user input into SQL statements.
- Apply proper input validation and least privilege on the database account.
