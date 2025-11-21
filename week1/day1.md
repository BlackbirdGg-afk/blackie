# Reflected XSS Lab — Writeup
## Summary
Reflected XSS found in search parameter. Injecting `<script>alert(1)</script>` executed JS in the browser.

## Steps
1. Located input field (describe which one)
2. Submitted payload
3. Observed popup

## Proof
Screenshot: xss1.png

## Impact
Attacker can run arbitrary JS → steal cookies → hijack sessions.

## Fix
Encode all user input before rendering. Enable CSP.  ![My Project Screenshot](./assets/Screenshot 2025-11-21 123305.png)