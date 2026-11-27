# DOM XSS

**Difficulty:** 1 star  
**Status:** Solved

### Steps
1. Went to the main page.
2. In the search bar I entered:

\`\`\`html
<iframe src="javascript:alert(\`xss\`)">
\`\`\`

3. An alert box with the text "xss" appeared.

### Why it worked
The application takes the search input and inserts it into the page without properly sanitizing it. This allows JavaScript to be executed in the browser (DOM-based XSS).

### Remediation
- Sanitize all user input before rendering it in the DOM.
- Use a library like DOMPurify.
- Apply proper output encoding.
