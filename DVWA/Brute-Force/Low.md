# Brute Force – Low Security

**Status:** Solved  
**Severity:** High (on Low setting)

## Description
The login form on the Brute Force page has no protection against repeated login attempts when security is set to Low.

## Steps
1. Navigated to Brute Force page.
2. Entered username: `admin`
3. Entered password: `password`
4. Successfully logged in.

## Technical Analysis
On Low difficulty:
- No account lockout
- No CAPTCHA
- No rate limiting
- No delay between attempts

This makes the login form completely vulnerable to automated brute-force attacks.

## Impact
An attacker can try thousands of passwords in a short time and easily gain access if the password is weak or default.

## Remediation
- Implement account lockout after several failed attempts
- Add CAPTCHA after a few failures
- Introduce progressive delays
- Enforce strong password policy
- Use multi-factor authentication

## Evidence
- Screenshot: DVWA-01-BruteForce-Low.png
