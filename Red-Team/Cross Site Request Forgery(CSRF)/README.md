
# CSRF | PortSwigger Lab Write-up

![Platform](https://img.shields.io/badge/Platform-PortSwigger-orange)

![Category](https://img.shields.io/badge/Category-CSRF-red)

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Lab:** CSRF vulnerability with no defenses
- **Category:** Cross-Site Request Forgery (CSRF)
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice

**Lab Link:** [CSRF Lab](https://portswigger.net/web-security/csrf/lab-no-defenses)

## Enumeration & Investigation

- Logged into the lab using the provided credentials.
- Accessed the account page.
- Inspected the email-change functionality.
- Submitted a test email address.
- Captured the HTTP POST request in Burp Suite.
- Sent the request to Burp Repeater for analysis.
- Identified the email parameter in the request body.
- Observed that no visible CSRF token was present.
- Explored the Exploit Server functionality.
- Prepared and tested an HTML proof of concept.

## Testing & Validation

**1. Email Change Request**

```http
POST /my-account/change-email HTTP/2
```

Observed the email parameter in the request body.

**2. Request Body**

```text
email=arora-test@example.com
```

**3. Exploit Verification**

Prepared an HTML form using the email-change endpoint and tested it through the Exploit Server.

**4. Result Verification**

The account email changed successfully during the self-test.

## Key Learnings

- Understanding Cross-Site Request Forgery (CSRF).
- Analyzing HTTP POST requests.
- Understanding session-based authentication.
- Identifying missing CSRF protection.
- Using Burp Suite Proxy and Repeater.
- Understanding HTML forms and automatic submission.
- Testing vulnerabilities using the Exploit Server.

## Achievement

**Status:** Self-test successful; final lab completion not yet confirmed.

**Platform:** PortSwigger Web Security Academy

**Lab:** [View CSRF Lab](https://portswigger.net/web-security/csrf/lab-no-defenses)
