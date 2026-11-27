# Confidential Document

**Difficulty:** 1 star  
**Status:** Solved

### Steps
1. Performed content discovery with `ffuf`.
2. Manually checked the `/ftp` directory.
3. Found and opened the file `acquisitions.md`.

### Why it worked
The application exposes a directory listing that contains internal documents. No authentication is required to access these files.

### Remediation
- Disable directory listing.
- Move sensitive files outside the web root.
- Protect sensitive resources with authentication and authorization.
