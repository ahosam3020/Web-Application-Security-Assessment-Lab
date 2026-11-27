# Admin Section

**Difficulty:** 2 stars  
**Status:** Solved

### How I found it
I was already logged in as administrator (from the earlier SQL Injection).  
I tried accessing common admin paths and successfully opened:

`http://172.18.0.2:3000/#/administration`

The administration panel loaded and showed the list of registered users. A notification confirmed that the challenge was solved.

### Why it worked
The application has an administration section that is only supposed to be accessible to admin users. Since I had already gained admin privileges through SQL Injection, I was able to reach this restricted area.

### Remediation
- Enforce proper authorization checks on the backend for every administrative endpoint.
- Do not rely only on the frontend to hide admin features.
- Implement role-based access control (RBAC) properly.
