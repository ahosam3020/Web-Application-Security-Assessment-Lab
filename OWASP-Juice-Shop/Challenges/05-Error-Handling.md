# Error Handling

**Difficulty:** 1 star  
**Status:** Solved

### How I found it

While exploring the application, I tried accessing some API endpoints that looked interesting. One of them was:

`/rest/user/authentication-details`

When I opened it in the browser without any authentication token, the application returned a detailed error page instead of a generic message.

The page showed:
- The framework name and version: **Express ^4.22.1**
- The exact error: `401 UnauthorizedError: No Authorization header was found`

### Why this is a problem
Leaking the framework version and detailed error messages helps an attacker understand the technology stack and plan more targeted attacks.

### Remediation
- In production, detailed error messages should be disabled.
- Return only generic error messages to the user.
- Avoid exposing framework or version information in responses.
