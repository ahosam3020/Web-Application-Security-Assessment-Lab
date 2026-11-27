# Zero Stars

**Difficulty:** 1 star  
**Status:** Solved

### How I found it
I went to the Contact page (`/#/contact`) and submitted a normal feedback.  
Then I intercepted the request in the Network tab:

POST /api/Feedbacks/

The body contained a rating field. I used "Edit and Resend" and changed the value to 0.

The server accepted it and returned 201 Created.

### Why it worked
The frontend forces the user to choose between 1 and 5 stars, but the backend does not properly validate the rating value. Sending 0 directly in the API request bypasses the UI restriction.

### Remediation
- Validate the rating on the server side (only allow values from 1 to 5).
- Never trust data coming from the client.
