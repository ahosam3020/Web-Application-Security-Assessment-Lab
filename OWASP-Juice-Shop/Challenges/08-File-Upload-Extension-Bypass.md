# File Upload – Extension Bypass

**Difficulty:** 1-2 stars  
**Status:** Solved (Bypass successful)

### How I found it
On the Complaint page (`/#/complain`) there is an invoice upload field.  
When I tried to upload a `.txt` file the application rejected it with the message:

"Forbidden file type. Only PDF, ZIP allowed."

### What I did
I simply renamed the file from `test-invoice.txt` to `test-invoice.pdf` and uploaded it again.  
The application accepted the file and created complaint reference #2.

### Why it worked
The application only checks the file extension, not the actual content or MIME type.  
Changing the extension was enough to bypass the restriction.

### Remediation
- Validate the file content (magic bytes), not only the extension.
- Check the Content-Type header on the server side.
- Store uploaded files outside the web root and with randomized names.
- Prefer allow-list of permitted file types and scan the content.
