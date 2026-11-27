# Exposed Metrics

**Difficulty:** 1 star  
**Status:** Solved

### How I found it
During reconnaissance I tested common monitoring endpoints.  
I tried accessing `/metrics` and the application returned a full Prometheus-style metrics page without any authentication.

### What was exposed
- HTTP request counts by status code
- Application startup duration for different tasks
- CPU usage statistics
- File upload counters
- LLM-related metrics

### Why it matters
Exposing internal metrics gives an attacker insight into the application’s behavior, load, and technology stack. This information can be used for more targeted attacks or to fingerprint the environment.

### Remediation
- Restrict access to `/metrics` (and similar endpoints) using authentication or network controls.
- Do not expose detailed internal metrics on publicly accessible interfaces.
- If metrics are needed, expose them only on an internal network or behind a reverse proxy with proper access control.
