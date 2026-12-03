
# Reflected XSS | PortSwigger Lab Write-up

![Platform](https://img.shields.io/badge/Platform-PortSwigger-orange)

![Category](https://img.shields.io/badge/Category-Cross--Site%20Scripting-red)

![Status](https://img.shields.io/badge/Status-Solved-brightgreen)

## Challenge Information

- **Lab:** Reflected XSS into HTML context with nothing encoded
- **Category:** Cross-Site Scripting (XSS)
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice

**Lab Link:** [Reflected XSS Lab](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)

## Enumeration & Investigation

- Configured Burp Suite Community Edition as the HTTP proxy.
- Connected Mozilla Firefox to Burp Suite.
- Imported the Burp CA certificate into Firefox.
- Opened the lab and inspected the search functionality.
- Submitted a normal search value (`test123`).
- Captured and inspected the HTTP request in Burp Suite.
- Tested HTML markup to observe how user input was reflected.
- Identified that the input was reflected without HTML encoding.
- Verified the XSS vulnerability in the authorized lab environment.

## Testing & Validation

**1. Normal Input**

```text
test123
```

Observed the search input reflected in the HTTP response.

**2. HTML Injection Test**

```html
<b>test123</b>
```

Observed that HTML markup was reflected without encoding.

**3. XSS Verification**

```html
<script>alert(1)</script>
```

The lab confirmed the vulnerability and displayed the **Solved** status.

## Key Learnings

- Understanding Reflected Cross-Site Scripting (XSS).
- How user input is reflected in HTTP responses.
- Difference between HTML injection and JavaScript execution.
- Importance of proper output encoding.
- Using Burp Suite Proxy and Repeater.
- Understanding how browsers interpret HTML and JavaScript.

## Achievement

**Status:** Solved

**Platform:** PortSwigger Web Security Academy

**Lab:** [View Completed Lab](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)
